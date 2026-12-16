# Pipeline Actions and Formats

Detailed rules for each pipeline action and data format, followed by complete, validated create-pipeline requests. Endpoint reference: [pipelines-api.md](../call-rest-apis/pipelines-api.md).

## Action matrix

| Action | What happens | `source` | `destination` | Source formats | `dataMappings` | Outputs and reports |
|---|---|---|---|---|---|---|
| `IMPORT` | Parses each row and inserts it into the vault. With `primaryKey`, existing rows update (upsert) | Required | **Not allowed** | CSV, TSV, PSV, JSON, ACH, FIXED_WIDTH | Required: `tableName`, `fieldMapping[].sourceField` + `columnName`, optional `primaryKey` | Token report, parser errors, vault errors |
| `UPDATE` | Updates existing records, identified by `skyflow_id` | Required | **Not allowed** | CSV | Required: `tableName`, `sourceField` + `columnName`. No `primaryKey`, no `tokenColumnName` | Token report, parser errors, vault errors |
| `TOKENIZE` | Inserts like `IMPORT`, then writes each file to the destination with mapped values replaced by tokens | Required | Required | CSV, TSV, PSV, JSON, PARQUET, ACH, FIXED_WIDTH | Same as `IMPORT` | Tokenized files, token report, parser errors, vault errors |
| `DETOKENIZE` | Looks up each token in mapped fields and writes each file with plaintext values | Required | Required | CSV, TSV, PSV, JSON, PARQUET, METRO2, ACH, FIXED_WIDTH | Required: `fieldMapping[].sourceField` **only**. No `tableName`, `primaryKey`, `columnName`, `tokenColumnName` | Detokenized files, parser errors, vault errors |
| `DEIDENTIFY` | Sends each whole file to Detect with a stored configuration; writes redacted files and entity files. **Beta.** **Skyflow creates these pipelines**; enabled per account | Required | Required | Set by Skyflow | **Not allowed** | Redacted files, entity JSON, transcripts, de-identify report |
| `TRANSFER` | Copies files unchanged (optionally decrypting or encrypting with PGP) | Required | Required | Any; same `dataFormat` on both sides (`ANY` for mixed files) | **Not allowed** | Copied files, parser errors |
| `EXPORT` | Exports vault table columns to CSV. Enabled per account by Skyflow | **Not allowed** | Required, with PGP `encryptionProtocol` + `encryptionKeyID` | Destination `CSV` | Required: `tableName` + `fieldMapping[].columnName` (vault columns, no `sourceField`). `reportOptions.recordsPerFile` ≥ 25 | Encrypted CSV files (`.pgp`), vault errors |

Rules that apply to every action:

- `source.dataFormat` must equal `destination.dataFormat`. There's no format conversion.
- `runTriggers: ["ON_DEMAND"]` is required.
- One `dataMappings` entry per vault table; a vault column may appear only once in a mapping.
- Mapped tables and columns must exist in the vault.
- `conditions` on mappings: don't send them. The published schema can't yet name the column a condition tests, and the API rejects conditions without it. Pre-filter source files instead.
- Encryption isn't allowed on `DEIDENTIFY` pipelines.

## Source-field locators by format

Each `fieldMapping[].sourceField` takes exactly one locator, and it must match the source format. Using the wrong one (for example `columnName` for JSON) fails at create.

