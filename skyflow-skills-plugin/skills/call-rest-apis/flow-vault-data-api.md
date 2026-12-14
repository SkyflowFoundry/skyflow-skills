# Flow Vault Data API

Data-plane operations for Flow Vault: records, tokens, query, files, and vault metrics. Read [flow-vault-api.md](flow-vault-api.md) first for hosts, headers, authentication, and the error model.

**Base URL**: `$FLOW_VAULT_URL`, the vault's data host (`https://<identifier>.skyvault.skyflowapis.com`; sandbox `.skyvault.skyflowapis-preview.com`). Copy it from Studio.

**Every call**: `POST`, JSON body with `vaultID`, and the headers `Authorization: Bearer $SKYFLOW_BEARER_TOKEN`, `X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID`, `Content-Type: application/json`.

**OpenAPI spec**: [flow-vault.openapi.json](flow-vault.openapi.json).

The examples use this table (from the `customer-pii` sample in the [create-flow-vault](../create-flow-vault/SKILL.md) skill):

- `customers`: `email` (unique, token group `email_det_rtf`), `full_name` (`name_det`), `ssn` (`ssn_fpt`, hashing `ssn_hash`, redaction `ssn_last4`), `phone` and `date_of_birth` (`pii_nondet`), `account_number`, `loyalty_points` (NUMBER with `RANGE`), `owner_id`.
- `customer_notes`: `customer_email`, `note_id`, `note`, with a composite unique group on `customer_email` + `note_id`.

File examples use the `kyc_applications` table from the `kyc-documents` sample.

---

## POST INSERT RECORDS - Insert or upsert records

**Endpoint**: `POST /v2/records/insert`
**Operation**: `insert-records`

Inserts records and returns a Skyflow ID per record, plus tokens for every column in a token group and hashes for every column with a hashing.

```bash
curl -X POST "$FLOW_VAULT_URL/v2/records/insert" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'",
    "tableName": "customers",
    "records": [
      {
        "data": {
          "email": "jane.doe@example.com",
          "full_name": "Jane Doe",
          "ssn": "123-45-6789",
          "loyalty_points": 120,
          "owner_id": "user_123"
        }
      }
    ]
  }'
```

**Response**:

```json
{
  "records": [
    {
      "skyflowID": "97cdd1af-02ac-47eb-ab0d-8339dbef6ccb",
      "tableName": "customers",
      "tokens": {
        "email": [
          { "token": "6a37c40a-7e4a-4f6b-b202-a84ca6a5857e", "tokenGroupName": "email_det_rtf" }
        ],
        "full_name": [
          { "token": "d2d52f24-a441-4748-8c78-5432e73cfd75", "tokenGroupName": "name_det" }
        ],
        "ssn": [
          { "token": "AMmmtFZyRO", "tokenGroupName": "ssn_fpt" }
        ]
      },
      "hashedData": {
        "ssn": [
          { "hashName": "ssn_hash", "data": "96457a4d6bcea7996e464de67822d40b649ae2a76f78f83844cd8598261662c3" }
        ]
      },
      "error": null,
      "httpCode": 200
    }
  ]
}
```

`tokens` maps each column to an **array** of `{token, tokenGroupName}` objects, because a column can belong to several token groups. For JSON columns, each token object also has a `path` naming the JSON path that was tokenized. `hashedData` appears only for columns with hashings, and only after the hashing secret is uploaded.

**Request body**:

- `vaultID`*: Vault ID.
- `tableName`*: Table to insert into. See the multi-table rule below.
- `records`*: Array of records.
  - `data`*: Object of column names to values. Values must match the column's `dataType` (strings for `STRING`, numbers for `NUMBER`, `true`/`false` for `BOOL`, objects or arrays for `JSON`). `notNull` columns must be present, and `STRING` values must match the column's `inputValidation` patterns.
  - `tableName`: Table for this record (multi-table inserts).
  - `upsert`: Per-record upsert, `{ "uniqueColumns": [...] }` (multi-table inserts only).
- `upsert`: Request-level upsert, `{ "uniqueColumns": [...] }`.

### Upsert

An upsert updates the existing record whose unique-column values match, and inserts a new record otherwise. Matching records are **merged**: columns you send are updated, columns you omit keep their values.

