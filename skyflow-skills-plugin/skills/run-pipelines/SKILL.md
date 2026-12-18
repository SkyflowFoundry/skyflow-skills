---
name: run-pipelines
description: Move large volumes of data into, out of, or through Skyflow with Pipelines - asynchronous, file-based batch jobs on S3 buckets or SFTP servers. Use when bulk importing, loading, or migrating records into a vault, batch tokenizing or detokenizing files (CSV, TSV, PSV, JSON, Parquet, ACH, Metro 2, fixed-width), exchanging PGP-encrypted files with partners, transferring files between S3 and SFTP, bulk de-identifying buckets of documents, audio, or images with Detect, or monitoring pipeline runs, reports, and error files. Also helps choose between the Data API, Pipelines, the Detect API, and Triggers for a data-movement job.
---

# Run Skyflow Pipelines

Pipelines are Skyflow's batch service for files. A pipeline is bound to one vault, reads files from a source (S3 bucket or SFTP server), applies an action (import, update, tokenize, detokenize, de-identify, transfer, export), and writes results and reports. You create a pipeline once and run it on demand.

This skill walks through choosing the right tool, setting up datastore access, creating and verifying a pipeline, running and monitoring it, and handling its reports. The endpoint reference is [call-rest-apis/pipelines-api.md](../call-rest-apis/pipelines-api.md).

## Prerequisites

- A Skyflow vault with tables and columns for the data (for `IMPORT`, `TOKENIZE`, `UPDATE`); columns used as `primaryKey` must be marked unique.
- A service account with **Pipeline Manager** (to create pipelines) or **Pipeline Invoker** (to run them), and a bearer token. The docs also list **Vault Owner** for creating pipelines; because Vault Owner can read everything in plain text, use a dedicated service account for pipeline administration and keep it out of application code. See the [get-started](../get-started/SKILL.md) skill for authentication.
- Access to the S3 bucket or SFTP server holding the files.
- Environment variables (never paste tokens into chat):

```bash
export MANAGEMENT_URL="https://manage.skyflowapis.com"   # sandbox: https://manage.skyflowapis-preview.com
export SKYFLOW_ACCOUNT_ID="<account ID from Studio>"
export VAULT_ID="<vault ID from Studio>"
# SKYFLOW_BEARER_TOKEN comes from your secret store or the host's secret settings; don't type it into shell history or chat
```

## Step 1: Pick the right tool