| `dataFormat` | Locator | Example |
|---|---|---|
| `CSV`, `TSV`, `PSV` | `columnName`: header name in the first line | `{"columnName": "card_number"}` |
| `PARQUET` | `columnName`: Parquet column name | `{"columnName": "card_number"}` |
| `JSON` | `jsonFieldName`: path through a top-level array | `{"jsonFieldName": "customers[].cards[].number"}` |
| `ACH` | `fieldName`: ACH field name (list below) | `{"fieldName": "DFIAccountNumber"}` |
| `METRO2` | `fieldName`: `<segment>.<field>` with segment `base`, `j1`, or `j2` | `{"fieldName": "base.<field>"}` |
| `FIXED_WIDTH` | `fixedWidthField`: character positions | See [Fixed-width](#fixed-width) |

### CSV, TSV, PSV

- The first line is the header; `columnName` refers to it. Delimiters are comma, tab, and pipe.
- BYOT: add `tokenColumnName` naming the column with the existing token, `IMPORT`/`TOKENIZE` on **CSV** only. In a BYOT pipeline every mapping to a tokenized vault column needs a `tokenColumnName`. To keep tokens for some columns and generate them for others, use two pipelines.

```json
{
  "tableName": "customers",
  "primaryKey": "customer_id",
  "fieldMapping": [
    { "sourceField": { "columnName": "customer_id" }, "columnName": "customer_id" },
    { "sourceField": { "columnName": "ssn", "tokenColumnName": "ssn_token" }, "columnName": "ssn" }
  ]
}
```

- `UPDATE` files must have a `skyflow_id` column (the record to update) and a `table_name` column (its table), plus the columns you map.

### JSON

- Every `jsonFieldName` goes through a top-level array: `customers[].id` or, one level deeper, `customers[].cards[].id`. Plain top-level fields (`id`) and two nested arrays (`customers[].cards[].transactions[].id`) are rejected.
- All mappings in a pipeline must come from the same top-level array, and use at most one nested array.
- `reportOptions.recordIdentifiers` use the same path syntax.

```json
{
  "tableName": "cards",
  "fieldMapping": [
    { "sourceField": { "jsonFieldName": "customers[].cards[].id" }, "columnName": "card_id" },
    { "sourceField": { "jsonFieldName": "customers[].cards[].number" }, "columnName": "card_number" }
  ]
}
```

### ACH

`fieldName` must be one of: `transactionCode`, `RDFIIdentification`, `DFIAccountNumber`, `amount`, `individualName`, `discretionaryData`, `addendaRecordIndicator` (entry detail), or `serviceClassCode`, `companyName`, `companyDiscretionaryData`, `companyIdentification`, `standardEntryClassCode`, `companyEntryDescription`, `companyDescriptiveDate`, `effectiveEntryDate`, `settlementDate`, `originatorStatusCode`, `ODFIIdentification`, `batchNumber` (batch header).

```json
{
  "tableName": "ach_entries",
  "fieldMapping": [
    { "sourceField": { "fieldName": "DFIAccountNumber" }, "columnName": "account_number" },
    { "sourceField": { "fieldName": "individualName" }, "columnName": "account_holder" }
  ]
}
```

### Metro 2

Metro 2 credit-reporting files are supported for `DETOKENIZE`. `fieldName` is `<segment>.<field>`, where the segment is `base` (base segment), `j1`, or `j2`. Ask Skyflow for the field names to use for your file layout.

### Fixed-width

- Single-line records: `"dataFormat": "FIXED_WIDTH"` on source and destination.
- Records spanning several lines: replace `dataFormat` with `"fixedWidthFormat": {"linesPerRecord": 3}` on the datastore. Never send both.
- `value.positionFirst` and `value.positionLast` are 1-based and inclusive (positions 19 to 34 hold 16 characters). `trimWhitespace: true` strips padding.
- `matchLines` (optional) picks which lines hold the value: `regex` (required when `matchLines` is present) is tested against the characters at `positionFirst`..`positionLast` of each line.
- For `TOKENIZE`, a token can't be longer than the field it replaces. Use format-preserving tokens on those vault columns.

```json
{
  "tableName": "statements",
  "fieldMapping": [
    {
      "sourceField": {
        "fixedWidthField": {
          "value": { "positionFirst": 19, "positionLast": 34 },
          "matchLines": { "positionFirst": 19, "positionLast": 34, "regex": "^4[0-9]{15}" }
        }
      },
      "columnName": "card_number"
    },
    {
      "sourceField": {
        "fixedWidthField": {
          "value": { "positionFirst": 62, "positionLast": 86, "trimWhitespace": true },
          "matchLines": { "positionFirst": 19, "positionLast": 24, "regex": "CA ID:" }
        }
      },
      "columnName": "name"
    }
  ]
}
```

### Parquet

`TOKENIZE` and `DETOKENIZE` accept Parquet with `columnName` locators. Output stays Parquet.

## Outputs and file names

| Output | Where | Name |
|---|---|---|
| Tokenized, detokenized, or transferred files | Destination directory | Source file's base name. With `reportOptions.exportDirectoryTrim`, part of the source path is kept |
| PGP-encrypted output (`destination.encryptionProtocol: "PGP"`) | Destination directory | Base name plus `.pgp` |
| Detect pipeline output | Destination directory, full source path kept | `<name>_redacted.<ext>`, `<name>.<ext>_entities.json`, `<name>.<ext>_object_entities.json`, `<name>.<ext>_redacted_transcribed.txt` |
| Reports | URLs on the run object | Presigned, expire 7 days after the run |

---

## Complete create-pipeline examples

Each example is a complete `create-pipeline` request validated against the published spec. Replace bucket names, role ARNs, hosts, and table names with yours; `$VAULT_ID`, `$SFTP_PASSWORD`, and `$PARTNER_KEY_ID` come from environment variables. After each create, GET the pipeline to confirm every field was kept.

### Example 1: IMPORT CSV files from S3

Loads every `inbound/cards/*.csv` file into two tables. `card_id` must be unique in both tables so re-runs upsert.

```bash
curl -X POST "$MANAGEMENT_URL/v1/pipelines" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "import_card_files",
    "description": "Import card files from the inbound S3 prefix",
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
        "tableName": "persons",
        "primaryKey": "card_id",
        "fieldMapping": [
          { "sourceField": { "columnName": "card_id" }, "columnName": "card_id" },
          { "sourceField": { "columnName": "cardholder_name" }, "columnName": "cardholder_name" }
        ]
      },
      {
        "tableName": "card_details",
        "primaryKey": "card_id",
        "fieldMapping": [
          { "sourceField": { "columnName": "card_id" }, "columnName": "card_id" },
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

Sample source file `inbound/cards/cards_2026-12-14.csv`:

```csv
cardholder_name,card_id,card_number,expiry_month,expiry_year
Laura Lee,830864520,4111111111111111,2,2029
Victor Clark,292525411,5555555555554444,10,2028
```

### Example 2: TOKENIZE from SFTP to S3

Reads customer files from a partner's SFTP server, stores the values in the vault, and writes tokenized copies to S3. Emits a webhook event per file.

```bash
curl -X POST "$MANAGEMENT_URL/v1/pipelines" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "tokenize_partner_customers",
    "description": "Tokenize partner customer files into S3",
    "vaultID": "'"$VAULT_ID"'",
    "action": "TOKENIZE",
    "runTriggers": ["ON_DEMAND"],
    "source": {
      "dataFormat": "CSV",
      "fileNameRegexes": ["/home/skyflow/outbound/customers_.*\\.csv$"],
      "ftpServer": {
        "transferProtocol": "SFTP",
        "plainText": {
          "hostname": "sftp.acme-partner.example",
          "port": "22",
          "username": "skyflow",
          "password": "'"$SFTP_PASSWORD"'"
        }
      }
    },
    "destination": {
      "dataFormat": "CSV",
      "fileNameRegexes": ["tokenized/customers/"],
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
          { "sourceField": { "columnName": "full_name" }, "columnName": "name" },
          { "sourceField": { "columnName": "email" }, "columnName": "email" },
          { "sourceField": { "columnName": "ssn" }, "columnName": "ssn" }
        ]
      }
    ],
    "reportOptions": {
      "recordIdentifiers": ["customer_id"],
      "eventTypesToEmit": ["pipelineRun.fileCompleted"]
    }
  }'