- `uniqueColumns` must list exactly the columns of one unique group defined on the table (for a composite group, all of its columns). A column that isn't in a unique group returns 400.
- Put `upsert` at the request level **or** on records, never both.
- Updating an existing row through upsert needs `UPDATE` permission as well as `CREATE`.

```bash
curl -X POST "$FLOW_VAULT_URL/v2/records/insert" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'",
    "tableName": "customers",
    "upsert": { "uniqueColumns": ["email"] },
    "records": [
      { "data": { "email": "jane.doe@example.com", "phone": "+1-415-555-0100" } }
    ]
  }'
```

### Multi-table inserts

To insert into several tables in one request, set `tableName` on **every record** and **omit** the request-level `tableName`. Sending `tableName` at both levels returns 400 ("Table name should be present outside the records or inside each record"). In a multi-table insert, `upsert` must also be per record.

> The published spec marks the request-level `tableName` as required, so spec-driven validators and generated clients may reject this shape. The service accepts it and rejects the mixed form. If your client enforces the spec, send one request per table instead.

```bash
curl -X POST "$FLOW_VAULT_URL/v2/records/insert" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'",
    "records": [
      {
        "tableName": "customers",
        "data": { "email": "sam.lee@example.com", "full_name": "Sam Lee" },
        "upsert": { "uniqueColumns": ["email"] }
      },
      {
        "tableName": "customer_notes",
        "data": { "customer_email": "sam.lee@example.com", "note_id": "n-0001", "note": "Prefers email contact" }
      }
    ]
  }'
```

---

## POST GET RECORDS - Read records

**Endpoint**: `POST /v2/records/get`
**Operation**: `get-records`

Returns records with their values (redacted per request and policy), tokens, and hashes. Get is the source of truth: use it, not Query, to read your own writes.

Use **exactly one** of these modes per request. Combining them returns 400.

| Mode | Fields | Notes |
| --- | --- | --- |
| By Skyflow ID | `tableName` + `skyflowIDs` | Up to 1,000 IDs by default |
| By unique value | `tableName` + `uniqueValues` | Each `data` object must contain exactly the columns of one unique group |
| Page through a table | `tableName` + `limit` (+ `offset`) | Fails with 400 when a row-filter policy applies to the caller; use Query instead |
| Several tables | `records` (each with `tableName` and `skyflowIDs`) | Don't send a request-level `tableName` |

```bash
curl -X POST "$FLOW_VAULT_URL/v2/records/get" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'",
    "tableName": "customers",
    "skyflowIDs": ["97cdd1af-02ac-47eb-ab0d-8339dbef6ccb"],
    "columns": ["email", "full_name", "ssn"],
    "columnRedactions": [
      { "columnName": "email", "redaction": "plain_text" },
      { "columnName": "full_name", "redaction": "plain_text" },
      { "columnName": "ssn", "redaction": "ssn_last4" }
    ]
  }'
```

**Response**:

```json
{
  "records": [
    {
      "skyflowID": "97cdd1af-02ac-47eb-ab0d-8339dbef6ccb",
      "tableName": "customers",
      "data": {
        "email": "jane.doe@example.com",
        "full_name": "Jane Doe",
        "ssn": "XXX-XX-6789"
      },
      "tokens": {
        "email": [
          { "token": "6a37c40a-7e4a-4f6b-b202-a84ca6a5857e", "tokenGroupName": "email_det_rtf" }
        ],
        "full_name": [
          { "token": "d2d52f24-a441-4748-8c78-5432e73cfd75", "tokenGroupName": "name_det" }
        ],
        "ssn": [
          { "token": "AMmmtFZyRO", "tokenGroupName": "ssn_fpt" }
        ]
      },
      "hashedData": {
        "ssn": [
          { "hashName": "ssn_hash", "data": "96457a4d6bcea7996e464de67822d40b649ae2a76f78f83844cd8598261662c3" }
        ]
      },
      "error": null,
      "httpCode": 200
    }
  ]
}
```

By unique value:

```bash
curl -X POST "$FLOW_VAULT_URL/v2/records/get" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'",
    "tableName": "customers",
    "uniqueValues": [
      { "data": { "email": "jane.doe@example.com" } }
    ]
  }'
```

**Request body**:

- `vaultID`*: Vault ID.
- `tableName`: Table to read (all modes except `records`).
- `skyflowIDs`: Skyflow IDs to return.
- `uniqueValues`: Array of `{ "data": { column: value } }` objects; each must name exactly the columns of one unique group.
- `limit`, `offset`: Page through the table.
- `records`: Multi-table mode; array of `{ tableName*, skyflowIDs*, columns, columnRedactions, uniqueValues }`.
- `columns`: Columns to return. Omit to return every column the caller can read.
- `columnRedactions`: Array of `{ columnName*, redaction* }`, at most one per column. `redaction` is `plain_text`, `redacted`, or a custom redaction listed in that column's `redactions`. Omit to get the redaction from the caller's policy. Asking for a less redacted value than the policy grants is denied.

**Gotchas**:

- A record hidden by a row filter returns the same per-record 404 as a missing ID.
- `FILE` columns return a file object (or `null`) instead of a string. See [Files](#files).

---

## POST UPDATE RECORDS - Merge new values into records

**Endpoint**: `POST /v2/records/update`
**Operation**: `update-records`

Updates records by Skyflow ID. The update **merges**: columns you send are replaced, columns you omit keep their current values. New values get new tokens according to the column's token groups.

```bash
curl -X POST "$FLOW_VAULT_URL/v2/records/update" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'",
    "tableName": "customers",
    "records": [
      {
        "skyflowID": "97cdd1af-02ac-47eb-ab0d-8339dbef6ccb",
        "data": { "phone": "+1-415-555-0199", "loyalty_points": 150 }
      }
    ]
  }'
```

**Response**:

```json
{
  "records": [
    {
      "skyflowID": "97cdd1af-02ac-47eb-ab0d-8339dbef6ccb",
      "tableName": "customers",
      "tokens": {
        "phone": [
          { "token": "f8a91c3b-7d2e-4a5f-b6c8-9d0e1f2a3b4c", "tokenGroupName": "pii_nondet" }
        ]
      },
      "error": null,
      "httpCode": 200
    }
  ]
}
```

**Request body**:

- `vaultID`*: Vault ID.
- `tableName`*: Table that holds the records.
- `records`*: Array of `{ skyflowID*, data* }`. `data` must contain at least one column.

---

## POST DELETE RECORDS - Delete records

**Endpoint**: `POST /v2/records/delete`
**Operation**: `delete-records`

Deletes records by Skyflow ID or by unique value (one or the other, not both).

```bash
curl -X POST "$FLOW_VAULT_URL/v2/records/delete" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'",
    "tableName": "customers",
    "skyflowIDs": ["97cdd1af-02ac-47eb-ab0d-8339dbef6ccb"]
  }'
```

**Response**:

```json
{
  "records": [
    {
      "skyflowID": "97cdd1af-02ac-47eb-ab0d-8339dbef6ccb",
      "error": null,
      "httpCode": 200
    }
  ]
}
```

**Request body**:

- `vaultID`*: Vault ID.
- `tableName`*: Table that holds the records.
- `skyflowIDs`: Skyflow IDs to delete.
- `uniqueValues`: Array of `{ "data": { column: value } }` objects matching a unique group.

> **Tokens outlive deleted records by default.** After a delete, tokens from token groups without `rightToForget` still detokenize to the original value. For erasure requests (for example, GDPR), put the columns in a deterministic token group with `rightToForget: true`; its tokens stop working once no record holds the value.

---

## POST GET TOKENS - Look up deterministic tokens for values

**Endpoint**: `POST /v2/records/getTokens`
**Operation**: `getTokens`

Returns the token already issued for a plaintext value in a **deterministic** token group, without reading the record. Use it to find a record by a value you hold (for example, match an incoming email against stored tokens) without storing that value.

```bash
curl -X POST "$FLOW_VAULT_URL/v2/records/getTokens" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'",
    "records": [
      { "value": "jane.doe@example.com", "tokenGroupName": "email_det_rtf" },
      { "value": "nobody@example.com", "tokenGroupName": "email_det_rtf" }
    ]
  }'
```

**Response** (`207`, because the second value isn't in the vault):

```json
{
  "records": [
    {
      "token": "6a37c40a-7e4a-4f6b-b202-a84ca6a5857e",
      "value": "jane.doe@example.com",
      "tokenGroupName": "email_det_rtf",
      "error": null,
      "httpCode": 200
    },
    {
      "token": null,
      "value": "nobody@example.com",
      "tokenGroupName": "email_det_rtf",
      "error": "getTokens failed. The specified value doesn't exist in token group 'email_det_rtf'. Specify a valid value.",
      "httpCode": 404
    }
  ]
}
```

**Request body**:

- `vaultID`*: Vault ID.
- `records`*: Array of `{ value*, tokenGroupName* }`. Results come back in request order. `value` must have the type of the columns in that group.

**Permissions**: the caller needs token-lookup permission on each token group, granted by a token-group policy rule with the `TOKENLOOKUP` action. That action is used by the Flow Vault docs and by the built-in Vault Owner, Editor, and Viewer policies, but it isn't in the published policy enum yet, so spec-driven clients may refuse to send it. Token lookup doesn't grant read or detokenize access, and it can't be granted on non-deterministic token groups. See [policies-and-access.md](../create-flow-vault/policies-and-access.md#token-lookup-for-gettokens).

---

## POST DETOKENIZE - Return values for tokens

**Endpoint**: `POST /v2/tokens/detokenize`
**Operation**: `detokenize`

Returns the value behind each token. The response key is **`response`**, not `records`.

```bash
curl -X POST "$FLOW_VAULT_URL/v2/tokens/detokenize" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'",
    "tokens": [
      "6a37c40a-7e4a-4f6b-b202-a84ca6a5857e",
      "AMmmtFZyRO"
    ],
    "tokenGroupRedactions": [
      { "tokenGroupName": "email_det_rtf", "redaction": "plain_text" },
      { "tokenGroupName": "ssn_fpt", "redaction": "redacted" }
    ]
  }'
```

**Response**:

```json
{
  "response": [
    {
      "token": "6a37c40a-7e4a-4f6b-b202-a84ca6a5857e",
      "value": "jane.doe@example.com",
      "tokenGroupName": "email_det_rtf",
      "error": null,
      "httpCode": 200,
      "metadata": { "table": "customers", "skyflowID": "97cdd1af-02ac-47eb-ab0d-8339dbef6ccb" }
    },
    {
      "token": "AMmmtFZyRO",
      "value": "REDACTED",
      "tokenGroupName": "ssn_fpt",
      "error": null,
      "httpCode": 200,
      "metadata": { "table": "customers", "skyflowID": "97cdd1af-02ac-47eb-ab0d-8339dbef6ccb" }
    }
  ]
}
```

An unknown or expired token comes back as a per-token item with `httpCode` `404` and an `error` message such as `Detokenize failed. Token <token> is invalid. Specify a valid token.` Match on `httpCode`, not the message text.

**Request body**:

- `vaultID`*: Vault ID.
- `tokens`*: Array of token strings. They can come from different token groups and tables.
- `tokenGroupRedactions`: Array of `{ tokenGroupName, redaction }`, at most one per token group. `redaction` is `plain_text`, `redacted`, or a custom redaction listed in that token group's `constraints.redactions`. Omit to use the redaction from the caller's policy.

**Permissions**: a token-group rule with `DETOKENIZATION` for each group. Row filters don't apply to detokenize.

> **Service accounts with `enforceSignedDataTokens: true` can't detokenize Flow Vault tokens.** Every call is denied. Leave that setting off for Flow Vault service accounts.

---

## Query

## POST EXECUTE QUERY - Run a read-only SQL query

**Endpoint**: `POST /v2/query`
**Operation**: `execute-query`

Runs a `SELECT` against one table. Query reads an eventually consistent copy of the vault, so records you just wrote may not appear yet; use Get for read-after-write. Query must be enabled for the vault; if calls fail because query isn't available, ask Skyflow to enable it.

```bash
curl -X POST "$FLOW_VAULT_URL/v2/query" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'",
    "query": "SELECT skyflowid, full_name, redact(ssn, '\''redacted'\'') AS ssn_masked FROM customers WHERE loyalty_points >= 100 LIMIT 25 OFFSET 0"
  }'
```

**Response**:

```json
{
  "records": [
    {
      "data": {
        "skyflowID": "97cdd1af-02ac-47eb-ab0d-8339dbef6ccb",
        "full_name": "Jane Doe",
        "ssn_masked": "REDACTED"
      }
    }
  ],
  "metadata": {
    "columns": ["skyflowID", "full_name", "ssn_masked"]
  }
}
```

**Request body**:

- `vaultID`*: Vault ID.
- `query`*: SQL string. In a shell, write single quotes inside the single-quoted `-d` body as `'\''`.

### Supported SQL

| Part | Supported |
| --- | --- |
| Statement | `SELECT` only, from **one** table. No `JOIN`, subqueries, `UNION`, `INSERT`, `UPDATE`, or `DELETE` |
| Select list | Column names, `*`, `skyflowid` (returned as `skyflowID`), and the functions below. Column aliases (`AS name`) are allowed; table aliases are not |
| `SELECT` functions | `json_value('column.path')`, `token(column, 'token_group')`, `token('column.path', 'token_group')`, `redact(column, 'redaction')`, `redact('column.path', 'redaction')` |
| `WHERE` | Comparisons joined with `AND` / `OR`, parentheses, `IS NULL`. The column, `json_value(...)`, or `token(...)` goes on the left and the constant on the right. `string_to_json('...')` builds a JSON constant |
| Operators | `=` and `!=` on columns with the default `EXACT_MATCH`; `<`, `<=`, `>`, `>=` on `NUMBER` columns with `RANGE`; `LIKE` and `ILIKE` only on `ALL_OPERATIONS` columns. `NO_OPERATION` columns can't be filtered |
| Aggregates | None. `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, and `GROUP BY` aren't supported |
| `ORDER BY` | Not supported; don't depend on result order |
| `LIMIT` / `OFFSET` | `LIMIT` 1 to your account maximum (100 by default); `OFFSET` for paging. No `LIMIT` means the maximum |

**Rules to remember**:

- Transient columns (columns in a token group with `transientTime`) can't be selected or filtered.
- Filtering on a column needs `plain_text` READ permission on it; selected columns are returned with the redaction the policy grants unless you wrap them in `redact()`.
- `token(column, 'group')` returns the column's token instead of its value. The column (or JSON path) must belong to that token group.
- Query never returns file download URLs; use Get for files.
- Row-filter policies are ANDed onto your `WHERE`, so a query can't see rows the caller's Get couldn't.

Token lookup inside `WHERE`:

```bash
curl -X POST "$FLOW_VAULT_URL/v2/query" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'",
    "query": "SELECT skyflowid, token(full_name, '\''name_det'\'') AS name_token FROM customers WHERE email = '\''jane.doe@example.com'\'' LIMIT 1"
  }'
```

---

## Files

`FILE` columns hold one file per record. Uploading takes three steps: ask the vault for a signed URL, `PUT` the bytes to that URL, then read the file back with Get.

## POST UPLOAD FILES - Get signed upload URLs

**Endpoint**: `POST /v2/files/upload`
**Operation**: `upload-files`

Returns a signed upload URL for each requested file column. Without `skyflowID`, the vault creates a new record and returns its ID. Needs `CREATE` on the table for a new record, or `UPDATE` for an existing one.

```bash
curl -X POST "$FLOW_VAULT_URL/v2/files/upload" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'",
    "records": [
      {
        "tableName": "kyc_applications",
        "skyflowID": "2a62a1fd-0399-4338-bf05-e2877c6a7bd3",
        "columns": [
          { "column": "id_document", "fileName": "passport.pdf" }
        ]
      }
    ]
  }'
