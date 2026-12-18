# Data API (Skyflow Vault)

The Data API handles data operations on a classic Skyflow Vault: inserting, retrieving, updating, deleting, tokenizing, detokenizing, querying, and managing files.

> **Using Flow Vault?** Flow Vault has a different Data API (different host, all-`POST` `/v2/records/*` endpoints, token groups). See [flow-vault-api.md](flow-vault-api.md).

**Base URL**: `$VAULT_URL` — your vault URL, for example `https://<clusterId>.vault.skyflowapis.com` (sandbox: `https://<clusterId>.vault.skyflowapis-preview.com`). Copy it from Studio → vault menu → **View vault details**.

**Authentication**: Bearer token required in all requests.

**OpenAPI Spec**: See [data.openapi.json](data.openapi.json) for complete request/response schemas.

## Common Headers

```text
Authorization: Bearer $SKYFLOW_BEARER_TOKEN
Content-Type: application/json
X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID   # optional, recorded in audit logs
skyflow-client-ip: <end-user IP>            # optional, recorded in audit logs
```

## Operations

| Operation | Method | Endpoint | operationId |
| --- | --- | --- | --- |
| Insert records | POST | `/v1/vaults/{vaultID}/{tableName}` | `insert_records` |
| Get records | GET | `/v1/vaults/{vaultID}/{tableName}` | `get_records` |
| Get record by ID | GET | `/v1/vaults/{vaultID}/{tableName}/{ID}` | `get_record_by_id` |
| Update record | PUT | `/v1/vaults/{vaultID}/{tableName}/{ID}` | `update_record` |
| Delete records | DELETE | `/v1/vaults/{vaultID}/{tableName}` | `delete_records` |
| Delete record | DELETE | `/v1/vaults/{vaultID}/{tableName}/{ID}` | `delete_record` |
| Batch operation | POST | `/v1/vaults/{vaultID}` | `batch_operation` |
| Tokenize | POST | `/v1/vaults/{vaultID}/tokenize` | `tokenize` |
| Detokenize | POST | `/v1/vaults/{vaultID}/detokenize` | `detokenize` |
| Get records by token | POST | `/v2/vaults/{vaultID}/records/get_by_tokens` | `get_record_by_token` |
| Query | POST | `/v1/vaults/{vaultID}/query` | `execute_query` |
| Upload file | POST | `/v2/vaults/{vaultID}/files/upload` | `upload_file_v2` |
| Get file upload URLs | POST | `/v2/vaults/{vaultID}/files/uploadURL` | `get_file_upload_urls` |
| Get files upload status | POST | `/v2/vaults/{vaultID}/files/uploadStatus` | `get_files_upload_status` |
| Get file scan status | GET | `/v1/vaults/{vaultID}/{tableName}/{ID}/files/{columnName}/scan-status` | `get_file_scan_status` |
| Delete file | DELETE | `/v1/vaults/{vaultID}/{tableName}/{ID}/files/{columnName}` | `delete_file` |

---

## INSERT - Store and Tokenize Data

**Endpoint**: `POST /v1/vaults/{vaultID}/{tableName}`
**Operation**: `insert_records`

Inserts one or more records and, with `tokenization: true`, returns tokens for columns that have tokenization enabled.

```bash
curl -X POST "$VAULT_URL/v1/vaults/$VAULT_ID/users" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "records": [
      {
        "fields": {
          "email": "user@example.com",
          "ssn": "123-45-6789"
        }
      }
    ],
    "tokenization": true
  }'
```

**Response**:

```json
{
  "records": [
    {
      "skyflow_id": "f8d8c7e4-63c7-4361-a89e-4e9a07e1ae9d",
      "tokens": {
        "email": "a4f1b2c3-6d7e-4f80-9a1b-2c3d4e5f6a7b",
        "ssn": "4512-8873-2290"
      }
    }
  ]
}
```

**Request Body**:

- `records`\* (array): Each item has `fields` (column → value) and, for bring-your-own-token inserts, `tokens` (column → token).
- `tokenization` (boolean): Return tokens for tokenized columns.
- `upsert` (string): Name of a **unique** column. If a record with the same value exists, it's updated instead of inserted.
- `homogeneous` (boolean): Require every record to have the same fields. Doesn't work with `upsert`.
- `byot` (string): Bring-your-own-token behavior: `DISABLE` (default), `ENABLE`, `ENABLE_STRICT`.

