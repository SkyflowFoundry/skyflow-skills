# Flow Vault Schema Reference

Field-by-field reference for the `schema` object in `POST /v2/vaults` (create) and `PATCH /v2/vaults/{ID}` (update). It follows the published [flow-vault.openapi.json](../call-rest-apis/flow-vault.openapi.json), with notes on how the service validates each field. Always confirm a schema with `"dryRun": true` before creating or updating a vault.

## Shape

The schema is **flat**: tables, columns, token groups, redactions, and hashings are sibling arrays, and columns point at their table by name.

```json
{
  "vaultType": "STRUCTURED",
  "tables": [
    { "name": "customers", "unique": [{ "values": ["email"] }] }
  ],
  "columns": [
    { "name": "email", "tableName": "customers", "dataType": "STRING", "notNull": true, "tokenGroups": ["email_det_rtf"] },
    { "name": "ssn", "tableName": "customers", "dataType": "STRING", "tokenGroups": ["ssn_fpt"], "redactions": ["ssn_last4"], "hashings": ["ssn_hash"] }
  ],
  "tokenGroup": [
    { "name": "email_det_rtf", "type": "DETERMINISTIC", "rightToForget": true },
    { "name": "ssn_fpt", "type": "DETERMINISTIC", "format": "FPT", "regex": "^[A-Za-z0-9]{10}$", "rightToForget": true }
  ],
  "redactions": [
    { "name": "ssn_last4", "findPattern": "^\\d{3}-\\d{2}", "replacePattern": "XXX-XX" }
  ],
  "hashings": [
    { "name": "ssn_hash", "algorithm": "SHA256" }
  ]
}
```