```

**Response**:

```json
{
  "records": [
    {
      "skyflowID": "2a62a1fd-0399-4338-bf05-e2877c6a7bd3",
      "tableName": "kyc_applications",
      "data": {
        "id_document": "https://upload.example.com/kyc_applications/2a62a1fd-0399-4338-bf05-e2877c6a7bd3/id_document?signature=abc123"
      },
      "error": null,
      "httpCode": 200
    }
  ]
}
```

**Request body**:

- `vaultID`*: Vault ID.
- `records`*: Array of records.
  - `tableName`*: Table with the file columns.
  - `skyflowID`: Existing record to attach files to. Omit to create a record.
  - `columns`*: Array of `{ column*, fileName }`. Without `fileName`, a random name is generated.

### Send the bytes to the signed URL

`PUT` the raw file to the URL before it expires (the column's `fileUploadUrlExpiry`, 15 minutes by default). Set `Content-Type` to the file's media type. **Don't** send `Authorization` or `X-SKYFLOW-ACCOUNT-ID`; the URL carries its own authorization. Any `2xx` means storage accepted the file. If the URL expired, request a new one.

```bash
# UPLOAD_URL is data.id_document from the previous response
curl -X PUT "$UPLOAD_URL" \
  -H "Content-Type: application/pdf" \
  --data-binary @passport.pdf