> When a single record in a multi-record request fails validation, Skyflow reports `422 Unprocessable Entity` for that record so you can tell record-level failures from request-level errors.

---

## GET RECORDS - Retrieve Data

**Endpoint**: `GET /v1/vaults/{vaultID}/{tableName}`
**Operation**: `get_records`

Retrieves records by Skyflow ID, by unique column values, or as a paginated list, with a redaction level.

```bash
curl -X GET "$VAULT_URL/v1/vaults/$VAULT_ID/users?skyflow_ids=f8d8c7e4-63c7-4361-a89e-4e9a07e1ae9d&redaction=MASKED" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN"
```

**Response**:

```json
{
  "records": [
    {
      "fields": {
        "skyflow_id": "f8d8c7e4-63c7-4361-a89e-4e9a07e1ae9d",
        "email": "u***@example.com",
        "ssn": "XXX-XX-6789"
      }
    }
  ]
}
```

**Query Parameters**:

- `skyflow_ids`: Skyflow IDs to return (repeat the parameter or comma-separate).
- `redaction`: `DEFAULT`, `REDACTED`, `MASKED`, or `PLAIN_TEXT` (subject to your policies).
- `tokenization` (boolean): Return tokens instead of values. Can't be combined with `redaction`.
- `fields`: Columns to return.
- `column_name` + `column_values`: Look up records by values of a unique column (instead of `skyflow_ids`).
- `offset`, `limit`, `order_by`: Pagination and ordering for list reads.
- `downloadURL` (boolean): Return download URLs for file columns (valid 15 minutes).
- `returnFileMetadata` (boolean): Return file metadata for file columns.

`GET /v1/vaults/{vaultID}/{tableName}/{ID}` (`get_record_by_id`) returns a single record and accepts `redaction`, `tokenization`, `fields`, `downloadURL`, and `returnFileMetadata`.

---

## UPDATE - Modify an Existing Record

**Endpoint**: `PUT /v1/vaults/{vaultID}/{tableName}/{ID}`
**Operation**: `update_record`

Updates the specified fields of one record. Fields you don't send are left unchanged.

```bash
curl -X PUT "$VAULT_URL/v1/vaults/$VAULT_ID/users/f8d8c7e4-63c7-4361-a89e-4e9a07e1ae9d" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "record": {
      "fields": {
        "email": "newemail@example.com"
      }
    },
    "tokenization": true
  }'
```

**Response**:

```json
{
  "skyflow_id": "f8d8c7e4-63c7-4361-a89e-4e9a07e1ae9d",
  "tokens": {
    "email": "b7c8d9e0-1f2a-4b3c-8d4e-5f6a7b8c9d0e"
  }
}
```

**Request Body**:

- `record.fields` (object): Column → new value.
- `record.tokens` (object): Column → token, for bring-your-own-token updates.
- `tokenization` (boolean): Return tokens for updated tokenized columns.
- `byot` (string): `DISABLE`, `ENABLE`, or `ENABLE_STRICT`.

---

## DELETE - Remove Records

**Endpoint**: `DELETE /v1/vaults/{vaultID}/{tableName}`
**Operation**: `delete_records`

Permanently removes records from a table. To delete one record by ID, use `DELETE /v1/vaults/{vaultID}/{tableName}/{ID}` (`delete_record`).

```bash
curl -X DELETE "$VAULT_URL/v1/vaults/$VAULT_ID/users" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "skyflow_ids": [
      "f8d8c7e4-63c7-4361-a89e-4e9a07e1ae9d",
      "a1b2c3d4-5678-90ab-cdef-1234567890ab"
    ]
  }'
```

**Response**:

```json
{
  "RecordIDResponse": [
    "f8d8c7e4-63c7-4361-a89e-4e9a07e1ae9d",
    "a1b2c3d4-5678-90ab-cdef-1234567890ab"
  ]
}
```

**Request Body**:

- `skyflow_ids` (array): Skyflow IDs to delete. `["*"]` deletes **every** record in the table — confirm with the user before ever sending it.

---

## BATCH - Multiple Operations in One Request

**Endpoint**: `POST /v1/vaults/{vaultID}`
**Operation**: `batch_operation`