```

### Example 3: DETOKENIZE to a PGP-encrypted destination

Reads tokenized settlement files from S3, replaces tokens in three columns with plaintext, and delivers PGP-encrypted files to a processor's SFTP server. `$PARTNER_KEY_ID` is a key created from the processor's public key ([datastore-setup.md](datastore-setup.md#pgp-keys)).

```bash
curl -X POST "$MANAGEMENT_URL/v1/pipelines" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "detokenize_settlement_for_processor",
    "description": "Detokenize settlement files and deliver them PGP-encrypted",
    "vaultID": "'"$VAULT_ID"'",
    "action": "DETOKENIZE",
    "runTriggers": ["ON_DEMAND"],
    "source": {
      "dataFormat": "CSV",
      "fileNameRegexes": ["settlement/outgoing/.*\\.csv$"],
      "s3Bucket": {
        "name": "acme-tokenized-data",
        "region": "us-east-1",
        "assumedRoleARN": "arn:aws:iam::123456789012:role/skyflow-pipelines-access"
      }
    },
    "destination": {
      "dataFormat": "CSV",
      "fileNameRegexes": ["/inbound/acme"],
      "encryptionProtocol": "PGP",
      "encryptionKeyID": "'"$PARTNER_KEY_ID"'",
      "ftpServer": {
        "transferProtocol": "SFTP",
        "plainText": {
          "hostname": "sftp.processor.example",
          "port": "22",
          "username": "acme",
          "password": "'"$SFTP_PASSWORD"'"
        }
      }
    },
    "dataMappings": [
      {
        "fieldMapping": [
          { "sourceField": { "columnName": "card_number" } },
          { "sourceField": { "columnName": "cardholder_name" } },
          { "sourceField": { "columnName": "account_number" } }
        ]
      }
    ]
  }'
