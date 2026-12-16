# Pipelines API

Pipelines move large volumes of file-based data into, out of, or through Skyflow. A pipeline is an **asynchronous batch job bound to one vault**: you create it once (source, destination, action, mappings), then start **runs** on demand. Each run has a state and produces report files.

For the end-to-end workflow (choosing a tool, datastore access, recipes), see the [run-pipelines skill](../run-pipelines/SKILL.md).

**Base URL**: `$MANAGEMENT_URL` (`https://manage.skyflowapis.com`; sandbox `https://manage.skyflowapis-preview.com`)

**Headers on every call**:

- `Authorization: Bearer $SKYFLOW_BEARER_TOKEN`
- `X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID`
- `Content-Type: application/json` on calls with a body

**OpenAPI spec**: operations tagged `Pipelines` in [management.openapi.json](management.openapi.json)

---

## Concepts

| Concept | Summary |
|---|---|
| Pipeline | Stored configuration: `vaultID`, `action`, `source`, `destination`, `dataMappings`, `reportOptions`, `runTriggers` |
| Run | One execution of a pipeline. Started with run-pipeline, identified by `runID` |
| Trigger | Only `ON_DEMAND` exists. `runTriggers: ["ON_DEMAND"]` is required on create. There is no scheduling: start runs with the API (or from your own scheduler) |
| Concurrency | By default one run per account is active at a time. Additional runs wait in `QUEUED`. If too many runs are already queued, run-pipeline returns an error asking you to wait |
| Reports | Presigned URLs on the run object. They expire **7 days** after the run |
| Account enablement | `DEIDENTIFY` and `EXPORT` actions, and pipelines on Flow Vault, are enabled per account by Skyflow |

### Roles

| Task | Role |
|---|---|
| Create, update, delete pipelines | Pipeline Manager. The docs also require **Vault Owner** on the service account that creates the pipeline |
| Run, stop, and monitor runs | Pipeline Invoker or Pipeline Manager |
| Manage PGP encryption keys | Pipeline Manager, Vault Owner, or Account Admin |
| Create Detect configurations (for Detect pipelines) | Detect Manager |

### Actions