Runs several insert, update, get, or delete operations, across tables, in one request.

```bash
curl -X POST "$VAULT_URL/v1/vaults/$VAULT_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "records": [
      {
        "tableName": "users",
        "method": "POST",
        "fields": { "email": "user@example.com" },
        "tokenization": true
      },
      {
        "tableName": "users",
        "method": "PUT",
        "ID": "f8d8c7e4-63c7-4361-a89e-4e9a07e1ae9d",
        "fields": { "email": "updated@example.com" }
      }
    ],
    "continueOnError": true
  }'
```

**Request Body**:

- `records`\* (array): Each item needs `tableName`, `method` (`POST`, `PUT`, `GET`, `DELETE`), and `fields` (for `POST`/`PUT`). Optional: `ID` (for `GET`/`PUT`/`DELETE`), `redaction`, `tokenization`, `upsert`, `tokens`, `batchID` (operations sharing a `batchID` run sequentially), `downloadURL`, `returnFileMetadata`.
- `continueOnError` (boolean): Keep going when an operation fails; each result carries its own status.

---

## TOKENIZE - Get Tokens for Existing Values

**Endpoint**: `POST /v1/vaults/{vaultID}/tokenize`
**Operation**: `tokenize`

Returns tokens for values that are already stored in the vault.

```bash
curl -X POST "$VAULT_URL/v1/vaults/$VAULT_ID/tokenize" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "tokenizationParameters": [
      { "value": "user@example.com", "table": "users", "column": "email" }
    ]
  }'
```

**Request Body**:

- `tokenizationParameters`\* (array): Each item has `value` plus either `table` + `column` or `columnGroup`.

---

## DETOKENIZE - Retrieve Original Values

**Endpoint**: `POST /v1/vaults/{vaultID}/detokenize`
**Operation**: `detokenize`

Converts tokens back to values, subject to your policies and the redaction you request.

```bash
curl -X POST "$VAULT_URL/v1/vaults/$VAULT_ID/detokenize" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "detokenizationParameters": [
      { "token": "a4f1b2c3-6d7e-4f80-9a1b-2c3d4e5f6a7b", "redaction": "PLAIN_TEXT" }
    ],
    "continueOnError": true
  }'
```

**Response**:

```json
{
  "records": [
    {
      "token": "a4f1b2c3-6d7e-4f80-9a1b-2c3d4e5f6a7b",
      "valueType": "STRING",
      "value": "user@example.com"
    }
  ]
}
```

**Request Body**:

- `detokenizationParameters`\* (array): Each item has `token`\* and optional `redaction` (`DEFAULT`, `REDACTED`, `MASKED`, `PLAIN_TEXT`).
- `downloadURL` (boolean): Return download URLs for file tokens (valid 15 minutes).
- `continueOnError` (boolean): Return per-token errors instead of failing the whole request.

---

## GET RECORDS BY TOKEN - Look Up Records from Tokens

**Endpoint**: `POST /v2/vaults/{vaultID}/records/get_by_tokens`
**Operation**: `get_record_by_token`

Returns the record that each token belongs to.

```bash
curl -X POST "$VAULT_URL/v2/vaults/$VAULT_ID/records/get_by_tokens" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "tokens": ["a4f1b2c3-6d7e-4f80-9a1b-2c3d4e5f6a7b"],
    "redaction": "masked"
  }'
```

**Response**:

```json
{
  "records": [
    {
      "token": "a4f1b2c3-6d7e-4f80-9a1b-2c3d4e5f6a7b",
      "table_name": "users",
      "fields": {
        "skyflow_id": "f8d8c7e4-63c7-4361-a89e-4e9a07e1ae9d",
        "email": "u***@example.com"
      }
    }
  ]
}
```

**Request Body**:

- `tokens`\* (array): Tokens to look up.
- `redaction` (string): `redacted`, `masked`, or `plain_text` — **lowercase** for this endpoint.

Per-token failures come back as items with `error` and `http_code`.

---

## QUERY - SQL Queries

**Endpoint**: `POST /v1/vaults/{vaultID}/query`
**Operation**: `execute_query`

Runs a SQL `SELECT` against vault data. Returns up to 25 records per query; page with `LIMIT`/`OFFSET`.

