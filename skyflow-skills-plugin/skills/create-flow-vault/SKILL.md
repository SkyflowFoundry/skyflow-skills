---
name: create-flow-vault
description: Design and create a Skyflow Flow Vault and get to a first successful insert, get, detokenize, and query round trip. Covers flat schema design (tables, unique and composite groups, deleteTTL, columns and data types, JSON inner paths, FILE columns), token group design (deterministic vs non-deterministic, rightToForget, FPT, luhnPreserved and other subtypes, transient tokens), redactions, hashing secrets, dryRun validation, and access setup with Flow Vault policies, roles, and service accounts. Use when the user mentions Flow Vault, wants to create or design a Flow Vault, asks about token groups or a schema with tokenGroup, has a data host containing .skyvault., or needs Flow Vault policies, roles, row filters, or service accounts.
---

# Create a Flow Vault

This skill walks the agent from "here is my sensitive data" to a working Flow Vault: a validated schema, the vault, least-privilege access, and a first successful data round trip. Endpoint details live in the `call-rest-apis` skill: [flow-vault-api.md](../call-rest-apis/flow-vault-api.md).

**Flow Vault or classic vault?** Flow Vault uses a flat schema with named token groups, a data host containing `.skyvault.`, and `/v2/vaults` + `/v2/records/*` APIs. If the user has a classic vault (data host contains `.vault.`, schema with tags), use the `create-vault` skill instead.

## Prerequisites