```

The published schema marks `tableName` and `columnName` as required, but `DETOKENIZE` rejects both. Send mappings exactly as shown.

### More shapes

`UPDATE` from S3 (the CSV must contain `skyflow_id` and `table_name` columns):

```bash
curl -X POST "$MANAGEMENT_URL/v1/pipelines" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "update_customer_emails",
    "vaultID": "'"$VAULT_ID"'",
    "action": "UPDATE",
    "runTriggers": ["ON_DEMAND"],
    "source": {
      "dataFormat": "CSV",
      "fileNameRegexes": ["updates/emails_.*\\.csv$"],
      "s3Bucket": {
        "name": "acme-skyflow-inbound",
        "region": "us-west-2",
        "assumedRoleARN": "arn:aws:iam::123456789012:role/skyflow-pipelines-access"
      }
    },
    "dataMappings": [
      {
        "tableName": "customers",
        "fieldMapping": [
          { "sourceField": { "columnName": "email" }, "columnName": "email" }
        ]
      }
    ]
  }'
```

`TRANSFER` between S3 and SFTP (no mappings; `ANY` copies every matching file whatever its type):

```bash
curl -X POST "$MANAGEMENT_URL/v1/pipelines" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "transfer_reports_to_partner",
    "vaultID": "'"$VAULT_ID"'",
    "action": "TRANSFER",
    "runTriggers": ["ON_DEMAND"],
    "source": {
      "dataFormat": "ANY",
      "fileNameRegexes": ["reports/daily/"],
      "s3Bucket": {
        "name": "acme-tokenized-data",
        "region": "us-east-1",
        "assumedRoleARN": "arn:aws:iam::123456789012:role/skyflow-pipelines-access"
      }
    },
    "destination": {
      "dataFormat": "ANY",
      "fileNameRegexes": ["/inbound/acme/reports"],
      "ftpServer": {
        "transferProtocol": "SFTP",
        "plainText": {
          "hostname": "sftp.processor.example",
          "port": "22",
          "username": "acme",
          "password": "'"$SFTP_PASSWORD"'"
        }
      }
    }
  }'
```

## Related documentation

- [run-pipelines skill](SKILL.md)
- [Datastore setup](datastore-setup.md)
- [Pipelines API reference](../call-rest-apis/pipelines-api.md)
- [Create a pipeline](https://docs.skyflow.com/docs/workflows/pipelines/create) (sign-in required)