| Situation | Use | Why |
|---|---|---|
| An application inserting records as they arrive, or a small backfill | Data API batch insert (`POST /v1/vaults/{vaultID}/{table}`, up to 25 records per request, subject to your account's rate limits) | Synchronous, immediate tokens. See [data-api.md](../call-rest-apis/data-api.md) |
| Files, or more records than you want to loop through the Data API (bulk migration, nightly partner files, ACH/Metro 2/fixed-width) | **Pipelines** | No compute to run, handles millions of records, reports every row |
| A handful of documents, audio files, or images within Detect's per-file size limits | Detect API `POST /v2/detect/deidentify/file` and poll the run | Immediate, per-file control. See [deidentify-sensitive-data](../deidentify-sensitive-data/SKILL.md) |
| Files uploaded to a vault file column must be redacted automatically | **Triggers** (beta): `vaultColumn.updated` → `deidentifyFile.invoke` with a Detect configuration that has a `fileMapping` | Event-driven, no polling. See [Triggers](https://docs.skyflow.com/docs/workflows/triggers) |
| A bucket of documents, or files larger than Detect's per-file limits | **Detect pipeline** (`DEIDENTIFY`, beta), set up by Skyflow | Bulk, retries, a per-file report. See [Recipe D](#recipe-d-bulk-de-identify-a-bucket-of-documents) |

Pipelines on Flow Vault are enabled per account by Skyflow; contact Skyflow if you need them.

## Step 2: Pick the action

| Goal | Action | Formats |
|---|---|---|
| Load records into the vault (with upsert on a unique column) | `IMPORT` | CSV, TSV, PSV, JSON, ACH, fixed-width |
| Update existing records by `skyflow_id` | `UPDATE` | CSV with `skyflow_id` and `table_name` columns |
| Load into the vault **and** write a copy of the file with tokens in place of values | `TOKENIZE` | CSV, TSV, PSV, JSON, Parquet, ACH, fixed-width |
| Swap tokens in a file for plaintext values (for a partner or processor) | `DETOKENIZE` | CSV, TSV, PSV, JSON, Parquet, Metro 2, ACH, fixed-width |
| Move files between datastores untouched | `TRANSFER` | Any |
| Redact whole files with Detect | `DEIDENTIFY` (beta; Skyflow-configured; enabled per account) | Documents, audio, images |
| Export vault columns as a PGP-encrypted CSV | `EXPORT` (enabled per account by Skyflow) | CSV |

Source and destination `dataFormat` must match; pipelines don't convert formats. Per-action rules, mapping syntax for every format, outputs, and three complete request bodies: [actions-and-formats.md](actions-and-formats.md).

## Step 3: Set up datastore access

Do this before creating the pipeline. Details and policies: [datastore-setup.md](datastore-setup.md).

- **S3**: create an IAM role in your AWS account with an S3 policy on **both** `arn:aws:s3:::<bucket>` and `arn:aws:s3:::<bucket>/*`, and a trust policy for the Skyflow principal with `sts:ExternalId` set to your Skyflow account ID. Send Skyflow the role ARN and bucket region so it can enable the role. Then reference it as `s3Bucket: {name, region, assumedRoleARN}`.
- **SFTP**: hostname, port, username, and a password (or an SSH key ID from Skyflow). Paths are absolute and start with `/`. SFTP only; FTPS isn't supported.
- **PGP** (optional): create account-level keys to decrypt inbound files, encrypt outbound files, or decrypt SFTP credentials.

## Step 4: Create the pipeline, then verify it

1. Build the body from [actions-and-formats.md](actions-and-formats.md) and call `POST $MANAGEMENT_URL/v1/pipelines` ([create-pipeline](../call-rest-apis/pipelines-api.md#create-pipeline---define-a-pipeline)). Save the returned `ID` as `PIPELINE_ID`.
2. **Immediately GET it** and compare with what you sent. The API silently drops unknown or misspelled fields (for example `fileNameRegex` instead of `fileNameRegexes`), so a typo produces a pipeline that "works" but ignores your setting.

```bash
curl -X GET "$MANAGEMENT_URL/v1/pipelines/$PIPELINE_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

Checklist before the first run:

- [ ] `source.fileNameRegexes` matches your files from the start of the key or path (S3 keys have no leading `/`; SFTP paths do). Test the regex against a real key.
- [ ] `destination.fileNameRegexes` has exactly one entry: the output directory.
- [ ] Every mapped vault column exists; `primaryKey` (if set) is a unique column.
- [ ] `DETOKENIZE` mappings list only `sourceField`.
- [ ] Only update-safe settings will need changing later: action, mappings, formats, datastores, and file patterns are fixed after create.

## Step 5: Run and monitor

Start a run. Send `{}` or per-run overrides (`fileNameRegexes` for the source, `exportDirectory` for the destination):

```bash
curl -X POST "$MANAGEMENT_URL/v1/pipelines/$PIPELINE_ID/run" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{}'
```

Save `runID` as `RUN_ID`. Then either poll or use webhooks:

- **Poll** [get-pipeline-run](../call-rest-apis/pipelines-api.md#get-pipeline-run---get-a-runs-state-and-reports) with backoff (30 s, 60 s, 120 s, capped at 5 minutes) until `state` is `SUCCEEDED`, `PARTIALLY_SUCCEEDED`, `FAILED`, or `STOPPED`. `INITIALIZING`, `QUEUED`, `RUNNING`, and `SUSPENDED` mean keep waiting.

```bash
while :; do
  STATE=$(curl -s "$MANAGEMENT_URL/v1/pipelines/$PIPELINE_ID/runs/$RUN_ID" \
    -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
    -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" | jq -r '.pipelineRun.state')
  echo "$(date -u +%H:%M:%S) $STATE"
  case "$STATE" in SUCCEEDED|PARTIALLY_SUCCEEDED|FAILED|STOPPED) break ;; esac
  sleep "${DELAY:=30}"; DELAY=$(( DELAY * 2 > 300 ? 300 : DELAY * 2 ))
done
```

- **Webhooks** (beta): subscribe to `pipelineRun.completed` (and optionally `pipelineRun.started`, `pipelineRun.fileCompleted`). The payload carries `pipelineID` and `runID` only; fetch the run for state and reports. See [Webhook events](../call-rest-apis/pipelines-api.md#webhook-events).

By default one run per account is active at a time; others wait in `QUEUED`. To cancel, call [stop-pipeline-run](../call-rest-apis/pipelines-api.md#stop-pipeline-run---stop-a-queued-or-running-run); work already written isn't rolled back.

## Step 6: Handle reports and error files

The run object carries presigned report URLs that **expire 7 days after the run**. Download them promptly and store them in your own systems.

| Report | Check it when |
|---|---|
| `parserErrorFileURL` | Always. Rows the pipeline couldn't parse (bad quoting, missing columns, wrong types) never reached the vault |
| `vaultErrorFileURL` | Always, **even on `SUCCEEDED`**. Rows the vault rejected (validation rules, invalid tokens) |
| `tokenFileURL` | `IMPORT`, `TOKENIZE`, `UPDATE`: maps your record identifiers to `skyflow_id` (and tokens). Split into several files above 100,000 records |
| `deidentifyReportFileURL` | `DEIDENTIFY`: one row per file with what was exported and any errors |

```bash
curl -s "$MANAGEMENT_URL/v1/pipelines/$PIPELINE_ID/runs/$RUN_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" > run.json
for f in tokenFileURL parserErrorFileURL vaultErrorFileURL deidentifyReportFileURL; do
  url=$(jq -r ".pipelineRun.$f // empty" run.json)
  case "$url" in https://*) curl -s -o "$RUN_ID-$f.csv" "$url" ;; ?*) echo "$f: $url" ;; esac
done
```

To recover failed rows: fix them, put only those rows in a new file, and run again with `fileNameRegexes` pointing at it. With `IMPORT` or `TOKENIZE` and a `primaryKey`, re-running a whole file is also safe because rows upsert instead of duplicating. Without a `primaryKey`, re-running inserts duplicates.

## Recipes

### Recipe A: Bulk-load a CSV into a vault

1. Make sure the vault table has every column in the file you want to keep, and one column marked unique (for example `card_id`).
2. Set up S3 access ([datastore-setup.md](datastore-setup.md#amazon-s3)) and upload the files under a prefix such as `inbound/cards/`.
3. Create an `IMPORT` pipeline with `primaryKey` set and `recordIdentifiers` naming a non-sensitive ID column. Complete body: [Example 1](actions-and-formats.md#example-1-import-csv-files-from-s3).
4. GET the pipeline to verify, run it, poll to a terminal state.
5. Download the token report to map your IDs to `skyflow_id`; review both error files; re-run fixed rows.

### Recipe B: Tokenize a file into a tokenized copy

Use `TOKENIZE` when downstream systems should receive the same file with tokens in place of sensitive values (the values are also stored in the vault).

1. Source and destination use the same `dataFormat`. The destination is one output directory; output files keep their source names.
2. Values mapped to token-enabled vault columns are replaced by tokens in the output file; unmapped columns pass through unchanged. Every mapped value is also stored in the vault.
3. Migrating from another tokenization provider and keeping its tokens? Add `tokenColumnName` to each mapping (CSV only). Every mapping to a tokenized column then needs one; split BYOT and generated-token columns into two pipelines.
4. Complete SFTP → S3 body: [Example 2](actions-and-formats.md#example-2-tokenize-from-sftp-to-s3).

### Recipe C: Detokenize a file for a downstream partner

1. Ask the partner for their PGP public key and upload it: `POST /v1/accounts/{accountID}/pipelines/encryptionKeys` with `pgpKey.publicKey` ([datastore-setup.md](datastore-setup.md#pgp-keys)).
2. Create a `DETOKENIZE` pipeline. Mappings list **only** `sourceField` for each column that holds tokens (no `tableName`, `columnName`, or `primaryKey`). Set `destination.encryptionProtocol: "PGP"` and `destination.encryptionKeyID` to the partner key. Complete body: [Example 3](actions-and-formats.md#example-3-detokenize-to-a-pgp-encrypted-destination).
3. Run it. Output files land in the destination directory with a `.pgp` suffix, readable only by the partner.
4. Check `vaultErrorFileURL`: invalid or empty tokens are skipped and reported there.

### Recipe D: Bulk de-identify a bucket of documents

Detect pipelines (beta) run every file in a bucket (PDFs, Office files, images, audio, text) through Detect v2 using a stored configuration. Skyflow creates the pipeline; you own the configuration, the bucket access, and the runs.

1. **Create a Detect v2 configuration** in the same vault, with at least one entity and **no `fileMapping`**. See [deidentify-sensitive-data](../deidentify-sensitive-data/SKILL.md) for choosing entities and [detect-configurations.md](../call-rest-apis/detect-configurations.md) for every field. Minimal example (role Detect Manager):

```bash
curl -X POST "$MANAGEMENT_URL/v2/detect/configurations" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "bulk-document-redaction",
    "description": "Redact PII from archived support documents",
    "vaultId": "'"$VAULT_ID"'",
    "detect": {
      "entities": [
        { "entityType": "NAME", "deidentificationType": "ENTITY_UNIQUE_COUNTER" },
        { "entityType": "EMAIL_ADDRESS", "deidentificationType": "ENTITY_UNIQUE_COUNTER" },
        { "entityType": "PHONE_NUMBER", "deidentificationType": "ENTITY_UNIQUE_COUNTER" },
        { "entityType": "SSN", "deidentificationType": "MASK" }
      ]
    }
  }'
```

   Save the returned `configurationId`.
2. **Set up S3 access** for the source and destination buckets ([datastore-setup.md](datastore-setup.md#amazon-s3)).
3. **Send Skyflow** the configuration ID, vault ID, source bucket and prefix, destination bucket and prefix, region, and role ARN. Skyflow configures the `DEIDENTIFY` pipeline and returns its ID.
4. **Run and monitor** it yourself with run-pipeline and get-pipeline-run (Step 5). To process a subset, pass `fileNameRegexes` on the run.
5. **Read the outputs** under the destination directory (source paths are preserved): `<name>_redacted.<ext>`, `<name>.<ext>_entities.json`, `<name>.<ext>_object_entities.json` (faces, logos, signatures, license plates, when configured), and `<name>.<ext>_redacted_transcribed.txt` for audio. Then download `deidentifyReportFileURL` (CSV: `file_path`, `files_successfully_exported`, `files_failed_to_export`, `duration`, `size`, `word_count`, `char_count`, `errors`) and re-run any failed files.

To change what gets redacted later, update the Detect configuration; the pipeline uses it on the next run.

## Troubleshooting

| Problem | Fix |
|---|---|
| A field you sent is missing on GET | It was misspelled or isn't supported and was silently dropped. Fix it and recreate the pipeline |
| Create fails on data format | Source and destination `dataFormat` differ, or the action doesn't support the format (UPDATE is CSV only) |
| Create fails on `DETOKENIZE` mappings | Remove `tableName`, `primaryKey`, and `columnName`; keep only `sourceField` |
| Create fails on destination regex | `destination.fileNameRegexes` must have exactly one entry |
| Create fails: action not supported | `DEIDENTIFY` and `EXPORT` are enabled per account; contact Skyflow |
| List pipelines fails | Add `?vaultID=$VAULT_ID` |
| Run fails immediately with an access error | S3: role ARN, trust policy external ID, or policy resources (both `bucket` and `bucket/*`); has Skyflow enabled the role? SFTP: host, port, path, credentials |
| Run succeeds but processes zero files | `fileNameRegexes` didn't match: S3 keys have no leading `/`, SFTP paths must; escape dots (`\\.csv` in JSON) |
| Run stays `QUEUED` | Another run in the account is active; wait or stop it |
| Records duplicated after a re-run | No `primaryKey` was set. Use a unique column as `primaryKey` for `IMPORT`/`TOKENIZE` |
| Report URL returns 403 | Presigned URLs expire after 7 days; reports older than that are gone |
| Inbound PGP files fail to decrypt | The key on `source.encryptionKeyID` must have a private key (`hasPrivateKey: true`), and the sender must use its current public key (re-send after rotation) |

## Related documentation

- [Pipelines API reference](../call-rest-apis/pipelines-api.md)
- [Datastore setup](datastore-setup.md) and [Actions and formats](actions-and-formats.md)
- [deidentify-sensitive-data skill](../deidentify-sensitive-data/SKILL.md)
- [Pipelines overview](https://docs.skyflow.com/docs/workflows/pipelines)
- [Create a pipeline](https://docs.skyflow.com/docs/workflows/pipelines/create) and [Use S3 with pipelines](https://docs.skyflow.com/docs/workflows/pipelines/s3) (sign-in required)
- [Vault existing data](https://docs.skyflow.com/docs/vaults/vault-existing-data)
- [De-identify training data with Detect and Pipelines](https://docs.skyflow.com/docs/de-identification/use-cases/secure-training)
- [Webhooks](https://docs.skyflow.com/docs/workflows/webhooks) and [Triggers](https://docs.skyflow.com/docs/workflows/triggers)