1. A Skyflow account with Flow Vault enabled, and access to Studio.
2. A bearer token for a user who can create vaults in the workspace (Studio: account menu, **Generate API Bearer Token**). It goes in the environment, never in the chat; see the `get-started` skill's credentials guide.
3. `bash`, `curl`, and `jq`.
4. Environment variables (copy both URLs from Studio; don't build them by hand):

```bash
export FLOW_MANAGEMENT_URL="https://<identifier>.skyflowapis.com"       # sandbox: .skyflowapis-preview.com
export FLOW_VAULT_URL="https://<identifier>.skyvault.skyflowapis.com"   # data host; available per vault after creation
export SKYFLOW_ACCOUNT_ID="<account-id>"
export WORKSPACE_ID="<workspace-id>"
# SKYFLOW_BEARER_TOKEN: set in your secret store or a gitignored .env
```

Every call sends `Authorization: Bearer $SKYFLOW_BEARER_TOKEN` **and** `X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID`.

## Workflow

```
1 Inventory ─> 2 Tables ─> 3 Columns ─> 4 Token groups ─> 5 Redactions + hashing
                                                                  │
9 Files <─ 8 Round trip <─ 7 Access <─ 6 Create (dryRun first) <──┘
```

## Step 1: Gather the data inventory

List every sensitive field the vault will hold: name, example format, sensitivity, who needs to read it (plain, masked, or not at all), whether it's used to look records up, whether it must be erasable on request, and whether it's a file. If the user ran the `inventory-sensitive-data` skill, start from its output.

Ask, for each field: *Do we look records up by it? Must deleting a customer kill its tokens? Does the token have to fit an existing column format? Do we filter or range-query on it?* The answers drive steps 2 to 5.

## Step 2: Design tables and unique groups

- One table per entity (customers, applications, payment methods). Keep it flat; Query reads one table at a time.
- **Unique groups** (`unique: [{ "values": [...] }]`) give you a lookup key, upsert, and safe retries (there are no idempotency keys). Use a single column (`email`) or a composite group (`customer_email` + `note_id`). They can't change once the table has data.
- **`deleteTTL`** (days, as a string such as `"365"`) auto-deletes old records; use it for retention rules.

## Step 3: Define columns and data types

| Field | Guidance |
| --- | --- |
| `dataType` | `STRING`, `NUMBER`, `BOOL`, `JSON`, `FILE`. **`NUMBER` is a 64-bit float**: keep card numbers, account numbers, phone numbers, and any long or zero-padded ID as `STRING` |
| `notNull` | Set on unique and required columns |
| `inputValidation` | Regex list for `STRING` values; bad input fails with 400 |
| `operations` | Default (exact match) allows `=` filters; add `RANGE` on `NUMBER` columns you range-filter; `NO_OPERATION` for values never filtered; avoid `ALL_OPERATIONS` for sensitive data |
| `inner` | For `JSON` columns: token groups and operations per path, such as `email` or `address.city` |
| `fileUploadUrlExpiry`, `fileDownloadUrlExpiry` | Minutes, default 15, for `FILE` columns |

Full field reference: [schema-design.md](schema-design.md#columns).

## Step 4: Design token groups

Define named groups in `tokenGroup[]` and list them in each column's `tokenGroups`.

| If the field... | Use |
| --- | --- |
| Is a lookup or join key, or you'll call getTokens | `DETERMINISTIC` |
| Must be erasable (GDPR, CCPA) | `DETERMINISTIC` + `rightToForget: true` |
| Shouldn't reveal that two records match | `NONDETERMINISTIC` |
| Needs a token in a fixed format | `format: "FPT"` + `regex` |
| Is a card number (keep BIN, pass Luhn) | `format: "FPT"` + `subType.luhnPreserved` |
| Is an email whose domain stays visible | `format: "FPT"` + `subType.preserveEmailDomain` |
| Should keep its first characters | `format: "FPT"` + `subType.prefixPreserved` (keeps the **leading** characters) |
| Is short-lived (session or checkout data) | `NONDETERMINISTIC` + `transientTime` (seconds); transient columns can't be queried |
| Is a CVV | `DETERMINISTIC` + `transientTime` + `subType.cvv`; only at vault creation |

**Tokens outlive deleted records unless `rightToForget` is on.** Don't use `format: "SYNTHETIC"`; it needs settings outside the public API. Details: [schema-design.md](schema-design.md#token-groups).

## Step 5: Add redactions and hashing

- **Redactions** are lowercase and display-only. `plain_text` and `redacted` (returns `REDACTED`) are built in. Custom ones use `findPattern`/`replacePattern` (RE2 syntax, no lookahead). List them on the column's `redactions` (for Get and column rules) and on the token group's `constraints.redactions` (for detokenize).
- **Hashings** (`algorithm: "SHA256"`, HMAC) give stable fingerprints for dedup and matching without revealing values. Columns opt in with `hashings`. Each hashing needs a secret uploaded after creation.

## Step 6: Validate with `dryRun`

Start from a sample and adapt it:

| Sample | Shows |
| --- | --- |
| [samples/customer-pii.json](samples/customer-pii.json) | Two tables, single and composite unique groups, deleteTTL, deterministic RTF, FPT, non-deterministic, custom redactions, hashing, a RANGE column |
| [samples/kyc-documents.json](samples/kyc-documents.json) | `FILE` columns with custom URL expiry, input validation, last-four redaction |
| [samples/json-profile.json](samples/json-profile.json) | A `JSON` column with `inner` paths, tokenized and filterable paths |

Each sample is a complete create-vault body with `"dryRun": true`. Fill in the workspace and validate:

```bash
jq --arg ws "$WORKSPACE_ID" '.workspaceID = $ws' samples/customer-pii.json > vault-request.json

curl -s -X POST "$FLOW_MANAGEMENT_URL/v2/vaults" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d @vault-request.json | jq .
```

- `{"schemaValid": true}`: go to step 7.
- `400` with `validationErrors`: each entry has a `path` and a `message`. Fix them all and repeat.
- The vault name (letters, digits, `-`, `_`; unique in the workspace) is checked even on a dry run.

## Step 7: Create the vault

```bash
jq 'del(.dryRun)' vault-request.json > vault-create.json
export VAULT_ID=$(curl -s -X POST "$FLOW_MANAGEMENT_URL/v2/vaults" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d @vault-create.json | jq -r '.ID')
echo "VAULT_ID=$VAULT_ID"
```

Then:

1. **Upload hashing secrets** if the schema has `hashings` ([upload secrets](../call-rest-apis/flow-vault-management-api.md#post-upload-secrets---set-hmac-keys-for-hashings)). Read the secret from an environment variable such as `$SSN_HASH_SECRET`.
2. **Copy the data URL** for this vault from Studio into `FLOW_VAULT_URL`.
3. Commit `vault-create.json` (it holds no secrets) as the schema's source of truth; updates replace the full schema.

## Step 8: Set up access

The creator already has plain-text access through the Vault Owner role, so you can do the first round trip (step 9) with the same token. For applications:

1. **Policy** with one rule per column (`READ` + lowercase redaction), a table rule for writes, and token-group rules for detokenize.
2. **Custom role** on the vault (`levels: ["vault"]`, no `permissions`), with the policy assigned.
3. **Service account** (credentials returned once; save to a secrets manager), assigned to the role. Leave `enforceSignedDataTokens` off.
4. Optional **row filters** (`customers.owner_id = $ctx.owner_id`) on every READ rule, with `enforceContextID`.

Validated request bodies and the rules the API enforces: [policies-and-access.md](policies-and-access.md).

## Step 9: First round trip

Use the `customer-pii` sample. All calls go to `$FLOW_VAULT_URL`.

**Insert** (save the Skyflow ID and the email token from the response):

```bash
curl -s -X POST "$FLOW_VAULT_URL/v2/records/insert" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'",
    "tableName": "customers",
    "upsert": { "uniqueColumns": ["email"] },
    "records": [
      { "data": { "email": "test.user@example.com", "full_name": "Test User", "ssn": "000-00-0000", "loyalty_points": 10, "owner_id": "user_123" } }
    ]
  }' | tee insert.json | jq '.records[0] | {skyflowID, httpCode, error}'
export SKYFLOW_ID=$(jq -r '.records[0].skyflowID' insert.json)
export EMAIL_TOKEN=$(jq -r '.records[0].tokens.email[0].token' insert.json)
```

**Get** (the source of truth; read your own writes here):

```bash
curl -s -X POST "$FLOW_VAULT_URL/v2/records/get" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'",
    "tableName": "customers",
    "skyflowIDs": ["'"$SKYFLOW_ID"'"],
    "columnRedactions": [
      { "columnName": "email", "redaction": "plain_text" },
      { "columnName": "ssn", "redaction": "ssn_last4" }
    ]
  }' | jq '.records[0].data'
```

**Detokenize** (the response array is under `response`):

```bash
curl -s -X POST "$FLOW_VAULT_URL/v2/tokens/detokenize" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'",
    "tokens": ["'"$EMAIL_TOKEN"'"],
    "tokenGroupRedactions": [
      { "tokenGroupName": "email_det_rtf", "redaction": "plain_text" }
    ]
  }' | jq '.response[0] | {value, httpCode, error}'
```

**Query** (eventually consistent: a just-inserted record can take a moment to appear; query must be enabled for the vault by Skyflow):

```bash
curl -s -X POST "$FLOW_VAULT_URL/v2/query" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'",
    "query": "SELECT skyflowid, full_name FROM customers WHERE email = '\''test.user@example.com'\'' LIMIT 10"
  }' | jq '.records'
```

Query is single-table `SELECT` only: no joins, aggregates, or `ORDER BY`; `LIMIT` up to your account maximum (100 by default). See [Supported SQL](../call-rest-apis/flow-vault-data-api.md#supported-sql).

Check `httpCode` on every record, not only the HTTP status: batches can return `207` with mixed results.

## Step 10: Files (if you have FILE columns)

1. `POST $FLOW_VAULT_URL/v2/files/upload` with `tableName`, optional `skyflowID`, and `columns: [{ "column": "id_document", "fileName": "passport.pdf" }]`. The response maps each column to a signed URL.
2. `curl -X PUT "$UPLOAD_URL" -H "Content-Type: application/pdf" --data-binary @passport.pdf`, with **no** Skyflow headers, before the URL expires.
3. Get the record: the file column is `null` until the upload lands, then `{ "fileStatus": "READY", "url", "urlExpiresAt", "fileName", "mimeType", "sizeBytes" }`. Download before `urlExpiresAt`; Get again for a fresh URL. Query never returns file URLs.

Full examples: [Files](../call-rest-apis/flow-vault-data-api.md#files).

## Guardrails

- **Get is the source of truth.** Query reads an eventually consistent copy; never use it to confirm a write.
- **Never put real PII in a sandbox or trial vault.** Use synthetic test values like the ones above.
- **Secrets come from the environment** (bearer tokens, service account keys, hashing secrets). Never echo them, paste them into the chat, or commit them.
- **Dry-run every create and update.** Updates replace the full schema; anything left out is deleted if it's empty, and changes to fields that already hold data are rejected.
- **Retry only failed items** on `429`/`5xx` with backoff, and make inserts idempotent with unique groups plus upsert.
- **Confirm destructive calls** (delete vault, delete records, delete files) with the user first.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `400` with `validationErrors` on create | Undefined token group, redaction, or hashing; unique group naming a missing column; option on the wrong type | Fix each `path`; dry-run again |
| `400` on create naming the vault name | Invalid characters or a duplicate name in the workspace | Use letters, digits, `-`, `_`; pick a new name |
| `400` "Table name should be present outside the records or inside each record" | `tableName` at request and record level | Use one place; multi-table inserts put it on every record only |
| `400` upsert column "doesn't have the Unique attribute" | `uniqueColumns` doesn't match a unique group exactly | List all columns of one group |
| `400` "Only one of skyflowID or limit or unique value or records" | More than one Get mode | Send exactly one mode |
| `400` "Invalid query..." | SQL outside the supported subset (joins, aggregates, table aliases, constant on the left, `LIMIT` above the maximum) | Rewrite to single-table `SELECT`; see Supported SQL |
| Inserted record missing from Query | Query is eventually consistent | Read with Get; retry the query shortly |
| `404` for a record you know exists | A row filter excludes it for this caller, or wrong table | Check the caller's `ctx` and policy row filters |
| `403` / policy check failed on columns | No rule grants the action, or the requested redaction is less redacted than the policy allows | Add a rule per column; request a granted redaction |
| Policy create fails: multiple columns | Two columns in one column rule | One rule per column |
| Policy create fails: redaction | Uppercase name, redaction on a non-READ rule, missing on READ ALLOW, or not listed on the column / token group | Lowercase; follow [policy rules](policies-and-access.md#policy-rules) |
| Role create fails on `levels` | Uppercase `VAULT` or `records.*` permissions | `levels: ["vault"]`; no permissions |
| Every detokenize denied for a service account | `enforceSignedDataTokens: true` | Set it to `false` |
| No `hashedData` in responses | Hashing secret not uploaded | Call upload secrets |
| `429` on some records | Rate limited | Retry those records with exponential backoff |
| Calls fail on the wrong host | Data call sent to the control-plane host or vice versa | Records, tokens, query, files, metrics → `$FLOW_VAULT_URL`; everything else → `$FLOW_MANAGEMENT_URL` |

## Related documentation

- [Flow Vault overview](https://docs.skyflow.com/docs/flow-vault)
- [Create and manage vaults](https://docs.skyflow.com/docs/flow-vault/manage-vaults)
- [Manage records](https://docs.skyflow.com/docs/flow-vault/records)
- [Upload and manage files](https://docs.skyflow.com/docs/flow-vault/files)
- [Tokenize and detokenize](https://docs.skyflow.com/docs/flow-vault/tokens)
- [Hash column data](https://docs.skyflow.com/docs/flow-vault/hashing)
- [Manage policies](https://docs.skyflow.com/docs/flow-vault/policies)
- [Flow Vault API reference](https://docs.skyflow.com/api/flow)
- Skill files: [schema-design.md](schema-design.md), [policies-and-access.md](policies-and-access.md), [flow-vault-api.md](../call-rest-apis/flow-vault-api.md)
