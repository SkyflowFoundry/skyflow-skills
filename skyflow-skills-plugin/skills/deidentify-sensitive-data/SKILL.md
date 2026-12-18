---
name: deidentify-sensitive-data
description: De-identify, redact, mask, or tokenize sensitive data (PII, PHI, PCI) in text, documents, spreadsheets, PDFs, images, and audio with Skyflow Detect v2, and re-identify it later. Use when protecting LLM prompts and AI agent inputs, redacting HIPAA/PHI or PCI data in files or call recordings, building a Detect configuration, choosing entity types and de-identification types (vault tokens, counters, masks), polling file runs, restoring tokens, adding guardrails (toxicity, denied topics), or choosing between the Detect API, Triggers, and Detect pipelines for bulk de-identification.
---

# De-identify Sensitive Data with Skyflow Detect

This skill takes you from "I have text, files, or media with sensitive data" to a working Detect v2 integration: the right pattern, the right entities, restorable output where you need it, a stored configuration, and correct calls for de-identify, poll, re-identify, and guardrails.

Endpoint details live in [detect-api.md](../call-rest-apis/detect-api.md) (Detect API) and [detect-configurations.md](../call-rest-apis/detect-configurations.md) (configurations on the Management API). This skill tells the agent which of those to use and how to combine them.

## Prerequisites

1. **Detect v2 enabled** for the account. If any `/v2/detect` call returns `404` with `V2 APIs are not Implemented`, ask Skyflow to enable it.
2. **A vault.** Detect calls run against a vault (`vaultId`) even when nothing is stored. To restore values later, the vault needs tokenized columns for them; the Detect vault template (Studio > **Add Vault** > **Start with a template** > **Detect**) creates one tokenized `<entity>_entity` column per entity type. See [create-vault](../create-vault/SKILL.md).
3. **A role on that vault**: Detect Invoker (de-identify), Detect Manager (also manage configurations), or Vault Owner. Re-identifying vault tokens also needs a Detokenization policy on the destination columns unless the caller is Vault Owner.
4. **Environment variables** (never paste tokens into chat; see [get-started](../get-started/SKILL.md) for setting credentials):

```bash
export VAULT_URL="https://abc123.vault.skyflowapis.com"      # sandbox: https://abc123.vault.skyflowapis-preview.com
export VAULT_ID="f4b3a2c1d0e9f8a7b6c5d4e3f2a1b0c9"
export MANAGEMENT_URL="https://manage.skyflowapis.com"         # sandbox: https://manage.skyflowapis-preview.com
# SKYFLOW_BEARER_TOKEN and SKYFLOW_ACCOUNT_ID come from the user's environment or secret store
```

## Step 1: Choose the pattern