| Action | What it does | `source` | `destination` | `dataMappings` |
|---|---|---|---|---|
| `IMPORT` | Inserts records into the vault (upsert when `primaryKey` is set) | Required | Not allowed | Required |
| `UPDATE` | Updates existing records by `skyflow_id` | Required (CSV only) | Not allowed | Required |
| `TOKENIZE` | Inserts records into the vault and writes a copy of each file with values replaced by tokens | Required | Required | Required |
| `DETOKENIZE` | Replaces tokens in each file with plaintext values from the vault | Required | Required | Required (`sourceField` only) |
| `DEIDENTIFY` | Runs Detect over each whole file and writes redacted output. **Beta, Skyflow-configured** (see [Detect pipelines](#detect-pipelines-deidentify)) | Required | Required | Not allowed |
| `TRANSFER` | Copies files from source to destination without processing them | Required | Required | Not allowed |
| `EXPORT` | Exports vault table columns to a PGP-encrypted CSV. Enabled per account by Skyflow | Not allowed | Required, PGP-encrypted | Required (vault columns only) |

Full per-action rules, formats, and outputs: [run-pipelines/actions-and-formats.md](../run-pipelines/actions-and-formats.md).

### Data formats

`dataFormat` values: `CSV`, `TSV`, `PSV`, `JSON`, `PARQUET`, `ACH`, `METRO2`, `FIXED_WIDTH`, `TEXT`, `ANY`.

- `source.dataFormat` and `destination.dataFormat` **must be identical**. Pipelines don't convert formats.
- Supported source formats per action:

| Action | Formats |
|---|---|
| `IMPORT` | CSV, TSV, PSV, JSON, ACH, FIXED_WIDTH |
| `UPDATE` | CSV |
| `TOKENIZE` | CSV, TSV, PSV, JSON, PARQUET, ACH, FIXED_WIDTH |
| `DETOKENIZE` | CSV, TSV, PSV, JSON, PARQUET, METRO2, ACH, FIXED_WIDTH |
| `DEIDENTIFY` | Skyflow sets the format when it configures the pipeline |
| `TRANSFER` | Any format, including `ANY` (same value on both sides) |
| `EXPORT` | Destination `CSV` |

- Fixed-width records that span several lines: replace `dataFormat` with `"fixedWidthFormat": {"linesPerRecord": 3}`. Don't send both on the same datastore; that's rejected.

### Datastores

Each `source` or `destination` names exactly one datastore type:

| Type | Object | Notes |
|---|---|---|
| Amazon S3 | `s3Bucket: {name, region, assumedRoleARN}` | Cross-account IAM role in your AWS account. Setup: [datastore-setup.md](../run-pipelines/datastore-setup.md#amazon-s3) |
| SFTP server | `ftpServer: {transferProtocol: "SFTP", plainText or encrypted}` | `SFTP` is the only protocol (FTPS isn't supported). `plainText` needs `hostname`, `port` (a string), `username`, and exactly one of `password` or `sshKeyID`. `skyflowHosted` is no longer supported |

Other storage (for example Google Cloud Storage): contact Skyflow.

### `fileNameRegexes`

| On | Meaning |
|---|---|
| `source` | One or more Go regular expressions. Each is matched from the **start** of the full object key (S3) or absolute path (SFTP), so `input/cards` also matches `input/cards_2026.csv`. End a pattern with `$` to require an exact match. S3 keys have no leading slash (`input/cards\.csv$`). SFTP patterns must start with `/` and their directory part must be a literal, existing directory that the pipeline walks recursively |
| `destination` | **Exactly one** entry: the output directory (`tokenized/` on S3, `/home/skyflow/outbound` on SFTP). Output files keep the source file's base name |

Remember JSON escaping: the regex `\.csv$` is written `"\\.csv$"` inside JSON.

### `dataMappings`

An array with at most one entry per vault table:

```json
{
  "tableName": "cards",
  "primaryKey": "card_id",
  "fieldMapping": [
    {
      "sourceField": { "columnName": "card_number" },
      "columnName": "card_number"
    }
  ]
}
```

| Field | Rules |
|---|---|
| `tableName` | Vault table. Required for `IMPORT`, `TOKENIZE`, `UPDATE`, `EXPORT`. **Must be omitted** for `DETOKENIZE` |
| `primaryKey` | Optional, `IMPORT`/`TOKENIZE` only. Must be a column marked unique in the vault schema. When set, rows whose key already exists update that record (upsert), so re-running a file doesn't create duplicates. Not allowed for `UPDATE`, `DETOKENIZE`, `EXPORT` |
| `fieldMapping[].sourceField` | Exactly one locator that matches the source format: `columnName` (CSV, TSV, PSV, PARQUET), `jsonFieldName` (JSON), `fieldName` (ACH, METRO2), or `fixedWidthField` (FIXED_WIDTH) |
| `fieldMapping[].sourceField.tokenColumnName` | Bring your own tokens (BYOT): names the source column holding an existing token for this value. `IMPORT`/`TOKENIZE` with **CSV** only. When you use BYOT, every mapping to a tokenized column needs a `tokenColumnName`; you can't mix BYOT and Skyflow-generated tokens in one pipeline (use two pipelines) |
| `fieldMapping[].columnName` | Vault column to write. Required for `IMPORT`, `TOKENIZE`, `UPDATE`, `EXPORT`. **Must be omitted** for `DETOKENIZE`. A column may appear only once per mapping |
| `conditions` | Don't send. The published schema lacks the field that names which source column a condition tests, and the API rejects conditions without it. Filter the source file before the run instead |

JSON `jsonFieldName` paths must go through a top-level array: `customers[].email` or `customers[].cards[].number`. All mappings must share the same top-level array, and only one nested array is allowed. A top-level field such as `email` is rejected.

### `reportOptions`

| Field | Rules |
|---|---|
| `recordIdentifiers` | Source fields copied into reports so you can trace rows. CSV, TSV, PSV, PARQUET (column names) and JSON (`array[].field` paths) only. Never pick sensitive fields |
| `eventTypesToEmit` | Only `pipelineRun.fileCompleted` (opt-in). `pipelineRun.started` and `pipelineRun.completed` are always emitted |
| `exportDirectoryTrim` | Keeps part of the source directory tree under the destination directory instead of only the base name. Set one of `trimPrefix` (`"in/2026"`: `in/2026/may/a.csv` → `may/a.csv`), `trimUntilDirectory` (`"may"` → `may/a.csv`), or `trimUntilDepth` (`1` keeps the last directory → `may/a.csv`). Not for `IMPORT`, `UPDATE`, `EXPORT` |
| `recordsPerFile` | `EXPORT` only, minimum 25 |

---

## CREATE PIPELINE - Define a pipeline

**Endpoint**: `POST /v1/pipelines`
**Operation**: `create-pipeline`

Creates a pipeline. Creating doesn't run it.

```bash
curl -X POST "$MANAGEMENT_URL/v1/pipelines" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "import_cards_from_s3",
    "description": "Bulk import of card records",
    "vaultID": "'"$VAULT_ID"'",
    "action": "IMPORT",
    "runTriggers": ["ON_DEMAND"],
    "source": {
      "dataFormat": "CSV",
      "fileNameRegexes": ["inbound/cards/.*\\.csv$"],
      "s3Bucket": {
        "name": "acme-skyflow-inbound",
        "region": "us-west-2",
        "assumedRoleARN": "arn:aws:iam::123456789012:role/skyflow-pipelines-access"
      }
    },
    "dataMappings": [
      {
        "tableName": "cards",
        "primaryKey": "card_id",
        "fieldMapping": [
          { "sourceField": { "columnName": "card_id" }, "columnName": "card_id" },
          { "sourceField": { "columnName": "cardholder_name" }, "columnName": "cardholder_name" },
          { "sourceField": { "columnName": "card_number" }, "columnName": "card_number" },
          { "sourceField": { "columnName": "expiry_month" }, "columnName": "expiry_month" },
          { "sourceField": { "columnName": "expiry_year" }, "columnName": "expiry_year" }
        ]
      }
    ],
    "reportOptions": {
      "recordIdentifiers": ["card_id"]
    }
  }'
```

**Response**:

```json
{
  "ID": "c0096cc35a9d406a8d6cd1358995f01c"
}
```

**Request Body**:

- `name`*: Unique per vault. Letters, digits, and underscores are safe
- `vaultID`*: Vault the pipeline reads from or writes to
- `action`*: `IMPORT`, `UPDATE`, `TOKENIZE`, `DETOKENIZE`, `TRANSFER`, `EXPORT`, `DEIDENTIFY`
- `runTriggers`*: Must include `ON_DEMAND`
- `source`: Required for every action except `EXPORT`
  - `dataFormat`*, `fileNameRegexes`*, plus exactly one of `s3Bucket` or `ftpServer`
  - `encryptionProtocol` + `encryptionKeyID`: decrypt PGP-encrypted source files (`"PGP"`). Set both or neither. The key must have a private key
  - `fixedWidthFormat`: see [Data formats](#data-formats)
  - `excludeFiles`: path of a CSV listing file names to skip
- `destination`: Required for `TOKENIZE`, `DETOKENIZE`, `TRANSFER`, `EXPORT`, `DEIDENTIFY`; rejected for `IMPORT` and `UPDATE`
  - `dataFormat`*, `fileNameRegexes`* (exactly one directory), plus one datastore
  - `encryptionProtocol` + `encryptionKeyID`: PGP-encrypt output files with the key's public key. Encrypted files get a `.pgp` suffix. Required for `EXPORT`
- `dataMappings`: See [`dataMappings`](#datamappings). Required except for `TRANSFER` and `DEIDENTIFY`, where it must be omitted
- `reportOptions`: See [`reportOptions`](#reportoptions)
- `displayName`, `description`: Optional labels

> **Verify after create.** The API silently ignores unknown or misspelled fields. A typo such as `fileNameRegex` (missing `es`) or `tokenColumn` (instead of `tokenColumnName`) vanishes without an error. Always run [GET PIPELINE](#get-pipeline---get-a-pipeline) right after create and compare it with what you sent.

---

## LIST PIPELINES - List the pipelines in a vault

**Endpoint**: `GET /v1/pipelines`
**Operation**: `list-pipelines`

Lists the pipelines in one vault that you can access.

```bash
curl -X GET "$MANAGEMENT_URL/v1/pipelines?vaultID=$VAULT_ID&limit=25&offset=0" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

**Response**:

```json
{
  "pipelines": [
    {
      "ID": "c0096cc35a9d406a8d6cd1358995f01c",
      "name": "import_cards_from_s3",
      "description": "Bulk import of card records",
      "action": "IMPORT",
      "status": "CREATED",
      "runTriggers": ["ON_DEMAND"],
      "source": {
        "dataFormat": "CSV",
        "fileNameRegexes": ["inbound/cards/.*\\.csv$"],
        "s3Bucket": {
          "name": "acme-skyflow-inbound",
          "region": "us-west-2",
          "assumedRoleARN": "arn:aws:iam::123456789012:role/skyflow-pipelines-access"
        }
      },
      "dataMappings": [
        {
          "tableName": "cards",
          "primaryKey": "card_id",
          "fieldMapping": [
            { "sourceField": { "columnName": "card_number" }, "columnName": "card_number" }
          ]
        }
      ]
    }
  ]
}
```

**Query Parameters**:

- `vaultID`*: Vault whose pipelines to list. The published spec doesn't list this parameter, but the API returns an error without it
- `filterOps.name`: Exact pipeline name
- `sortOps.sortBy`: Field to sort by, in camel case (for example `name`)
- `sortOps.orderBy`: `ASCENDING` or `DESCENDING`
- `limit`: Page size, default 25, maximum 25
- `offset`: Records to skip

---

## GET PIPELINE - Get a pipeline

**Endpoint**: `GET /v1/pipelines/{ID}`
**Operation**: `get-pipeline`

Returns one pipeline's configuration. SFTP passwords and usernames are never returned.

```bash
curl -X GET "$MANAGEMENT_URL/v1/pipelines/$PIPELINE_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

**Response**:

```json
{
  "pipeline": {
    "ID": "4f1a03c42947499bbf6a9765f6d06a50",
    "name": "tokenize_partner_feed",
    "action": "TOKENIZE",
    "status": "CREATED",
    "runTriggers": ["ON_DEMAND"],
    "source": {
      "dataFormat": "CSV",
      "fileNameRegexes": ["/home/acme/outbound/customers_.*\\.csv$"],
      "ftpServer": {
        "transferProtocol": "SFTP",
        "plainText": {
          "hostname": "sftp.acme-partner.example",
          "port": "22"
        }
      }
    },
    "destination": {
      "dataFormat": "CSV",
      "fileNameRegexes": ["tokenized/"],
      "s3Bucket": {
        "name": "acme-tokenized-data",
        "region": "us-east-1",
        "assumedRoleARN": "arn:aws:iam::123456789012:role/skyflow-pipelines-access"
      }
    },
    "dataMappings": [
      {
        "tableName": "customers",
        "primaryKey": "customer_id",
        "fieldMapping": [
          { "sourceField": { "columnName": "customer_id" }, "columnName": "customer_id" },
          { "sourceField": { "columnName": "email" }, "columnName": "email" },
          { "sourceField": { "columnName": "ssn" }, "columnName": "ssn" }
        ]
      }
    ],
    "reportOptions": {
      "recordIdentifiers": ["customer_id"]
    }
  }
}
```

**Path Parameters**:

- `ID`*: Pipeline ID from create or list

---

## UPDATE PIPELINE - Change labels, credentials, keys, or report options

**Endpoint**: `PATCH /v1/pipelines/{ID}`
**Operation**: `update-pipeline`

Updates a limited set of fields. Send only the fields to change.

```bash
curl -X PATCH "$MANAGEMENT_URL/v1/pipelines/$PIPELINE_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Nightly partner feed, rotated SFTP password",
    "source": {
      "ftpServer": {
        "plainText": {
          "username": "skyflow-pipelines",
          "password": "'"$SFTP_PASSWORD"'"
        }
      }
    },
    "reportOptions": {
      "eventTypesToEmit": ["pipelineRun.fileCompleted"]
    }
  }'
```

**Response**:

```json
{
  "ID": "4f1a03c42947499bbf6a9765f6d06a50"
}
```

**Updatable fields**:

- `name`, `displayName`, `description`
- `source` / `destination`:
  - `encryptionKeyID`: swap the PGP key, only on a datastore that was created with encryption
  - `ftpServer.plainText`: `username` with exactly one of `password` or `sshKeyID`. `username` is required whenever you change the password or SSH key. Only on SFTP datastores
- `runTriggers`: must still include `ON_DEMAND`
- `reportOptions`

Everything else is fixed after create: `action`, `vaultID`, `dataFormat`, datastore type, bucket, host, `dataMappings`, and `fileNameRegexes`. To change file patterns for one run, pass `fileNameRegexes` to [RUN PIPELINE](#run-pipeline---start-a-run). To change anything else, create a new pipeline (pipeline names must be unique per vault) and delete the old one.

---

## DELETE PIPELINE - Delete a pipeline

**Endpoint**: `DELETE /v1/pipelines/{ID}`
**Operation**: `delete-pipeline`

Deletes a pipeline. Stop any active run first.

```bash
curl -X DELETE "$MANAGEMENT_URL/v1/pipelines/$PIPELINE_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

**Response**:

```json
{
  "ID": "c0096cc35a9d406a8d6cd1358995f01c"
}
```

**Path Parameters**:

- `ID`*: Pipeline ID

---

## RUN PIPELINE - Start a run

**Endpoint**: `POST /v1/pipelines/{ID}/run`
**Operation**: `run-pipeline`

Starts a run and returns its `runID`. The run starts in `INITIALIZING` or `QUEUED`. Always send a JSON body, `{}` when you don't override anything.

```bash
curl -X POST "$MANAGEMENT_URL/v1/pipelines/$PIPELINE_ID/run" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{}'
```

Run only today's files and write them to a dated directory:

```bash
curl -X POST "$MANAGEMENT_URL/v1/pipelines/$PIPELINE_ID/run" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "fileNameRegexes": ["inbound/cards/2026-12-14/.*\\.csv$"],
    "exportDirectory": "tokenized/2026-12-14/"
  }'
```

**Response**:

```json
{
  "runID": "bb0627f3a342448d91d3b35ed0e08e42"
}
```

**Request Body**:

- `fileNameRegexes`: Replaces the source patterns for this run only (same rules as on create)
- `exportDirectory`: Replaces the destination directory for this run only

---

## GET PIPELINE RUN - Get a run's state and reports

**Endpoint**: `GET /v1/pipelines/{pipelineID}/runs/{ID}`
**Operation**: `get-pipeline-run`

Returns the run's state and report URLs. Poll it until the state is terminal.

```bash
curl -X GET "$MANAGEMENT_URL/v1/pipelines/$PIPELINE_ID/runs/$RUN_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

**Response**:

```json
{
  "pipelineRun": {
    "ID": "bb0627f3a342448d91d3b35ed0e08e42",
    "pipelineID": "c0096cc35a9d406a8d6cd1358995f01c",
    "state": "PARTIALLY_SUCCEEDED",
    "tokenFileURL": "https://example-reports.s3.amazonaws.com/runs/bb0627f3/tokens.csv?X-Amz-Expires=604800&X-Amz-Signature=3f9a",
    "parserErrorFileURL": "https://example-reports.s3.amazonaws.com/runs/bb0627f3/parser-errors.csv?X-Amz-Expires=604800&X-Amz-Signature=7c21",
    "vaultErrorFileURL": "https://example-reports.s3.amazonaws.com/runs/bb0627f3/vault-errors.csv?X-Amz-Expires=604800&X-Amz-Signature=a0d4"
  }
}
```

**Path Parameters**:

- `pipelineID`*: Pipeline ID
- `ID`*: Run ID from run-pipeline

**Response fields** (`pipelineRun`):

| Field | Meaning |
|---|---|
| `state` | See [Run states](#run-states) |
| `error` | Reason the run failed, when `state` is `FAILED` |
| `tokenFileURL` | Token report: source record identifiers, `skyflow_id`, table, and (for `TOKENIZE`) tokens. `IMPORT`, `TOKENIZE`, `UPDATE`. Reports with more than 100,000 records are split into several files |
| `parserErrorFileURL` | Rows the pipeline couldn't parse, so it never sent them to the vault. Every action except `EXPORT` |
| `vaultErrorFileURL` | Rows the vault rejected, with the error. `IMPORT`, `TOKENIZE`, `DETOKENIZE`, `UPDATE`, `EXPORT` |
| `deidentifyReportFileURL` | `DEIDENTIFY` only: one CSV row per input file (see [Detect pipelines](#detect-pipelines-deidentify)) |

All URLs are presigned and **expire 7 days after the run**. Download what you need to keep. If a URL field contains a message instead of an `https://` URL, that report couldn't be generated; the message says why.

### Run states

| State | Meaning | Terminal |
|---|---|---|
| `INITIALIZING` | Run accepted, being set up | No |
| `QUEUED` | Waiting for a free run slot (one active run per account by default) | No |
| `RUNNING` | Processing files | No |
| `SUSPENDED` | Paused by the service; it returns to `QUEUED` and resumes on its own | No |
| `SUCCEEDED` | Finished | Yes |
| `PARTIALLY_SUCCEEDED` | Finished, but some rows or files failed (non-fatal errors). Read the error reports | Yes |
| `FAILED` | A fatal error stopped the run. See `error` | Yes |
| `STOPPED` | Stopped with stop-pipeline-run | Yes |

`PARTIALLY_SUCCEEDED` isn't in the published enum yet, but runs can return it. Some accounts still get `SUCCEEDED` when rows failed, so **check `parserErrorFileURL` and `vaultErrorFileURL` even on `SUCCEEDED`**.

Lifecycle: `INITIALIZING` → `QUEUED` → `RUNNING` → `SUCCEEDED` | `PARTIALLY_SUCCEEDED` | `FAILED`. `QUEUED` or `RUNNING` → `STOPPED` on request. `RUNNING` → `SUSPENDED` → `QUEUED` when the service pauses a run and later resumes it; keep polling.

Polling: wait 30 seconds before the first poll, then back off (30 s, 60 s, 120 s, capped at 5 minutes). Large runs can take hours. Prefer [webhooks](#webhook-events) for long runs.

---

## LIST PIPELINE RUNS - List a pipeline's runs

**Endpoint**: `GET /v1/pipelines/{pipelineID}/runs`
**Operation**: `list-pipeline-runs`

Lists runs for one pipeline.

```bash
curl -X GET "$MANAGEMENT_URL/v1/pipelines/$PIPELINE_ID/runs?filterOps.state=FAILED&limit=25&offset=0" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

**Response**:

```json
{
  "pipelineRuns": [
    {
      "ID": "bb0627f3a342448d91d3b35ed0e08e42",
      "pipelineID": "c0096cc35a9d406a8d6cd1358995f01c",
      "state": "FAILED",
      "error": "Failed to initialize source datastore. Verify the role and bucket permissions.",
      "parserErrorFileURL": "https://example-reports.s3.amazonaws.com/runs/bb0627f3/parser-errors.csv?X-Amz-Expires=604800&X-Amz-Signature=7c21"
    }
  ]
}
```

**Path Parameters**:

- `pipelineID`*: Pipeline ID

**Query Parameters**:

- `filterOps.state`: Only runs in this state. The spec documents `SUCCEEDED` and `FAILED`
- `limit`: Page size
- `offset`: Records to skip

---

## STOP PIPELINE RUN - Stop a queued or running run

**Endpoint**: `POST /v1/pipelines/{ID}/runs/{runID}/stop`
**Operation**: `stop-pipeline-run`

Cancels a `QUEUED` or `RUNNING` run. Work already written (records inserted, files exported) isn't rolled back.

```bash
curl -X POST "$MANAGEMENT_URL/v1/pipelines/$PIPELINE_ID/runs/$RUN_ID/stop" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{}'
```

**Response**:

```json
{
  "runID": "bb0627f3a342448d91d3b35ed0e08e42"
}
```

**Path Parameters**:

- `ID`*: Pipeline ID
- `runID`*: Run ID

---

## PGP encryption keys

PGP keys belong to the **account** and any pipeline in it can use them by ID. Use them to:

- **Decrypt inbound files** (`source.encryptionKeyID`): the key needs a private key. Either let Skyflow generate the pair and give the returned public key to whoever encrypts the files, or upload your own passphrase-protected private key.
- **Encrypt outbound files** (`destination.encryptionKeyID`): the key needs a public key, normally the recipient's.
- **Decrypt SFTP credentials** sent as `ftpServer.encrypted` (see [datastore-setup.md](../run-pipelines/datastore-setup.md#encrypted-sftp-credentials)).

Key material always goes **inside `pgpKey`**. A flat `passphrase` or `publicKey` at the top level is silently ignored, and Skyflow then generates a new key pair instead of using yours.

## CREATE PIPELINE ENCRYPTION KEY - Generate or upload a PGP key

**Endpoint**: `POST /v1/accounts/{accountID}/pipelines/encryptionKeys`
**Operation**: `AccountService_CreatePipelineEncryptionKey`

Creates a PGP key for pipelines. Omit `pgpKey` to have Skyflow generate a key pair (Skyflow keeps the private key).

```bash
curl -X POST "$MANAGEMENT_URL/v1/accounts/$SKYFLOW_ACCOUNT_ID/pipelines/encryptionKeys" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "encryptionProtocol": "PGP"
  }'
```

Upload a recipient's public key (for encrypting output). Use `jq` so the armored key's line breaks are escaped correctly:

```bash
jq -n --arg pub "$(cat partner-public.asc)" \
  '{encryptionProtocol: "PGP", pgpKey: {publicKey: $pub}}' |
curl -X POST "$MANAGEMENT_URL/v1/accounts/$SKYFLOW_ACCOUNT_ID/pipelines/encryptionKeys" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d @-
```

To upload your own private key instead (for decrypting files your partner encrypted to your key), read both secrets from files or the environment so neither appears in shell history or scripts:

```bash
jq -n --rawfile key my-private.asc --arg pass "$PGP_PASSPHRASE" \
  '{encryptionProtocol: "PGP", pgpKey: {privateKey: $key, passphrase: $pass}}' |
curl -X POST "$MANAGEMENT_URL/v1/accounts/$SKYFLOW_ACCOUNT_ID/pipelines/encryptionKeys" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d @-
```

**Response**:

```json
{
  "ID": "a1b2c3d4e5f60718293a4b5c6d7e8f90",
  "publicKey": "-----BEGIN PGP PUBLIC KEY BLOCK-----\n\nxsFNBGQ5lm4BEADB21T0EH+H8AoTFe803oRS5THKexample\n-----END PGP PUBLIC KEY BLOCK-----",
  "encryptionProtocol": "PGP",
  "validAfterTime": "2026-12-14T18:07:42Z",
  "validBeforeTime": "2027-12-14T18:07:42Z"
}
```

**Path Parameters**:

- `accountID`*: Your Skyflow account ID

**Request Body**:

- `encryptionProtocol`*: `PGP`
- `pgpKey`: Omit to generate a pair. Otherwise set at least one of:
  - `privateKey`: ASCII-armored private key. It must be passphrase-protected
  - `passphrase`: Required with `privateKey`
  - `publicKey`: ASCII-armored public key (not a private key)

Note the returned `ID`; it's the `encryptionKeyID` you put on a datastore. Keys expire at `validBeforeTime`; rotate before then.

---

## LIST PIPELINE ENCRYPTION KEYS - List the account's keys

**Endpoint**: `GET /v1/accounts/{accountID}/pipelines/encryptionKeys`
**Operation**: `AccountService_ListPipelineEncryptionKeys`

Lists all pipeline keys in the account.

```bash
curl -X GET "$MANAGEMENT_URL/v1/accounts/$SKYFLOW_ACCOUNT_ID/pipelines/encryptionKeys" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

**Response**:

```json
{
  "encryptionKeys": [
    {
      "ID": "a1b2c3d4e5f60718293a4b5c6d7e8f90",
      "encryptionProtocol": "PGP",
      "publicKey": "-----BEGIN PGP PUBLIC KEY BLOCK-----\n\nxsFNBGQ5lm4BEADB21T0EH+H8AoTFe803oRS5THKexample\n-----END PGP PUBLIC KEY BLOCK-----",
      "validAfterTime": "2027-12-14T18:07:42Z",
      "validBeforeTime": "2026-12-14T18:07:42Z",
      "hasPrivateKey": true
    }
  ]
}
```

`hasPrivateKey: true` means the key can decrypt (usable on a `source`). In list responses `validAfterTime` and `validBeforeTime` currently come back swapped; read expiry with GET instead.

**Path Parameters**:

- `accountID`*: Your Skyflow account ID

---

## GET PIPELINE ENCRYPTION KEY - Get one key

**Endpoint**: `GET /v1/accounts/{accountID}/pipelines/encryptionKeys/{ID}`
**Operation**: `AccountService_GetPipelineEncryptionKey`

Returns a key's public half, validity window, and whether a private key exists. The private key is never returned.

```bash
curl -X GET "$MANAGEMENT_URL/v1/accounts/$SKYFLOW_ACCOUNT_ID/pipelines/encryptionKeys/$KEY_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

**Response**:

```json
{
  "publicKey": "-----BEGIN PGP PUBLIC KEY BLOCK-----\n\nxsFNBGQ5lm4BEADB21T0EH+H8AoTFe803oRS5THKexample\n-----END PGP PUBLIC KEY BLOCK-----",
  "encryptionProtocol": "PGP",
  "validAfterTime": "2026-12-14T18:07:42Z",
  "validBeforeTime": "2027-12-14T18:07:42Z",
  "hasPrivateKey": true
}
```

**Path Parameters**:

- `accountID`*: Your Skyflow account ID
- `ID`*: Key ID

---

## ROTATE PIPELINE ENCRYPTION KEY - Replace a key's material

**Endpoint**: `PUT /v1/accounts/{accountID}/pipelines/encryptionKeys/{ID}/rotate`
**Operation**: `AccountService_RotatePipelineEncryptionKey`

Replaces the key material behind an existing key ID. Pipelines that reference the ID pick up the new material on their next run. The protocol must match the existing key.

```bash
curl -X PUT "$MANAGEMENT_URL/v1/accounts/$SKYFLOW_ACCOUNT_ID/pipelines/encryptionKeys/$KEY_ID/rotate" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "encryptionProtocol": "PGP"
  }'
```

**Response**:

```json
{
  "publicKey": "-----BEGIN PGP PUBLIC KEY BLOCK-----\n\nxsFNBGWnew0BEADrotatedkeyexample\n-----END PGP PUBLIC KEY BLOCK-----",
  "encryptionProtocol": "PGP",
  "validAfterTime": "2027-11-30T09:00:00Z",
  "validBeforeTime": "2028-11-30T09:00:00Z"
}
```

**Path Parameters**:

- `accountID`*: Your Skyflow account ID
- `ID`*: Key ID to rotate

**Request Body**: same shape as create. Without `pgpKey`, Skyflow generates a new pair: send the new `publicKey` to everyone who encrypts files for you **before** the next run, or their files won't decrypt. With `pgpKey`, the uploaded material replaces the old.

---

## DELETE PIPELINE ENCRYPTION KEY - Delete a key

**Endpoint**: `DELETE /v1/accounts/{accountID}/pipelines/encryptionKeys/{ID}`
**Operation**: `AccountService_DeletePipelineEncryptionKey`

Deletes a key. Pipelines that still reference it fail on their next run, so update or delete them first.

```bash
curl -X DELETE "$MANAGEMENT_URL/v1/accounts/$SKYFLOW_ACCOUNT_ID/pipelines/encryptionKeys/$KEY_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

**Response**:

```json
{
  "accountID": "8cde2316d8134446b91ccbd60ada440a"
}
```

**Path Parameters**:

- `accountID`*: Your Skyflow account ID
- `ID`*: Key ID

---

## Webhook events

Instead of polling, subscribe a webhook (beta) to pipeline events with the Management API `create-webhook` operation (`POST /v1/webhooks`, role Webhook Admin or Account Admin):

```bash
curl -X POST "$MANAGEMENT_URL/v1/webhooks" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "pipeline_run_events",
    "description": "Notify the data team when pipeline runs start and finish",
    "URL": "https://hooks.example.com/skyflow/pipelines",
    "eventTypes": ["pipelineRun.started", "pipelineRun.completed"]
  }'
```

| Event | When | Opt-in |
|---|---|---|
| `pipelineRun.started` | A run starts | Always emitted |
| `pipelineRun.completed` | A run reaches a terminal state | Always emitted |
| `pipelineRun.fileCompleted` | One file in a run finishes | Add `pipelineRun.fileCompleted` to the pipeline's `reportOptions.eventTypesToEmit` **and** to the webhook's `eventTypes` |

`pipelineRun.*` subscribes to all three. Skyflow POSTs this payload to your URL; return a `2xx`:

```json
{
  "eventID": "da2d7f9c-61f1-45a4-b980-632e6f840ea3",
  "eventType": "pipelineRun.completed",
  "timestamp": "2026-12-14T10:00:00Z",
  "data": {
    "pipelineID": "c0096cc35a9d406a8d6cd1358995f01c",
    "runID": "bb0627f3a342448d91d3b35ed0e08e42"
  }
}
```

`data.filePath` is added on `pipelineRun.fileCompleted`. The payload has no run state or report URLs: on `pipelineRun.completed`, call [GET PIPELINE RUN](#get-pipeline-run---get-a-runs-state-and-reports).

---

## Detect pipelines (`DEIDENTIFY`)

Bulk de-identification of documents, audio, and images with Detect. Detect pipelines are in **beta** (Pipelines itself isn't). **Skyflow configures these pipelines for you**; the create request needs settings that aren't part of the public API. Your part:

1. Create a Detect v2 configuration in the same vault (`POST /v2/detect/configurations`, operation `create-detect-config-v2`) with at least one entity and **no `fileMapping`**. See [detect-configurations.md](detect-configurations.md).
2. Give Skyflow access to your source and destination (S3 role; see [datastore-setup.md](../run-pipelines/datastore-setup.md)).
3. Send Skyflow the configuration ID, vault ID, bucket names, regions, prefixes, and role ARN. Skyflow creates the pipeline and gives you its ID.
4. Run, monitor, stop, and list runs with the operations above.

Output, written under the destination directory with each file's source path preserved:

| File | Content |
|---|---|
| `<name>_redacted.<ext>` | Redacted copy of the file, same format |
| `<name>.<ext>_entities.json` | Detected entities (values included only if the configuration's `returnEntities` allows it) |
| `<name>.<ext>_object_entities.json` | Detected faces, logos, signatures, or license plates, when configured |
| `<name>.<ext>_redacted_transcribed.txt` | Redacted transcript, for audio with a transcript configured |

`deidentifyReportFileURL` is an RFC 4180 CSV with one row per input file. Columns: `file_path`, `files_successfully_exported`, `files_failed_to_export`, `duration`, `size`, `word_count`, `char_count`, `errors`. List columns look like `[redacted;entity]`. Parse it with a CSV parser.

---

## Errors

Errors use the standard Management API body:

```json
{
  "error": {
    "grpc_code": 3,
    "http_code": 400,
    "http_status": "Bad Request",
    "message": "Pipeline creation failed. Source and destination data formats must match.",
    "details": []
  }
}
```

| Symptom | Cause and fix |
|---|---|
| Create fails, message mentions data format | `source.dataFormat` ≠ `destination.dataFormat`, or the format isn't supported for the action (UPDATE is CSV only) |
| Create fails for `DETOKENIZE` mappings | Remove `tableName`, `primaryKey`, and `fieldMapping[].columnName`; list only `sourceField` |
| Create fails: "more than one" destination regex | `destination.fileNameRegexes` must have exactly one entry, the output directory |
| Create fails: SFTP file name regex | SFTP patterns must start with `/` |
| Create fails: action not supported | `DEIDENTIFY` or `EXPORT` isn't enabled for the account; contact Skyflow |
| Create fails: primary key not unique | Mark the column unique in the vault schema, or drop `primaryKey` |
| Create succeeds but a field is missing on GET | Misspelled or unsupported field, silently ignored. Fix the name and recreate |
| List pipelines returns a vault error | Add `vaultID` to the query string |
| Run request fails: maximum runs queued or running | Wait for active runs to finish, then retry |
| Run `FAILED` early with a datastore error | S3 role, trust policy, or bucket policy wrong (check both bucket and `bucket/*` resources); SFTP host, port, path, or credentials wrong |
| Run finished but rows are missing | Download `parserErrorFileURL` and `vaultErrorFileURL`; fix the rows and re-run (`IMPORT` with `primaryKey` upserts) |

---

## Related documentation

- [run-pipelines skill](../run-pipelines/SKILL.md): workflow and recipes
- [Datastore setup](../run-pipelines/datastore-setup.md): S3 roles, SFTP, PGP
- [Actions and formats](../run-pipelines/actions-and-formats.md): per-action rules and complete create bodies
- [Pipelines overview](https://docs.skyflow.com/docs/workflows/pipelines)
- [Create a pipeline](https://docs.skyflow.com/docs/workflows/pipelines/create) (sign-in required)
- [Use S3 as a source or destination](https://docs.skyflow.com/docs/workflows/pipelines/s3) (sign-in required)
- [Webhooks](https://docs.skyflow.com/docs/workflows/webhooks)
- [Management API reference](https://docs.skyflow.com/api/management/pipelines/create-pipeline)
