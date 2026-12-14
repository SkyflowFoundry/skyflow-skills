# Detect API (De-identification, Re-identification, Guardrails)

The Detect API finds sensitive data (PII, PHI, PCI) in text, documents, images, and audio, and replaces it with entity labels, masks, or vault tokens. Vault tokens can later be re-identified. Guardrails check text for toxicity and denied topics.

**Detect v2 (`/v2/detect/...`) is the current API.** v1 (`/v1/detect/...`) is deprecated; see [Deprecated: v1 → v2 mapping](#deprecated-v1--v2-mapping).

| | |
|---|---|
| **Base URL** | `$VAULT_URL`: your vault URL, for example `https://abc123.vault.skyflowapis.com` (production) or `https://abc123.vault.skyflowapis-preview.com` (sandbox). Copy it from Studio (vault menu > **View vault details**). **Flow Vault customers:** confirm which host serves Detect for your vault (Studio vault details, or your Skyflow contact) before calling; pass the Flow Vault's ID as `vaultId`. |
| **Auth** | `Authorization: Bearer $SKYFLOW_BEARER_TOKEN` |
| **Roles** | The caller needs **Detect Invoker** (de-identify, and write de-identified values to the vault), **Detect Manager** (Invoker plus create/update/delete Detect configurations), or **Vault Owner** on the vault. |
| **Re-identifying vault tokens** | Also needs a policy that grants the **Detokenization** action on the destination table and columns, unless the caller is Vault Owner. Detect Invoker or Detect Manager alone isn't enough. |
| **Enablement** | Detect v2 is enabled per account. A `404` with message `V2 APIs are not Implemented` means it isn't enabled yet: contact Skyflow. |
| **Configurations** | Reusable de-identification settings, stored with the Management API. See [detect-configurations.md](detect-configurations.md). |
| **OpenAPI spec** | [detect.openapi.json](detect.openapi.json) |

For an end-to-end workflow (choosing entities, restorable output, LLM prompt protection, files and media), use the [deidentify-sensitive-data](../deidentify-sensitive-data/SKILL.md) skill.

## Quick reference

| Operation | Method and path | operationId | Mode |
|---|---|---|---|
| [De-identify string](#post-deidentify-string---de-identify-text) | `POST /v2/detect/deidentify/string` | `deidentify_string_v2` | Synchronous |
| [De-identify file](#post-deidentify-file---de-identify-a-file-async) | `POST /v2/detect/deidentify/file` | `deidentify_file_v2` | Asynchronous: returns `runId` |
| [Get run](#get-run---get-the-status-and-output-of-a-file-run) | `GET /v2/detect/runs/{runId}?vaultId=` | `get_run_v2` | Poll until done |
| [Re-identify string](#post-reidentify-string---restore-vault-tokens-in-text) | `POST /v2/detect/reidentify/string` | `reidentify_string_v2` | Synchronous |
| [Re-identify file](#post-reidentify-file---restore-vault-tokens-in-a-file) | `POST /v2/detect/reidentify/file` | `reidentify_file_v2` | Synchronous |
| [Check guardrails](#post-check-guardrails---toxicity-and-denied-topics) | `POST /v2/detect/guardrails` | `check_guardrails_v2` | Synchronous |

Environment variables used below: `VAULT_URL`, `VAULT_ID`, `SKYFLOW_BEARER_TOKEN`, and `CONFIGURATION_ID` (from [Create configuration](detect-configurations.md#post-create-configuration---create-a-detect-configuration)).

## Configuration source: exactly one

De-identify string and De-identify file take settings from **exactly one** of:

- `configurationId`: ID of a stored configuration (recommended for production; created with the Management API).
- `configuration`: an inline `DetectConfigV2` object (handy for experiments). It must include `vaultId`.

Sending both returns `400`. Sending neither returns `400`. The two are never merged. The configuration object, its defaults, and its validation rules are in [detect-configurations.md](detect-configurations.md).

## De-identification types (what replaces each entity)

| `deidentificationType` | Output in text | Re-identifiable? |
|---|---|---|
| `ENTITY_UNIQUE_COUNTER` (default) | `[NAME_1]`, `[NAME_2]` | No |
| `ENTITY_ONLY` | `[NAME]` | No |
| `MASK` | Each character replaced by a mask character, same length as the original | No |
| `VAULT_TOKEN` | `[NAME_yAn5jzJ]`: the value is stored in a vault column (or Flow Vault token group) and a vault token is returned | **Yes**, with `includePrefix: YES` (the default) |

Only `VAULT_TOKEN` output can be re-identified. `VAULT_TOKEN` requires a `destination` and works only for text and these file formats: `txt`, `json`, `csv`, `xml`, `jsonl`, `docx`, `xlsx`, `pptx`, `eml`.

---

## POST DEIDENTIFY STRING - De-identify text

**Endpoint**: `POST /v2/detect/deidentify/string`
**Operation**: `deidentify_string_v2`

Detects sensitive entities in a string and returns the de-identified text plus entity metadata.

With a stored configuration:

```bash
curl -X POST "$VAULT_URL/v2/detect/deidentify/string" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "My name is John Doe and my email is johndoe@acme.com.",
    "configurationId": "'"$CONFIGURATION_ID"'"
  }'
```

**Response** (configuration uses `ENTITY_UNIQUE_COUNTER` and the default `returnEntities`, so `value` is empty):

```json
{
  "processedText": "My name is [NAME_1] and my email is [EMAIL_ADDRESS_1].",
  "entities": [
    {
      "token": "NAME_1",
      "value": "",
      "location": { "startIndex": 11, "endIndex": 19, "startIndexProcessed": 11, "endIndexProcessed": 19 },
      "entityType": "NAME",
      "entityScores": { "NAME": 0.9152, "NAME_GIVEN": 0.4457, "NAME_FAMILY": 0.4583 }
    },
    {
      "token": "EMAIL_ADDRESS_1",
      "value": "",
      "location": { "startIndex": 36, "endIndex": 52, "startIndexProcessed": 36, "endIndexProcessed": 53 },
      "entityType": "EMAIL_ADDRESS",
      "entityScores": { "EMAIL_ADDRESS": 0.8955 }
    }
  ],
  "metrics": { "size": 0.05, "wordCount": 10, "characterCount": 53 }
}
```

With an inline configuration (quick experiments):

```bash
curl -X POST "$VAULT_URL/v2/detect/deidentify/string" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Call Maria Lopez at 415-555-0132 about card 4111 1111 1111 1111.",
    "configuration": {
      "vaultId": "'"$VAULT_ID"'",
      "detect": {
        "entities": [
          { "entityType": "NAME", "deidentificationType": "ENTITY_ONLY" },
          { "entityType": "PHONE_NUMBER", "deidentificationType": "MASK" },
          { "entityType": "CREDIT_CARD", "deidentificationType": "ENTITY_UNIQUE_COUNTER" }
        ],
        "returnEntities": "NONE"
      }
    }
  }'
```

**Request Body**:

- `text`*: Text to de-identify.
- `configurationId`: ID of a stored configuration. Set exactly one of `configurationId` or `configuration`.
- `configuration`: Inline `DetectConfigV2` (must contain `vaultId`). See [detect-configurations.md](detect-configurations.md#configuration-reference-detectconfigv2).

**Response fields**:

- `processedText`: The de-identified text.
- `entities[]`: One entry per detected entity: `token` (replacement without brackets), `value` (original text; empty unless `returnEntities` is `ALL`), `location` (`startIndex`/`endIndex` in the input, `startIndexProcessed`/`endIndexProcessed` in `processedText`), `entityType` (best label), `entityScores` (label → confidence). Empty when `returnEntities` is `NONE`.
- `metrics`: `size` (KB), `wordCount`, `characterCount`.

Only the entity types listed in `detect.entities` are detected. To detect everything, include `{"entityType": "ALL", ...}`; explicit entries for specific types override the `ALL` entry.

---

## POST DEIDENTIFY FILE - De-identify a file (async)

**Endpoint**: `POST /v2/detect/deidentify/file`
**Operation**: `deidentify_file_v2`

Starts an asynchronous de-identification run for one file and returns a `runId`. Poll [Get run](#get-run---get-the-status-and-output-of-a-file-run) for the output. One endpoint handles every format; format-specific behavior comes from the configuration's `media` object.

Base64 input. Build the body on stdin: base64 content passed as a shell argument (`-d '…'` or `jq --arg`) fails with "Argument list too long" for files over roughly 100 KB.

```bash
base64 < claim-form.pdf | tr -d '\n' \
  | jq -Rs --arg cfg "$CONFIGURATION_ID" \
      '{dataSource: "BASE64", value: ., dataFormat: "pdf", configurationId: $cfg}' \
  | curl -X POST "$VAULT_URL/v2/detect/deidentify/file" \
      -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
      -H "Content-Type: application/json" \
      --data-binary @-
```

The body that pipeline sends:

```json
{
  "dataSource": "BASE64",
  "value": "JVBERi0xLjcKJcfsj6IK",
  "dataFormat": "pdf",
  "configurationId": "j0c25c40cb214b04961c619f60b24c8d"
}
```

For large files, pass a presigned URL instead (avoids shell argument limits and large request bodies):

```bash
curl -X POST "$VAULT_URL/v2/detect/deidentify/file" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "dataSource": "PRESIGNED_URL",
    "value": "'"$PRESIGNED_INPUT_URL"'",
    "dataFormat": "docx",
    "configurationId": "'"$CONFIGURATION_ID"'"
  }'
```

**Response**:

```json
{
  "runId": "8e1f02be-95f1-4868-af33-3c8419bd0d73"
}
```

**Request Body**:

- `dataSource`*: How the file is supplied.
  - `BASE64`: `value` is the base64-encoded file content (standard encoding, no line breaks).
  - `PRESIGNED_URL`: `value` is an `https` presigned URL on Amazon S3 (`*.amazonaws.com`), Google Cloud Storage (`storage.googleapis.com`), or Azure Blob Storage (`*.blob.core.windows.net`). Other hosts return `400`. The URL **path must end in the file extension** (for example `…/claim-form.pdf?X-Amz-…`): the format is taken from it, a missing extension returns `400`, and `dataFormat` can't override it.
  - `SKYFLOW_ID`: `value` is the `skyflow_id` of a vault record whose file column holds the file. The configuration must have a `fileMapping` whose `source` names that file column (`table.column`); output is written to the `fileMapping` destination column. Not supported for Flow Vault vaults.
- `value`*: File content, URL, or Skyflow ID, according to `dataSource`.
- `dataFormat`: One of `mp3`, `wav`, `pdf`, `txt`, `csv`, `json`, `jpg`, `jpeg`, `tif`, `tiff`, `png`, `bmp`, `xls`, `xlsx`, `doc`, `docx`, `ppt`, `pptx`, `xml`, `dcm`, `jsonl`, `zip`, `gif`, `eml`. The server detects the actual format (from content for `BASE64`, from the file extension for URLs and Skyflow IDs), so this field is informational. Sending the correct value is harmless.
- `configurationId` / `configuration`: Exactly one. See [Configuration source](#configuration-source-exactly-one).

**Errors to expect**: password-protected files return `400`; unsupported types return a `4xx` with `File type <type> is not supported`; files above the per-type size limit are rejected before processing (limits are in the [file and media options](../deidentify-sensitive-data/file-and-media-options.md) guide). For bulk or oversized workloads, use a Detect pipeline (see the [deidentify-sensitive-data](../deidentify-sensitive-data/SKILL.md) skill).

---

## GET RUN - Get the status and output of a file run

**Endpoint**: `GET /v2/detect/runs/{runId}`
**Operation**: `get_run_v2`

Returns the status of a De-identify file run and, when it succeeds, its output files.

```bash
curl -X GET "$VAULT_URL/v2/detect/runs/$RUN_ID?vaultId=$VAULT_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN"
```

**Response** (still running; keep polling):

```json
{
  "status": "IN_PROGRESS",
  "output": [],
  "message": ""
}
```

**Response** (succeeded, Base64 input):

```json
{
  "status": "SUCCESS",
  "outputType": "BASE64",
  "output": [
    {
      "processedFile": "JVBERi0xLjcKJcOkw7zDtsOfCjIgMCBvYmoKPDwvTGVuZ3RoIDMgMCBSL0ZpbHRlci9GbGF0ZURlY29kZT4+",
      "processedFileType": "REDACTED_FILE",
      "processedFileExtension": "pdf"
    },
    {
      "processedFile": "W3sidG9rZW4iOiJOQU1FXzEiLCJlbnRpdHlUeXBlIjoiTkFNRSJ9XQ==",
      "processedFileType": "ENTITIES",
      "processedFileExtension": "json"
    }
  ],
  "message": "De-identification completed successfully.",
  "metrics": { "size": 182.4, "pages": 3 }
}
```

**Response** (failed; note this still comes back as HTTP `200`):

```json
{
  "status": "FAILED",
  "output": [],
  "message": "Processing failed: the file is corrupt or unreadable."
}
```

**Parameters**:

- `runId`* (path): The `runId` returned by De-identify file.
- `vaultId`* (query): The vault ID used for the run. Required.

**Response fields**:

- `status`: `QUEUED`, `IN_PROGRESS`, `SUCCESS`, `FAILED`, or `UNKNOWN`. Treat `QUEUED` and `IN_PROGRESS` as pending. `FAILED` is returned with HTTP `200`, so check `status`, not only the HTTP code. An unknown `runId` returns `404`.
- `outputType`: Mirrors the input `dataSource`: `BASE64` → base64 content; `PRESIGNED_URL` → presigned download URLs; `SKYFLOW_ID` → output stored in the vault at the `fileMapping` destination.
- `output[]`: `processedFile` (content, URL, or reference), `processedFileType`, `processedFileExtension`. Select outputs by `processedFileType`, not by position. Types:

  | `processedFileType` | Contents |
  |---|---|
  | `REDACTED_FILE` | The de-identified or redacted file, in the input format (documents, PDFs, images, processed audio) |
  | `REDACTED_TEXT` | De-identified OCR text extracted from an image (`txt`) |
  | `ENTITIES` | Detected entities (`json`) |
  | `OBJECT_ENTITIES` | Detected object entities such as faces or logos (`json`) |
  | `REDACTED_TRANSCRIPTION` | De-identified audio transcript (`txt`) |
  | `REDACTED_DEEPGRAM_TRANSCRIPTION_DIARIZE_JSON` | De-identified, speaker-labeled (diarized) transcript (`json`) |
  | `REIDENTIFIED_FILE` | Returned by Re-identify file |
  | `NONE` | Placeholder value; not expected in results |

- `message`: Status details, including the failure reason.
- `metrics`: Any of `size` (KB), `wordCount`, `characterCount`, `pages`, `slides`, `duration` (seconds), depending on the format.

**Presigned output URLs expire after about 15 minutes.** Each Get run call returns freshly signed URLs, so call Get run again instead of retrying an expired link.

### Polling a run

Poll with exponential backoff: start at 1 second, double each time, cap the interval at 15 seconds, and set an overall timeout that fits the file (large PDFs and audio can take minutes).

```bash
delay=1
while true; do
  RUN=$(curl -s "$VAULT_URL/v2/detect/runs/$RUN_ID?vaultId=$VAULT_ID" \
    -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN")
  STATUS=$(echo "$RUN" | jq -r '.status')
  case "$STATUS" in
    QUEUED|IN_PROGRESS) sleep "$delay"; delay=$(( delay * 2 > 15 ? 15 : delay * 2 )) ;;
    SUCCESS) echo "$RUN" | jq '.output[] | {processedFileType, processedFileExtension}'; break ;;
    *) echo "Run ended with status $STATUS: $(echo "$RUN" | jq -r '.message')"; break ;;
  esac
done
```

To save a Base64 output: `echo "$RUN" | jq -r '.output[] | select(.processedFileType=="REDACTED_FILE") | .processedFile' | base64 --decode > redacted.pdf`.

---

## POST REIDENTIFY STRING - Restore vault tokens in text

**Endpoint**: `POST /v2/detect/reidentify/string`
**Operation**: `reidentify_string_v2`

Replaces vault tokens in text (for example `[NAME_yAn5jzJ]`) with their original values, subject to the caller's permissions and any `redactionLevel` overrides.

```bash
curl -X POST "$VAULT_URL/v2/detect/reidentify/string" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultId": "'"$VAULT_ID"'",
    "text": "Hello [NAME_yAn5jzJ], we emailed [EMAIL_ADDRESS_FQmoX7B].",
    "redactionLevel": [
      { "entityName": "EMAIL_ADDRESS", "redactionType": "REDACTED" }
    ]
  }'
```

**Response**:

```json
{
  "processedText": "Hello John Doe, we emailed *REDACTED*.",
  "metrics": { "size": 0.06, "wordCount": 6, "characterCount": 57 }
}
```

**Request Body**:

- `vaultId`*: The vault that holds the tokens (the configuration's `vaultId` at de-identification time).
- `text`*: Text containing vault tokens. Text without tokens is returned unchanged.
- `redactionLevel[]`: Optional per-entity or per-token-group overrides. Each entry pairs exactly one target with one replacement, and the pairing depends on the vault type:

  | Vault type | Target field | Replacement field | Values |
  |---|---|---|---|
  | Skyflow (classic) vault | `entityName` (an entity type, not `ALL` or `NONE`) | `redactionType` | `REDACTED` (`*REDACTED*`), `MASKED` (the column's mask), `PLAIN_TEXT` (original value) |
  | Flow Vault | `tokenGroupName` | `redactionPattern` | Name of a redaction pattern configured in the vault |

  Mixing pairs (for example `entityName` with `redactionPattern`) and duplicate targets return `400`. `redactionType: DEFAULT` is rejected.

**What can be re-identified**: only tokens produced by `VAULT_TOKEN` with `includePrefix: YES`. `ENTITY_UNIQUE_COUNTER`, `ENTITY_ONLY`, and `MASK` output can't be restored, and neither can vault tokens created with `includePrefix: NO`. Returned values also depend on the vault's column settings and the caller's detokenization permissions.

---

## POST REIDENTIFY FILE - Restore vault tokens in a file

**Endpoint**: `POST /v2/detect/reidentify/file`
**Operation**: `reidentify_file_v2`

Re-identifies vault tokens inside a file and returns the restored file synchronously.

```bash
base64 < deidentified-notes.txt | tr -d '\n' \
  | jq -Rs --arg vault "$VAULT_ID" \
      '{dataSource: "BASE64", value: ., dataFormat: "txt", vaultId: $vault,
        redactionLevel: [{entityName: "SSN", redactionType: "REDACTED"}]}' \
  | curl -X POST "$VAULT_URL/v2/detect/reidentify/file" \
      -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
      -H "Content-Type: application/json" \
      --data-binary @-
```

**Response**:

```json
{
  "status": "SUCCESS",
  "outputType": "BASE64",
  "output": [
    {
      "processedFile": "UGF0aWVudDogSm9obiBEb2UKU1NOOiAqUkVEQUNURUQqCg==",
      "processedFileType": "REIDENTIFIED_FILE",
      "processedFileExtension": "txt"
    }
  ],
  "metrics": { "size": 0.04, "wordCount": 5, "characterCount": 33 }
}
```

**Request Body**:

- `dataSource`*: `BASE64` or `PRESIGNED_URL` (same host rules as De-identify file). `SKYFLOW_ID` is rejected for re-identification.
- `value`*: Base64 content or presigned URL.
- `dataFormat`: `txt`, `csv`, `json`, `xlsx`, `docx`, `pptx`, `xml`, or `jsonl`. `eml` isn't supported: send the email's text to Re-identify string instead.
- `vaultId`*: The vault that holds the tokens.
- `redactionLevel[]`: Same pairing rules as Re-identify string.

---

## POST CHECK GUARDRAILS - Toxicity and denied topics

**Endpoint**: `POST /v2/detect/guardrails`
**Operation**: `check_guardrails_v2`

Checks plain text for toxic language and for topics you want to block. Use it on user prompts before sending them to an LLM, and optionally on model output.

```bash
curl -X POST "$VAULT_URL/v2/detect/guardrails" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultId": "'"$VAULT_ID"'",
    "text": "Who won the football match yesterday?",
    "checkToxicity": true,
    "denyTopics": ["sports", "politics"]
  }'
```

**Response**:

```json
{
  "text": "Who won the football match yesterday?",
  "toxic": false,
  "deniedTopic": true,
  "validation": "FAILED"
}
```

**Request Body**:

- `vaultId`*: ID of a vault you have Detect access to.
- `text`*: Plain text to check, up to 500,000 characters.
- `checkToxicity`: Check for toxic language. Default `true`.
- `denyTopics[]`: Topics to block, up to 100 entries of up to 60 characters each.

**Response fields**: `toxic` and `deniedTopic` (booleans), and `validation`: `PASSED` or `FAILED` (uppercase). Block or reroute the request when `validation` is `FAILED`.

---

## Detect Configurations (Management API)

Stored configurations live on the Management API host (`$MANAGEMENT_URL`, `https://manage.skyflowapis.com` or `https://manage.skyflowapis-preview.com`), not the vault host. Full reference, field rules, and validated example configurations: [detect-configurations.md](detect-configurations.md).

| Operation | Method and path | operationId |
|---|---|---|
| Create | `POST /v2/detect/configurations` | `create-detect-config-v2` |
| Get | `GET /v2/detect/configurations/{configurationId}` | `get-detect-config-v2` |
| List for a vault | `GET /v2/detect/configurations/vaults/{vaultId}?page=&limit=` | `list-detect-configs-v2` |
| Update (full replace) | `PUT /v2/detect/configurations/{configurationId}` | `update-detect-config-v2` |
| Delete | `DELETE /v2/detect/configurations/{configurationId}` | `delete-detect-config-v2` |

---

## Deprecated: v1 → v2 mapping

The v1 Detect API and Detect Configurations V1 are deprecated. Build new integrations on v2, and migrate existing v1 calls using the tables below. Don't copy v1 request shapes into v2 calls.

### Endpoint mapping

| v1 (deprecated) | v2 |
|---|---|
| `POST /v1/detect/deidentify/string` (`deidentify_string`) | `POST /v2/detect/deidentify/string` (`deidentify_string_v2`) |
| `POST /v1/detect/deidentify/file` (`deidentify_file`) | `POST /v2/detect/deidentify/file` (`deidentify_file_v2`) |
| `POST /v1/detect/deidentify/file/text`, `/file/structured_text`, `/file/document`, `/file/document/pdf`, `/file/spreadsheet`, `/file/presentation`, `/file/image`, `/file/audio` | `POST /v2/detect/deidentify/file`: one endpoint for all formats; format options move to `configuration.media` |
| `GET /v1/detect/runs/{run_id}?vault_id=` (`get_run`) | `GET /v2/detect/runs/{runId}?vaultId=` (`get_run_v2`) |
| `POST /v1/detect/reidentify/string` (`reidentify_string`) | `POST /v2/detect/reidentify/string` (`reidentify_string_v2`) |
| `POST /v1/detect/reidentify/file` (`reidentify_file`) | `POST /v2/detect/reidentify/file` (`reidentify_file_v2`) |
| `POST /v1/detect/guardrails` (`check_guardrails`) | `POST /v2/detect/guardrails` (`check_guardrails_v2`) |
| Management `/v1/detect/configurations` (V1 configurations) | Management `/v2/detect/configurations` (V2 configurations; not interchangeable with V1 IDs) |

### Field mapping

| v1 field | v2 equivalent |
|---|---|
| `vault_id` (de-identify requests) | `configuration.vaultId` or the stored configuration's `vaultId` |
| `vault_id` (re-identify, guardrails, get run) | `vaultId` |
| `configuration_id` (V1 configuration) | `configurationId` (create a new V2 configuration) |
| `entity_types[]` | `detect.entities[].entityType` (one entry per type, or `ALL`) |
| `token_type.default`, `token_type.entity_only[]`, `token_type.entity_unq_counter[]`, `token_type.vault_token[]`, `token_type.mask[]` | `detect.entities[].deidentificationType` per entity: `ENTITY_ONLY`, `ENTITY_UNIQUE_COUNTER`, `VAULT_TOKEN` (plus `destination`), `MASK` |
| `allow_regex[]` | `detect.skip[]` |
| `restrict_regex[]` | `detect.restrict[]` |
| `transformations.shift_dates` (`min_days`, `max_days`, `entity_types`) | `detect.entities[].transformation.shiftDates` (`minDays`, `maxDays`) on each date entity |
| `file.base64` + `file.data_format` | `dataSource: "BASE64"` + `value` (+ optional `dataFormat`) |
| `file.skyflow_id` | `dataSource: "SKYFLOW_ID"` + `value`, with `fileMapping` in the configuration |
| Category-endpoint options (audio, PDF, image fields) | `configuration.media.audio`, `media.document.pdf`, `media.image` |
| `format` (re-identify) | `redactionLevel[]` |
| `processed_text`, `entity_type`, `entity_scores`, `start_index`, `end_index` | `processedText`, `entityType`, `entityScores`, `startIndex`, `endIndex` |
| `word_count`, `character_count` (top level) | `metrics.wordCount`, `metrics.characterCount` |
| `run_id` | `runId` |
| `check_toxicity`, `deny_topics`, `denied_topic` | `checkToxicity`, `denyTopics`, `deniedTopic` |

### Key behavior changes

- Options move out of each request into a configuration: stored (`configurationId`) or inline (`configuration`), exactly one.
- Fields are camelCase and enum values are uppercase (`SUCCESS`, `REDACTED_FILE`, `ENTITIES`).
- `PRESIGNED_URL` input is available, and output mirrors the input type.
- New in v2: `MASK`, `includePrefix`/`prefixOverride`, custom types with vault tokens, `returnEntities`, object entities, `eml` input, `QUEUED` run status, `metrics` on every response.
- `returnEntities` defaults to `EXCLUDE_SENSITIVE_DATA`, so entity `value` is empty unless you set `ALL`.
- Re-identify file returns `output` as an array.

### Migration checklist

- [ ] Confirm Detect v2 is enabled for the account (a `404 V2 APIs are not Implemented` means it isn't).
- [ ] Translate each v1 option set into a V2 configuration and create it with the Management API; record the `configurationId`.
- [ ] Switch paths to `/v2/detect/...` and the request bodies to the v2 shapes above.
- [ ] Replace category-specific file endpoints with the single De-identify file endpoint plus `media` options.
- [ ] Update response parsing: camelCase, uppercase enums, `metrics`, `processedFileType`, and `QUEUED`.
- [ ] Set `returnEntities: "ALL"` if your code reads entity values.
- [ ] If you re-identify, make sure restorable entities use `VAULT_TOKEN` with a `destination`.
- [ ] Run v1 and v2 side by side on sample data and compare outputs before cutting over.

---

## Gotchas

1. **Exactly one of `configurationId` / `configuration`.** Both or neither returns `400`.
2. **Entity values are empty by default.** `returnEntities` defaults to `EXCLUDE_SENSITIVE_DATA`; set `"returnEntities": "ALL"` in the configuration if you need `value`.
3. **Only vault tokens re-identify.** Counter, entity-only, and mask output is one-way. Use `VAULT_TOKEN` with a `destination` and keep `includePrefix: YES` for anything you must restore.
4. **Listing entities narrows detection.** If `detect.entities` lists specific types without `ALL`, only those types are detected.
5. **`FAILED` runs return HTTP `200`.** Always read `status`.
6. **Treat `QUEUED` like `IN_PROGRESS`.**
7. **Presigned output URLs expire in about 15 minutes.** Call Get run again for fresh links.
8. **`vaultId` is required on Get run, Re-identify, and Guardrails.**
9. **`SKYFLOW_ID` input needs a configuration with `fileMapping`** and isn't supported on Flow Vault. Re-identify file rejects `SKYFLOW_ID`.
10. **Presigned URL hosts are restricted** to `https` on S3, Google Cloud Storage, or Azure Blob Storage.
11. **Unknown or misspelled fields fail on the Detect API** (`400`), but the Management API silently drops unknown fields when you store a configuration. Read the configuration back with Get to confirm what was saved.
12. **`media` sub-objects: set every field you need.** Defaults apply only when a whole sub-object is omitted; see [detect-configurations.md](detect-configurations.md#media).
13. **Audio: processed audio or a transcript, not both.** `outputProcessedAudio: true` with any `outputTranscription` other than `NONE` returns `400`.
14. **`restrict` and `skip` are arrays of regex strings**, not objects. A pattern must match the whole detected entity to apply to it.
15. **Guardrails take plain text only** and return uppercase `PASSED`/`FAILED`.

## Entity types

`entityType` accepts the Detect entity enum (for example `NAME`, `EMAIL_ADDRESS`, `PHONE_NUMBER`, `SSN`, `CREDIT_CARD`, `LOCATION_ADDRESS`, `DOB`, `HEALTHCARE_NUMBER`) plus `ALL`. Common aliases such as `EMAIL`, `PHONE`, `PERSON`, or `ADDRESS` aren't valid. The full list, grouped by category, with recommended PII, PCI, and PHI sets: [entity-types.md](../deidentify-sensitive-data/entity-types.md). The authoritative enum is `Detect_Entity.entityType` in [detect.openapi.json](detect.openapi.json).

## Related documentation

- [Detect overview](https://docs.skyflow.com/docs/de-identification)
- [Sanitize text](https://docs.skyflow.com/docs/de-identification/deidentify-data/text), [files](https://docs.skyflow.com/docs/de-identification/deidentify-data/files), [audio](https://docs.skyflow.com/docs/de-identification/deidentify-data/audio), [images](https://docs.skyflow.com/docs/de-identification/deidentify-data/images)
- [Restore text](https://docs.skyflow.com/docs/de-identification/reidentify-data/text), [Restore files](https://docs.skyflow.com/docs/de-identification/reidentify-data/files)
- [Configurations](https://docs.skyflow.com/docs/de-identification/configurations)
- [Guardrails](https://docs.skyflow.com/docs/de-identification/capabilities/guardrails)
- [Detect API reference](https://docs.skyflow.com/api/detect)