| Your situation | Pattern | How |
|---|---|---|
| Real-time text: chat messages, LLM prompts, agent inputs, form fields, logs | **De-identify string** (sync) + optional **Guardrails** | [detect-api.md: De-identify string](../call-rest-apis/detect-api.md#post-deidentify-string---de-identify-text) |
| A few files at a time (documents, PDFs, images, recordings) within the per-file limits | **De-identify file** (async) + **poll Get run** | [detect-api.md: De-identify file](../call-rest-apis/detect-api.md#post-deidentify-file---de-identify-a-file-async) |
| Files uploaded to a Skyflow vault file column, de-identified automatically | **Triggers** (beta): `vaultColumn.updated` → `deidentifyFile.invoke`, with a configuration that has `fileMapping` | [Triggers](#triggers-vault-file-columns) below |
| Buckets or folders of files, backfills, or files larger than per-request limits | **Detect pipeline** (beta, Skyflow-configured) | [run-pipelines](../run-pipelines/SKILL.md) skill |

Per-file limits and per-format behavior: [file-and-media-options.md](file-and-media-options.md).

## Step 2: Choose entities

Start from a recommended group and adjust. Full list and categories: [entity-types.md](entity-types.md).

| Data | Start with |
|---|---|
| General customer PII | PII group: `NAME_GIVEN`, `NAME_FAMILY`, `EMAIL_ADDRESS`, `PHONE_NUMBER`, `URL`, `LOCATION_ADDRESS`, `LOCATION_ADDRESS_STREET`, `LOCATION_CITY`, `LOCATION_STATE`, `LOCATION_ZIP`, `LOCATION_COUNTRY`, `SSN`, `DOB` |
| Payments | PCI group: `CREDIT_CARD`, `CREDIT_CARD_EXPIRATION`, `CVV`, `BANK_ACCOUNT` |
| Healthcare (HIPAA Safe Harbor) | PHI group (18 identifiers incl. `NAME`, `DATE`, `HEALTHCARE_NUMBER`, `IP_ADDRESS`); add `CONDITION`, `DRUG`, `DOSE`, `INJURY`, `MEDICAL_PROCESS` to redact clinical content |
| "Remove anything sensitive" | `{"entityType": "ALL", ...}` as a catch-all, then override specific types |

Rules that trip agents up:

- Names are exact enum values: `EMAIL_ADDRESS` (not `EMAIL`), `NAME` (not `PERSON`), `LOCATION_ADDRESS` (not `ADDRESS`), `DOB` (not `DATE_OF_BIRTH`).
- Listing specific entities **without** `ALL` detects only those types.
- For identifiers no built-in type covers (employee IDs, claim numbers), add `customTypes` with regexes. Keep known-safe values in plain text with `skip` (for example your company name).
- Faces, signatures, license plates, and logos are `objectEntities`, off by default.

## Step 3: Choose how each entity is replaced, and whether it must be restorable

| Type | Output | Restorable | Use for |
|---|---|---|---|
| `ENTITY_UNIQUE_COUNTER` (default) | `[NAME_1]`, `[NAME_2]` | No | LLM context where identity consistency matters within one request; analytics |
| `ENTITY_ONLY` | `[NAME]` | No | Maximum minimization; values you never need back (CVV) |
| `MASK` | Same-length mask characters | No | Downstream systems that validate field length or fixed-width layouts |
| `VAULT_TOKEN` | `[NAME_yAn5jzJ]` | **Yes** | Anything a person or system must see again later |

Decide per entity. **Only `VAULT_TOKEN` output can be re-identified**, and only with `includePrefix: YES` (the default). Counters, labels, and masks are one-way: there's nothing to look up.

`VAULT_TOKEN` requirements:

- `destination` on the entry: `table.column` (Skyflow vault or Flow Vault with a schema) or a token group name (schemaless Flow Vault).
- The column must be tokenized, and its table must have no required columns (each value is inserted as its own record). The Detect template's `table1.<entity>_entity` columns satisfy both.
- Works for strings and `txt`, `json`, `jsonl`, `csv`, `xml`, `docx`, `xlsx`, `pptx`, `eml`. Other formats (PDF, images, audio) are redacted, not vault-tokenized.

## Step 4: Create a stored configuration

Prefer a stored configuration (`configurationId`) over an inline `configuration` for production: it's validated against the vault at create time, reused across strings and files, and required by Triggers and pipelines. Inline configurations are fine for experiments.

```bash
curl -X POST "$MANAGEMENT_URL/v2/detect/configurations" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "chat-pii-restorable",
    "description": "Vault tokens for names, emails, phones; counters for the rest",
    "vaultId": "'"$VAULT_ID"'",
    "detect": {
      "entities": [
        { "entityType": "NAME", "deidentificationType": "VAULT_TOKEN", "destination": "table1.name_entity" },
        { "entityType": "EMAIL_ADDRESS", "deidentificationType": "VAULT_TOKEN", "destination": "table1.email_address_entity" },
        { "entityType": "PHONE_NUMBER", "deidentificationType": "VAULT_TOKEN", "destination": "table1.phone_number_entity" },
        { "entityType": "CVV", "deidentificationType": "ENTITY_ONLY" },
        { "entityType": "ALL", "deidentificationType": "ENTITY_UNIQUE_COUNTER" }
      ],
      "returnEntities": "EXCLUDE_SENSITIVE_DATA"
    }
  }'
# → {"configurationId": "j0c25c40cb214b04961c619f60b24c8d"}
export CONFIGURATION_ID="j0c25c40cb214b04961c619f60b24c8d"
```

Then read it back with `GET $MANAGEMENT_URL/v2/detect/configurations/$CONFIGURATION_ID`: the Management API silently drops misspelled fields. For files and media, add `media` options, and set **every** field of any `media` sub-object you include. Ready-made, validated configurations (LLM text, PII/PCI documents with vault tokens, diarized call transcripts, scanned PDFs and images) are in [detect-configurations.md](../call-rest-apis/detect-configurations.md#example-configurations).

## Step 5: De-identify, and poll file runs

**Text** (synchronous):

```bash
curl -X POST "$VAULT_URL/v2/detect/deidentify/string" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Hi, I am John Doe. Email me at john.doe@example.com.",
    "configurationId": "'"$CONFIGURATION_ID"'"
  }'
# → "processedText": "Hi, I am [NAME_DiUMseb]. Email me at [EMAIL_ADDRESS_gqmDhRO]."
```

**Files** (asynchronous): submit with `dataSource` `BASE64`, `PRESIGNED_URL`, or `SKYFLOW_ID`; you get a `runId`. Poll `GET $VAULT_URL/v2/detect/runs/$RUN_ID?vaultId=$VAULT_ID` with backoff (1 s doubling to a 15 s cap) while `status` is `QUEUED` or `IN_PROGRESS`; stop on `SUCCESS` or `FAILED` (both are HTTP `200`). A ready-to-run polling loop is in [detect-api.md](../call-rest-apis/detect-api.md#polling-a-run).

Handle the result:

- Pick outputs by `processedFileType` (`REDACTED_FILE`, `ENTITIES`, `REDACTED_TRANSCRIPTION`, ...), not array position.
- Output mirrors input: Base64 in → Base64 out; presigned URL in → presigned URLs out (they expire in about 15 minutes, so call Get run again for fresh links); Skyflow ID in → written to the `fileMapping` destination column.
- Entity `value` is empty unless the configuration sets `"returnEntities": "ALL"`. Leave it that way unless you truly need the raw values back in the response.

## Step 6: Re-identify

```bash
curl -X POST "$VAULT_URL/v2/detect/reidentify/string" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultId": "'"$VAULT_ID"'",
    "text": "Hello [NAME_DiUMseb], I sent the reset link to [EMAIL_ADDRESS_gqmDhRO].",
    "redactionLevel": [
      { "entityName": "EMAIL_ADDRESS", "redactionType": "REDACTED" }
    ]
  }'
# → "processedText": "Hello John Doe, I sent the reset link to *REDACTED*."
```

- Use `redactionLevel` to reveal less for some audiences: Skyflow vault → `entityName` + `redactionType` (`PLAIN_TEXT`, `MASKED`, `REDACTED`); Flow Vault → `tokenGroupName` + `redactionPattern`.
- What a caller sees also depends on their detokenization policy, so call re-identify with the end user's or service's own scoped credentials, not an all-powerful token.
- Files: Re-identify file accepts `BASE64` or `PRESIGNED_URL` for `txt`, `csv`, `json`, `jsonl`, `xml`, `docx`, `xlsx`, `pptx` (not `eml`, not `SKYFLOW_ID`).

## Step 7: Secure LLM inference (done correctly)

```
user prompt ──► Guardrails (optional) ──► De-identify string ──► LLM ──► Re-identify string ──► user
                 /v2/detect/guardrails     /v2/detect/deidentify/string      /v2/detect/reidentify/string
                 block if FAILED           configurationId with VAULT_TOKEN  vaultId + scoped redactionLevel
```

1. **Guardrails first (optional):** `POST $VAULT_URL/v2/detect/guardrails` with `vaultId`, `text`, `checkToxicity`, `denyTopics` (≤100 topics, ≤60 chars each; text ≤500,000 chars). If `validation` is `FAILED`, don't send the prompt.
2. **De-identify the prompt** with a stored configuration that uses `VAULT_TOKEN` for every entity you'll need to restore in the answer (typically names, emails, phone numbers, account numbers) and counters or `ENTITY_ONLY` for everything else. Counter tokens like `[SSN_1]` can't be restored.
3. **Send `processedText` to the LLM.** In the system prompt, tell the model to keep bracketed tokens such as `[NAME_DiUMseb]` exactly as written and never invent new ones.
4. **Re-identify only the tokens you issued for this conversation.** Re-identify detokenizes every token-shaped string in the text it's given, so a user who pastes (or prompt-injects) someone else's token would get that value back with your service's permissions. Keep an allowlist of the `token` values from this conversation's de-identify responses (so `returnEntities` must not be `NONE`), strip or refuse any other `[LABEL_xxxx]` strings in the model's output, then call re-identify with `vaultId` and a `redactionLevel` that hides what the reader shouldn't see. Text without tokens passes through unchanged.
5. Optionally run guardrails on the model's output, and never log raw prompts or re-identified responses.

The same `[NAME_...]` token comes back for the same value when the destination column uses deterministic tokenization (the Detect template does), which keeps multi-turn conversations consistent. The flip side: anyone who sees de-identified text from two users can tell when they mention the same value, so treat de-identified prompts and logs as sensitive too.

## Triggers (vault file columns)

Triggers (beta) run De-identify file automatically when a vault file column changes. The configuration must have a `fileMapping` (source column, destination column, optional `entitiesDestination` in the same table); see [detect-configurations.md](../call-rest-apis/detect-configurations.md#filemapping). The caller needs `ACCOUNT_ADMIN` or `TRIGGER_ADMIN` plus permission to run the action.

```bash
curl -X POST "$MANAGEMENT_URL/v1/triggers" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "auto-deidentify-uploads",
    "description": "De-identify files uploaded to documents.original_file",
    "event": {
      "type": "vaultColumn.updated",
      "properties": {
        "vaultColumn": { "vaultID": "'"$VAULT_ID"'", "tableName": "documents", "columnName": "original_file" }
      }
    },
    "action": {
      "type": "deidentifyFile.invoke",
      "properties": {
        "deidentifyFile": { "configID": "'"$CONFIGURATION_ID"'" }
      }
    }
  }'
```

Test by uploading a file to the column and checking the destination column. De-identifying files from vault file columns (`SKYFLOW_ID` input) isn't supported on Flow Vault.

## SDKs

Server-side SDKs wrap the Detect operations (method names below). None of them manage Detect configurations: create those with the Management API (Step 4).

| Operation | Java | Node.js | Python | Go |
|---|---|---|---|---|
| De-identify text | `deidentifyString` | `deidentifyString` | `deidentify_text` | `DeidentifyText` |
| Re-identify text | `reidentifyString` | `reidentifyString` | `reidentify_text` | `ReidentifyText` |
| De-identify file | `deidentifyFile` | `deidentifyFile` | `deidentify_file` | `DeidentifyFile` |
| Re-identify file | `reidentifyFile` | `reidentifyFile` | — | — |
| Get a file run | `getRun` | `getRun` | `get_detect_run` | `GetDetectRun` |
| Check guardrails | `checkGuardrails` | `checkGuardrails` | — | — |

Java and Node.js use the Detect v2 methods (beta in Java). Check the SDK docs for exact signatures before writing code: [Java README](https://github.com/skyflowapi/skyflow-java/blob/main/skyvault/README.md#detect), [Node.js README](https://github.com/skyflowapi/skyflow-node#detect), [SDK overview](https://docs.skyflow.com/docs/sdks). Where an SDK lacks an operation, call the REST endpoint.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `404` `V2 APIs are not Implemented` | Detect v2 isn't enabled for the account | Contact Skyflow to enable it |
| `400` when creating or using a configuration with `media` | Partial sub-object (`image` without `maskingMethod`, `pdf` without `processingMode`) or processed audio plus a transcript | Set every field in each included sub-object; use `outputProcessedAudio: false` with a transcript |
| `400` naming a destination, table, column, or token group | `VAULT_TOKEN` destination missing, misspelled (Flow Vault is case-sensitive), not tokenized, or in a table with required columns | Fix the destination; use the Detect template table or a dedicated entities table |
| `400` with both `configurationId` and `configuration` (or neither) | Exactly one is allowed | Send one |
| Entity `value` fields are empty | `returnEntities` defaults to `EXCLUDE_SENSITIVE_DATA` | Set `"returnEntities": "ALL"` in the configuration if needed |
| Re-identify returns the tokens unchanged or redacted | Tokens weren't vault tokens (counters can't be restored), `includePrefix: NO` was used, or the caller lacks Detokenization permission | Use `VAULT_TOKEN` with prefix; grant a detokenize policy or use the right credentials |
| A setting has no effect | Management API dropped an unknown field (`fileMappings`, `restrict: {"pattern": ...}`) | Use exact field names; read the configuration back |
| `400` "password protected" or `4xx` "File type ... is not supported" | Encrypted file, or a format Detect doesn't accept | Remove the password; convert to a supported format |
| Run `status` is `FAILED` (HTTP `200`) | Processing failed; see `message` | Fix the input (corrupt file, over the size limit) and resubmit |
| Presigned output URL returns access denied | URL expired (about 15 minutes) | Call Get run again for fresh URLs |
| `400` invalid presigned URL | Not `https`, or not S3, Google Cloud Storage, or Azure Blob Storage | Use a supported storage provider |
| File rejected for size | Over the per-type limit | Split the file, or use a Detect pipeline |

## Related documentation

- [detect-api.md](../call-rest-apis/detect-api.md): all Detect v2 endpoints, polling, v1 → v2 mapping
- [detect-configurations.md](../call-rest-apis/detect-configurations.md): configuration CRUD, field rules, example configurations
- [entity-types.md](entity-types.md) and [file-and-media-options.md](file-and-media-options.md)
- [run-pipelines](../run-pipelines/SKILL.md): bulk de-identification with Detect pipelines
- [plan-skyflow-implementation](../plan-skyflow-implementation/use-case-patterns.md#aillm-data-protection): AI/LLM data protection pattern
- Docs: [Detect overview](https://docs.skyflow.com/docs/de-identification), [Configurations](https://docs.skyflow.com/docs/de-identification/configurations), [Secure LLM inference](https://docs.skyflow.com/docs/de-identification/use-cases/secure-inference), [Guardrails](https://docs.skyflow.com/docs/de-identification/capabilities/guardrails), [Triggers](https://docs.skyflow.com/docs/workflows/triggers)