| Field | Required | Description |
| --- | --- | --- |
| `vaultType` | Yes | `STRUCTURED` (the only public value) |
| `tables` | Yes | Array of [tables](#tables) |
| `columns` | Yes | Array of [columns](#columns), each naming its `tableName` |
| `tokenGroup` | No | Array of [token groups](#token-groups). The key is singular: `tokenGroup` |
| `redactions` | No | Array of custom [redactions](#redactions) |
| `hashings` | No | Array of [hashings](#hashings) |

Names (tables, columns, token groups, redactions, hashings) are referenced by exact string elsewhere in the schema and in API calls. Use lowercase `snake_case` names to avoid surprises: some lookups are case-insensitive and others aren't.

## Tables

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `name` | string | Yes | | Table name |
| `unique` | array of `{ "values": [column, ...] }` | No | none | Unique groups. A group with one column makes that column unique; a group with several columns makes the **combination** unique (composite). A table can have several groups |
| `deleteTTL` | string (whole days) | No | records never expire | Records older than this many days are deleted automatically, for example `"365"` |

**Unique groups matter for the API:**

- Get, delete, and file delete by `uniqueValues` must name exactly the columns of one group.
- Upsert's `uniqueColumns` must match one group exactly.
- Unique groups can't change once the table holds data. Decide them up front.
- On `JSON` columns, uniqueness compares the whole document (key order and whitespace ignored). There is no uniqueness on paths inside a JSON value, and `1` and `1.0`, or `null` and a missing key, count as different values.
- Mark unique columns `notNull: true` so every record has a lookup key.

## Columns

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `name` | string | Yes | | Column name, unique within its table |
| `tableName` | string | Yes | | Table that holds the column |
| `dataType` | enum | Yes | | `STRING`, `NUMBER`, `BOOL`, `JSON`, or `FILE`. See [Data types](#data-types) |
| `description` | string | No | | Free text |
| `tokenGroups` | array of token group names | No | none | Token groups applied to the column's value. Insert and Get return one token per group |
| `operations` | array of enum | No | exact match | Which filters Query can run on the column. See [Operations](#operations) |
| `notNull` | boolean | No | `false` | Every insert must include a non-null value |
| `inputValidation` | array of regex | No | none | `STRING` only. A value must match at least one pattern, or the record fails with 400 |
| `redactions` | array of redaction names | No | none | Custom redactions that Get and policies may apply to this column. `plain_text` and `redacted` are always available and aren't listed |
| `hashings` | array of hashing names | No | none | Hashings computed for the column and returned as `hashedData` |
| `inner` | array of [JSON path settings](#json-paths-inner) | No | none | `JSON` only. Token groups and operations for paths inside the value |
| `fileUploadUrlExpiry` | integer (minutes) | No | `15` | `FILE` only. How long upload URLs stay valid |
| `fileDownloadUrlExpiry` | integer (minutes) | No | `15` | `FILE` only. How long download URLs stay valid |

The published spec doesn't mark `name`, `tableName`, and `dataType` as required, but every column needs them.

### Data types

| `dataType` | Send in `data` as | Notes |
| --- | --- | --- |
| `STRING` | JSON string | Supports `inputValidation` and custom redactions |
| `NUMBER` | JSON number | Stored as a 64-bit float: integers are exact only up to 2^53 (9,007,199,254,740,992), decimals to about 15 significant digits. **Store card numbers, account numbers, phone numbers, and other long or zero-padded IDs as `STRING`** |
| `BOOL` | `true` / `false` | |
| `JSON` | Object or array | Configure paths with `inner`. Tokens for paths carry a `path` field |
| `FILE` | Not sent in `data` | Upload through `/v2/files/upload`. Get returns a file object or `null` |

### Operations

`operations` controls how the column is protected in the copy that Query reads, and so which `WHERE` clauses work:

| Value | Query filters allowed | Use for |
| --- | --- | --- |
| *(omitted)* or `EXACT_MATCH` | `=`, `!=` | Most columns. This is the default |
| `RANGE` (with `EXACT_MATCH`) | Adds `<`, `<=`, `>`, `>=` on `NUMBER` columns | Amounts, scores, counts you filter by range |
| `NO_OPERATION` | None; the column can't appear in `WHERE` | Highly sensitive values you never filter on |
| `ALL_OPERATIONS` | All of the above plus `LIKE` / `ILIKE` | Only low-sensitivity columns: the query copy isn't encrypted for these |

Row-filter policies (`$ctx`) also need exact match, so don't set `NO_OPERATION` on a column you filter rows by. Operations can't change once the column holds data.

### JSON paths (`inner`)

Each `inner` entry configures one path inside a `JSON` column's value. Paths are relative to the column value and use dots for keys and `[n]` for list positions.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `path` | string | Yes | For example `email`, `address.city`, `phones[0].number` |
| `tokenGroups` | array of token group names | No | Token groups for the value at this path |
| `operations` | array of enum | No | Query filters for this path, as for columns |

In Query, address a path as `json_value('column.path')`, for example `json_value('profile.address.city') = 'Austin'`. Row filters can use a path only if it's declared in `inner`, written as `profiles.profile->'address'->>'city' = $ctx.city`. See [samples/json-profile.json](samples/json-profile.json).

## Token groups

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `name` | string | Yes | | Group name, used in columns, detokenize redactions, getTokens, `token()`, and policies |
| `type` | enum | Yes | | `DETERMINISTIC` (same value, same token) or `NONDETERMINISTIC` (a new token each time) |
| `format` | enum | No | `UUID` | `UUID` (random token) or `FPT` (format-preserving token). See the note on `SYNTHETIC` below |
| `regex` | string | No | | The token's format, for example `^[A-Za-z0-9]{10}$`. Use with `format: "FPT"` |
| `subType` | object | No | | Format-preserving variants; set one. See [Subtypes](#subtypes). Use with `format: "FPT"` |
| `transientTime` | integer (seconds) | No | not transient | Tokens and values expire after this many seconds. Transient columns can't be queried |
| `rightToForget` | boolean | No | `false` | `DETERMINISTIC` only. Tokens stop working once no record holds the value |
| `constraints` | object | No | | Rules for every column in the group: `dataType` (`STRING`, `NUMBER`, `BOOL`, `JSON`), `inputValidation` (regex list), and `redactions` (custom redactions allowed when detokenizing tokens of this group) |

### Choosing a token group

| Need | Configuration |
| --- | --- |
| Look records up or join datasets by token; deduplicate | `DETERMINISTIC` |
| Honor erasure requests (GDPR, CCPA): deleting the record must kill its tokens | `DETERMINISTIC` + `rightToForget: true` |
| Tokens must not reveal that two records share a value | `NONDETERMINISTIC` |
| Token must fit an existing field format (length, character set) | `format: "FPT"` + `regex` |
| Card-number-shaped token that passes Luhn checks, keeping the BIN | `format: "FPT"` + `subType.luhnPreserved` |
| Email-shaped token that keeps the domain | `format: "FPT"` + `subType.preserveEmailDomain` |
| Keep the first N characters visible in the token | `format: "FPT"` + `subType.prefixPreserved` |
| Short-lived value (one checkout session) | `NONDETERMINISTIC` + `transientTime` |
| CVV-shaped short-lived token | `DETERMINISTIC` + `transientTime` + `subType.cvv`, defined at vault creation |
| Use `getTokens` to find a token from a value you hold | `DETERMINISTIC` (non-deterministic groups can't be looked up) |

Important behavior:

- **Tokens outlive records unless `rightToForget` is on.** Without it, tokens still detokenize after the record is deleted.
- A column can have several token groups; Insert returns one token per group.
- Transient tokens expire and their columns can't be selected or filtered in Query.
- A token group's `type`, `transientTime`, `regex`, `rightToForget`, and `subType` can't change once it holds data.
- **`SYNTHETIC` format:** the enum lists it, but creating a synthetic token group needs settings that aren't in the public API. Don't use it; contact Skyflow if you need synthetic tokens.

### Subtypes

Set at most one subtype per group, with `format: "FPT"`.

| Subtype | Shape | Effect |
| --- | --- | --- |
| `luhnPreserved` | `{ "binLength": 6 }` | Keeps the first `binLength` characters and generates a Luhn-valid remainder |
| `prefixPreserved` | `{ "length": 4 }` | Keeps the first (leading) `length` characters of the value in the token |
| `preserveEmailDomain` | `{ "preserveAtSymbol": true }` | Keeps the email domain (and the `@` when `preserveAtSymbol` is `true`) |
| `cvv` | `{ "generateCvvToken": true }` | CVV-shaped token. Only for `DETERMINISTIC` groups with `transientTime` > 0, and only when the vault is created |

```json
{
  "tokenGroup": [
    { "name": "card_luhn", "type": "DETERMINISTIC", "format": "FPT", "rightToForget": true, "subType": { "luhnPreserved": { "binLength": 6 } } },
    { "name": "checkout_cvv", "type": "DETERMINISTIC", "format": "FPT", "transientTime": 900, "subType": { "cvv": { "generateCvvToken": true } } },
    { "name": "session_nondet", "type": "NONDETERMINISTIC", "transientTime": 3600 }
  ]
}
```

The published spec describes `prefixPreserved` as preserving the "right" characters; the service keeps the **leading** characters.

## Redactions

Redactions control how a value is displayed; they don't change the stored value.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | Yes | Lowercase name. Can't be `plain_text` or `redacted`, which are built in |
| `findPattern` | string | Yes | Regular expression to find the part to mask |
| `replacePattern` | string | Yes | Replacement text. Capture groups are written `${1}` |

- `plain_text` returns the value; `redacted` returns the string `REDACTED`.
- Custom redactions apply only to `STRING` values.
- Patterns use RE2 syntax (Go regular expressions): no lookahead or lookbehind. To keep the last four characters, use `"findPattern": "^.*(.{4})$"` and `"replacePattern": "XXXX${1}"`.
- In JSON, escape backslashes: the regex `^\d{3}-\d{2}` is written `"^\\d{3}-\\d{2}"`.
- A column can use a custom redaction only if the redaction is listed in the column's `redactions`. A detokenize request or rule can use it only if it's listed in the token group's `constraints.redactions`.
- Redaction names in API calls and policies must be lowercase.

## Hashings

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | Yes | Hashing name, referenced by columns and by `hashName` when uploading the secret |
| `algorithm` | enum | Yes | `SHA256` (HMAC-SHA256) |

- Columns opt in with `"hashings": ["name"]`; a column can use several hashings.
- Hashes aren't stored; they're computed on insert, get, and update and returned as `hashedData` (hex strings).
- Each hashing needs a secret uploaded with `POST /v2/uploadSecrets` after the vault is created. Until then, no `hashedData` is returned for it.
- Same input plus same secret always gives the same hash, so hashes work for deduplication and matching across systems that share the secret.

## Top-level request fields

| Field | Required | Description |
| --- | --- | --- |
| `name` | Yes | Letters, digits, `-`, `_`; unique in the workspace (checked on dry runs too) |
| `workspaceID` | Yes | Workspace for the vault |
| `schema` | Yes | The schema above |
| `description` | No | Free text |
| `owners` | No | `[{ "ID": "...", "type": "USER" }]`; defaults to the caller |
| `useMasterKey` | No | `{ "ID": "...", "type": "INTERNAL" }` or `"EXTERNAL"`; omit for the default key |
| `dryRun` | No | `true` validates and returns `schemaValid` and `validationErrors` |

## Changing a schema later

`PATCH /v2/vaults/{ID}` replaces the whole schema, so always start from your current full schema. Once a table holds data:

| Allowed | Not allowed |
| --- | --- |
| Add tables, columns, token groups, redactions, hashings | Change a column's `tableName`, `dataType`, `operations`, `tokenGroups`, `notNull` |
| Add `inputValidation` patterns | Remove `inputValidation` patterns |
| Change descriptions | Change a table's `unique` groups |
| | Change a token group's `type`, `transientTime`, `regex`, `rightToForget`, `subType` |
| | Remove a table, column, or token group that holds data |
| | Add a `cvv` token group |

Plan unique groups, token groups, and operations before you load real data.