```

### Read the file back

Get the record with `POST /v2/records/get`. Each `FILE` column is `null` until the upload lands, then an object:

```json
{
  "records": [
    {
      "skyflowID": "2a62a1fd-0399-4338-bf05-e2877c6a7bd3",
      "tableName": "kyc_applications",
      "data": {
        "applicant_name": "Jane Doe",
        "id_document": {
          "fileName": "passport.pdf",
          "mimeType": "application/pdf",
          "sizeBytes": 204800,
          "fileStatus": "READY",
          "url": "https://download.example.com/files/2a62a1fd/id_document?signature=def456",
          "urlExpiresAt": "2026-12-14T19:15:00Z"
        },
        "proof_of_address": null
      },
      "error": null,
      "httpCode": 200
    }
  ]
}
```

- `null`: no file yet (never uploaded, or the `PUT` hasn't completed). Check again shortly.
- `fileStatus: "READY"`: download from `url` before `urlExpiresAt` (the column's `fileDownloadUrlExpiry`, 15 minutes by default). Get the record again for a fresh URL.

Code defensively: the published spec also lists `PENDING`, `FAILED`, and `SCAN_ERROR` statuses and a `fileFailureReason` field. Treat any status other than `READY` as "no download available".

## POST DELETE FILES - Clear file columns

**Endpoint**: `POST /v2/files/delete`
**Operation**: `delete-files`

Deletes files from file columns and removes them from storage. The record and its other columns stay. To remove the record too, use [delete records](#post-delete-records---delete-records).

```bash
curl -X POST "$FLOW_VAULT_URL/v2/files/delete" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'",
    "records": [
      {
        "tableName": "kyc_applications",
        "skyflowID": "2a62a1fd-0399-4338-bf05-e2877c6a7bd3",
        "columns": ["id_document"]
      }
    ]
  }'