```bash
curl -X POST "$VAULT_URL/v1/vaults/$VAULT_ID/query" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "SELECT * FROM users WHERE skyflow_id = '\''f8d8c7e4-63c7-4361-a89e-4e9a07e1ae9d'\''"
  }'
```

**Response**:

```json
{
  "records": [
    {
      "fields": {
        "skyflow_id": "f8d8c7e4-63c7-4361-a89e-4e9a07e1ae9d",
        "email": "u***@example.com",
        "ssn": "XXX-XX-6789"
      }
    }
  ]
}
```

**Supported SQL**:

- Commands: `SELECT`
- Operators: `>`, `<`, `=`, `AND`, `OR`, `NOT`, `LIKE`, `ILIKE`, `NULL`, `NOT NULL`
- Keywords: `FROM`, `JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `FULL JOIN`, `WHERE`, `OFFSET`, `LIMIT`
- Functions: `AVG()`, `SUM()`, `COUNT()`, `MIN()`, `MAX()`, `REDACTION()`

---

## FILES - Upload, Check, and Delete Files

Columns with the file data type store binary files. There are two ways to upload.

### Upload a file directly

**Endpoint**: `POST /v2/vaults/{vaultID}/files/upload`
**Operation**: `upload_file_v2`

Uploads one file (multipart form) to a new record, or to an existing record when you pass `skyflowID`.

```bash
curl -X POST "$VAULT_URL/v2/vaults/$VAULT_ID/files/upload" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -F "tableName=documents" \
  -F "columnName=passport_scan" \
  -F "skyflowID=$SKYFLOW_ID" \
  -F "returnFileMetadata=true" \
  -F "file=@passport.pdf"
```

**Form fields**: `tableName`\*, `columnName`\*, `file`\* (one file per request), `skyflowID` (omit to create a new record), `returnFileMetadata`.

**Response**: `{ "skyflowID": "...", "fileMetadata": { ... } }`.

### Upload with signed URLs (large or many files)

**Endpoint**: `POST /v2/vaults/{vaultID}/files/uploadURL`
**Operation**: `get_file_upload_urls`

Returns signed upload URLs for one or more file columns. Upload each file's bytes directly to its signed URL, then check progress with `uploadStatus`.

```bash
curl -X POST "$VAULT_URL/v2/vaults/$VAULT_ID/files/uploadURL" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "records": [
      {
        "tableName": "documents",
        "skyflowID": "f8d8c7e4-63c7-4361-a89e-4e9a07e1ae9d",
        "fileColumns": [
          { "columnName": "passport_scan", "fileName": "passport.pdf" }
        ]
      }
    ]
  }'
```

**Request Body**: `records`\* — each with `tableName`\*, `fileColumns`\* (`columnName`\*, `fileName`\*), and optional `skyflowID`.

**Response**: `records[]`, each with `fields` (column → signed URL), or `error` and `http_code`.

### Check upload and scan status

**Endpoint**: `POST /v2/vaults/{vaultID}/files/uploadStatus`
**Operation**: `get_files_upload_status`

```bash
curl -X POST "$VAULT_URL/v2/vaults/$VAULT_ID/files/uploadStatus" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "records": [
      {
        "tableName": "documents",
        "skyflowID": "f8d8c7e4-63c7-4361-a89e-4e9a07e1ae9d",
        "fileColumns": ["passport_scan"]
      }
    ]
  }'
```

For a single file you can also call `GET /v1/vaults/{vaultID}/{tableName}/{ID}/files/{columnName}/scan-status` (`get_file_scan_status`), which returns `av_scan_status` (for example `SCAN_CLEAN` or `SCAN_INFECTED`). Infected files can't be downloaded.

### Delete a file

`DELETE /v1/vaults/{vaultID}/{tableName}/{ID}/files/{columnName}` (`delete_file`) removes the file from the column and keeps the record.

---

## Redaction Levels

| Level | Description |
| --- | --- |
| `PLAIN_TEXT` | Unmasked data (requires permissions) |
| `MASKED` | Partially masked (for example `XXX-XX-6789`) |
| `REDACTED` | Fully redacted (for example `*********`) |
| `DEFAULT` | Uses the column's default redaction |

`get_by_tokens` uses the same levels in lowercase (`plain_text`, `masked`, `redacted`) and has no `DEFAULT`.