```

**Response**:

```json
{
  "records": [
    {
      "skyflowID": "2a62a1fd-0399-4338-bf05-e2877c6a7bd3",
      "tableName": "kyc_applications",
      "data": {
        "id_document": { "status": "DELETED" }
      },
      "error": null,
      "httpCode": 200
    }
  ]
}
```

**Request body**:

- `vaultID`*: Vault ID.
- `records`*: Array of records.
  - `tableName`*: Table with the file columns.
  - `columns`*: File columns to clear. If any listed column has no file, that record fails (its `data` is `null` and `error` explains).
  - `skyflowID` or `uniqueValues` (one, not both): The record to change. With `uniqueValues`, each object is resolved separately and every matching record is changed.

---

## POST VAULT METRICS - Count records per table

**Endpoint**: `POST /v2/vaults/metrics`
**Operation**: `flow-vault-metrics`

Returns the number of records in each table. This call goes to the **data** host.

```bash
curl -X POST "$FLOW_VAULT_URL/v2/vaults/metrics" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'"
  }'
```

**Response**:

```json
{
  "data": {
    "tables": {
      "customers": { "recordsCount": 1345 },
      "customer_notes": { "recordsCount": 502 }
    }
  },
  "error": null
}
```

**Request body**:

- `vaultID`*: Vault ID.

---

## Related documentation

- [Manage records](https://docs.skyflow.com/docs/flow-vault/records)
- [Upload and manage files](https://docs.skyflow.com/docs/flow-vault/files)
- [Tokenize and detokenize](https://docs.skyflow.com/docs/flow-vault/tokens)
- [Hash column data](https://docs.skyflow.com/docs/flow-vault/hashing)
- [Query data](https://docs.skyflow.com/docs/flow-vault/query-data)
- [Flow Vault API reference](https://docs.skyflow.com/api/flow)
