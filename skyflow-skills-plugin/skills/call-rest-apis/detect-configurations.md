# Detect Configurations V2 (Management API)

A Detect configuration is a saved, reusable set of de-identification settings: which entities to detect, how to replace each one, where vault tokens are stored, and how audio, PDFs, and images are processed. Create it once, then pass its `configurationId` to [De-identify string](detect-api.md#post-deidentify-string---de-identify-text) or [De-identify file](detect-api.md#post-deidentify-file---de-identify-a-file-async). One configuration covers every data format.

The same object (`DetectConfigV2`) can be sent inline as `configuration` in a Detect request. Prefer stored configurations in production: they're validated once, versioned in one place, and required by Triggers and Detect pipelines.

| | |
|---|---|
| **Base URL** | `$MANAGEMENT_URL`: `https://manage.skyflowapis.com` (production) or `https://manage.skyflowapis-preview.com` (sandbox). This is the Management host, not the vault host. |
| **Headers** | `Authorization: Bearer $SKYFLOW_BEARER_TOKEN`, `X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID` |
| **Roles** | Create, update, delete: **Detect Manager** or **Vault Owner** on the vault. Get and list: also **Detect Invoker**. |
| **OpenAPI spec** | [management.openapi.json](management.openapi.json) (tag *Detect Configurations V2*); the object schema is also `DetectConfigV2` in [detect.openapi.json](detect.openapi.json) |

## Quick reference

| Operation | Method and path | operationId |
|---|---|---|
| [Create](#post-create-configuration---create-a-detect-configuration) | `POST /v2/detect/configurations` | `create-detect-config-v2` |
| [Get](#get-configuration---get-a-detect-configuration) | `GET /v2/detect/configurations/{configurationId}` | `get-detect-config-v2` |
| [List](#get-list-configurations---list-configurations-for-a-vault) | `GET /v2/detect/configurations/vaults/{vaultId}` | `list-detect-configs-v2` |
| [Update](#put-update-configuration---replace-a-detect-configuration) | `PUT /v2/detect/configurations/{configurationId}` | `update-detect-config-v2` |
| [Delete](#delete-configuration---delete-a-detect-configuration) | `DELETE /v2/detect/configurations/{configurationId}` | `delete-detect-config-v2` |

Detect Configurations V1 (`/v1/detect/configurations`) are deprecated. V1 and V2 configuration IDs aren't interchangeable.

---

## POST CREATE CONFIGURATION - Create a Detect configuration

**Endpoint**: `POST /v2/detect/configurations`
**Operation**: `create-detect-config-v2`

Creates a configuration. The request body **is** the configuration object (not wrapped in a `config` key).

```bash
curl -X POST "$MANAGEMENT_URL/v2/detect/configurations" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "support-chat-pii",
    "description": "Restorable names and emails; one-way counters for everything else",
    "vaultId": "'"$VAULT_ID"'",
    "detect": {
      "entities": [
        { "entityType": "NAME", "deidentificationType": "VAULT_TOKEN", "destination": "table1.name_entity" },
        { "entityType": "EMAIL_ADDRESS", "deidentificationType": "VAULT_TOKEN", "destination": "table1.email_address_entity" },
        { "entityType": "ALL", "deidentificationType": "ENTITY_UNIQUE_COUNTER" }
      ],
      "returnEntities": "EXCLUDE_SENSITIVE_DATA"
    }
  }'
```

To create from a file, use `-d @config.json` with one of the [example configurations](#example-configurations).

**Response**:

```json
{
  "configurationId": "j0c25c40cb214b04961c619f60b24c8d"
}
```

Save the returned `configurationId` (for example `export CONFIGURATION_ID=j0c25c40cb214b04961c619f60b24c8d`).

**Request Body**: a `DetectConfigV2` object. `vaultId`* is required. See the [configuration reference](#configuration-reference-detectconfigv2).

**Validation at create time**: Skyflow validates the configuration against the vault and returns a descriptive `400` if anything is wrong, for example a `destination` table or column that doesn't exist, a column without tokenization, a destination table with required columns, a Flow Vault name with the wrong case, a token group that doesn't exist, an invalid regex, or invalid `media` options. Fix the setting and create again.

**Unknown fields are silently dropped** by the Management API (a misspelled field such as `fileMappings` doesn't error). The bundled `management.openapi.json` lists a `fileMappings` property on the configuration schema; it's ignored by the service, so always use `fileMapping`. After creating, read the configuration back with [Get](#get-configuration---get-a-detect-configuration) to confirm every setting was saved.

---

## GET CONFIGURATION - Get a Detect configuration

**Endpoint**: `GET /v2/detect/configurations/{configurationId}`
**Operation**: `get-detect-config-v2`

Returns one configuration, including server-filled read-only fields and defaults.

```bash
curl -X GET "$MANAGEMENT_URL/v2/detect/configurations/$CONFIGURATION_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

**Response** (abridged):

```json
{
  "config": {
    "ID": "j0c25c40cb214b04961c619f60b24c8d",
    "name": "support-chat-pii",
    "description": "Restorable names and emails; one-way counters for everything else",
    "vaultId": "f4b3a2c1d0e9f8a7b6c5d4e3f2a1b0c9",
    "vaultType": "PRIVACYDB",
    "detect": {
      "entities": [
        { "entityType": "NAME", "deidentificationType": "VAULT_TOKEN", "destination": "table1.name_entity", "includePrefix": "YES", "prefixOverride": "" },
        { "entityType": "EMAIL_ADDRESS", "deidentificationType": "VAULT_TOKEN", "destination": "table1.email_address_entity", "includePrefix": "YES", "prefixOverride": "" },
        { "entityType": "ALL", "deidentificationType": "ENTITY_UNIQUE_COUNTER", "destination": "", "includePrefix": "YES", "prefixOverride": "" }
      ],
      "objectEntities": [],
      "restrict": [],
      "skip": [],
      "customTypes": [],
      "returnEntities": "EXCLUDE_SENSITIVE_DATA"
    }
  }
}
```

**Parameters**:

- `configurationId`* (path): The ID returned by Create.

Read-only fields in responses: `ID` (the configuration ID), `namespace`, and `vaultType` (`PRIVACYDB` for a Skyflow vault, `FLOWDB` for a Flow Vault with a schema, `FLOWDB_SCHEMALESS` for a schemaless Flow Vault). Don't send them in Create or Update.

---

## GET LIST CONFIGURATIONS - List configurations for a vault

**Endpoint**: `GET /v2/detect/configurations/vaults/{vaultId}`
**Operation**: `list-detect-configs-v2`

Lists the configurations bound to a vault, one page at a time.

```bash
curl -X GET "$MANAGEMENT_URL/v2/detect/configurations/vaults/$VAULT_ID?page=1&limit=25" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

**Response** (abridged):

```json
{
  "configurations": [
    {
      "ID": "j0c25c40cb214b04961c619f60b24c8d",
      "name": "support-chat-pii",
      "vaultId": "f4b3a2c1d0e9f8a7b6c5d4e3f2a1b0c9",
      "vaultType": "PRIVACYDB"
    }
  ]
}
```

**Parameters**:

- `vaultId`* (path): Vault ID.
- `page` (query): Page number, starting at 1. Default `1`.
- `limit` (query): Page size. Default `25`, maximum `25`; larger values return `400`. Fetch the next page until a page returns fewer than `limit` items.

---

## PUT UPDATE CONFIGURATION - Replace a Detect configuration

**Endpoint**: `PUT /v2/detect/configurations/{configurationId}`
**Operation**: `update-detect-config-v2`

Replaces the whole configuration. **Fields you omit are reset to their defaults**, so send the complete object every time: Get it, change it, and PUT it back without the read-only fields. `vaultId` must match the configuration's existing vault.

```bash
curl -X PUT "$MANAGEMENT_URL/v2/detect/configurations/$CONFIGURATION_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "support-chat-pii",
    "description": "Restorable names, emails, and phone numbers",
    "vaultId": "'"$VAULT_ID"'",
    "detect": {
      "entities": [
        { "entityType": "NAME", "deidentificationType": "VAULT_TOKEN", "destination": "table1.name_entity" },
        { "entityType": "EMAIL_ADDRESS", "deidentificationType": "VAULT_TOKEN", "destination": "table1.email_address_entity" },
        { "entityType": "PHONE_NUMBER", "deidentificationType": "VAULT_TOKEN", "destination": "table1.phone_number_entity" },
        { "entityType": "ALL", "deidentificationType": "ENTITY_UNIQUE_COUNTER" }
      ],
      "returnEntities": "EXCLUDE_SENSITIVE_DATA"
    }
  }'
```

**Response**: `{"config": { ... }}` with the updated configuration, in the same shape as Get.

**Parameters**:

- `configurationId`* (path): The configuration to replace.
- Request body: the complete `DetectConfigV2` (`vaultId`* required and unchanged).

---

## DELETE CONFIGURATION - Delete a Detect configuration

**Endpoint**: `DELETE /v2/detect/configurations/{configurationId}`
**Operation**: `delete-detect-config-v2`

Deletes a configuration. Requests, triggers, or pipelines that still reference its ID will fail afterward.

```bash
curl -X DELETE "$MANAGEMENT_URL/v2/detect/configurations/$CONFIGURATION_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

**Response**:

```json
{
  "configurationId": "j0c25c40cb214b04961c619f60b24c8d"
}
```

**Parameters**:

- `configurationId`* (path): The configuration to delete.

---

## Configuration reference (`DetectConfigV2`)

### Top level

| Field | Type | Notes |
|---|---|---|
| `vaultId`* | string | Vault the configuration belongs to. Vault tokens are written here, and Detect requests run against it. |
| `name` | string | Human-readable name. |
| `description` | string | Free text. |
| `detect` | object | What to detect and how to replace it. Always include it. See [detect](#detect). |
| `fileMapping` | array | Vault file-column locations for `SKYFLOW_ID` input and Triggers. Only the first entry is used. See [fileMapping](#filemapping). |
| `media` | object | Audio, PDF, and image options. See [media](#media). |
| `ID`, `namespace`, `vaultType` | | Read-only; returned by Get. |

### `detect`

| Field | Type | Default | Notes |
|---|---|---|---|
| `entities[]` | array | `[{"entityType": "ALL", "deidentificationType": "ENTITY_UNIQUE_COUNTER"}]` | Which entity types to detect and how to replace each. Only listed types are detected; an `ALL` entry applies to every type not listed explicitly. |
| `objectEntities[]` | array | none (all off) | Visual objects to redact in images, PDFs, and Office documents. |
| `restrict[]` | string array | `[]` | Regexes; a detected entity whose **full value** matches is replaced with `[RESTRICTED]`. Not applied to vault tokens. |
| `skip[]` | string array | `[]` | Regexes; a detected entity whose **full value** matches is left in plain text (see the note below). `skip` wins over `restrict`. Test patterns on your own data. |
| `customTypes[]` | array | `[]` | Your own labels defined by regexes. |
| `returnEntities` | enum | `EXCLUDE_SENSITIVE_DATA` | `EXCLUDE_SENSITIVE_DATA`: entity metadata without the original `value`. `ALL`: metadata and `value`. `NONE`: no entities in responses or entity output files. |

`restrict` and `skip` are plain arrays of regex strings, for example `"skip": ["Acme Corp", "Skyflow.*"]`. Empty strings and invalid regexes return `400`. Patterns never match across entity boundaries, and a pattern must match the whole entity to affect it: `skip: ["John"]` doesn't keep `John Doe` in plain text, `skip: ["John.*"]` does.

#### `detect.entities[]` entry

| Field | Type | Default | Notes |
|---|---|---|---|
| `entityType` | enum | `ALL` | An entity type (see [entity-types.md](../deidentify-sensitive-data/entity-types.md)) or `ALL`. `NONE` is rejected. |
| `deidentificationType` | enum | `ENTITY_UNIQUE_COUNTER` | `ENTITY_UNIQUE_COUNTER` (`[NAME_1]`), `ENTITY_ONLY` (`[NAME]`), `MASK` (each character replaced, same length), `VAULT_TOKEN` (stored in the vault, returns `[NAME_<token>]`). |
| `destination` | string | | **Required with `VAULT_TOKEN`, forbidden otherwise.** `table.column` for a Skyflow vault or a Flow Vault with a schema; a token group name for a schemaless Flow Vault. |
| `transformation.shiftDates` | object | | `{"minDays": n, "maxDays": m}`. Only for `DATE`, `DATE_INTERVAL`, `DOB`, `DATE_OF_DEATH`. Both values must be positive: `minDays` ≥ 1 and `maxDays` ≥ `minDays`. Each date shifts by a random number of days in that range. |
| `includePrefix` | enum | `YES` | `YES` keeps the label in the token (`[NAME_yAn5jzJ]`). `NO` returns the raw vault token, which **can't be re-identified**; allowed only with `VAULT_TOKEN`. |
| `prefixOverride` | string | | Replaces the label in the token, for example `PATIENT` → `[PATIENT_yAn5jzJ]`. Letters, digits, and underscores only. Not allowed with `includePrefix: NO`. |

**`VAULT_TOKEN` rules**

- The destination column must exist and have tokenization enabled (a token policy on a Skyflow vault column, a token group on a Flow Vault column). The Detect vault template creates one tokenized `<entity>_entity` column per entity type; [create-vault](../create-vault/vault-samples/detect.json) has a sample (`table1.name_entity`, `table1.ssn_entity`, ...).
- Each detected value is inserted as its own record that fills only its column, so the destination table must not have required (not-null) columns. Use a dedicated entities table.
- Flow Vault table, column, and token group names are case-sensitive.
- Vault tokens are produced only for strings and `txt`, `json`, `csv`, `xml`, `jsonl`, `docx`, `xlsx`, `pptx`, and `eml` files. In other formats (PDF, images, audio, legacy Office), those entities are redacted without vault tokens. For `eml`, headers and body get vault tokens and each attachment follows its own format's rules.
- Re-identifying the tokens needs the Detokenization permission on the destination columns (or Vault Owner).

**Date shifting** applies to strings and to `txt`, `json`, `jsonl`, `csv`, `xml`, `docx`, `xlsx`, `pptx`, `eml`, and audio transcripts. It isn't applied to PDFs or images.

#### `detect.objectEntities[]` entry

| Field | Values | Default |
|---|---|---|
| `entityType` | `FACE`, `LICENSE_PLATE`, `LOGO`, `SIGNATURE`, `ALL` | `ALL` |
| `deidentificationType` | `REDACT`, `UNREDACT` | `UNREDACT` |

Object entities are off unless an entry sets `REDACT`. They apply to images, PDFs, and embedded images in Office files; logo redaction in documents is supported for DOCX and PPTX.

#### `detect.customTypes[]` entry

| Field | Notes |
|---|---|
| `label`* | Your entity name, used as the token prefix (`[EMPLOYEE_ID_1]`). No spaces, tabs, or newlines. Must not equal a built-in entity name (case-insensitive), so `NAME` or `ssn` are rejected. |
| `match[]`* | One or more non-empty regexes. A pattern must match a whole detected value to apply. |
| `deidentificationType` | Same values as entities; default `ENTITY_UNIQUE_COUNTER`. |
| `destination` | Required with `VAULT_TOKEN`, forbidden otherwise. |
| `includePrefix`, `prefixOverride` | Same rules as entities. |

### `fileMapping`

Used when the input file lives in a vault file column (`dataSource: SKYFLOW_ID`, and Triggers). Only `fileMapping[0]` is read. `SKYFLOW_ID` input isn't supported on Flow Vault.

| Field | Notes |
|---|---|
| `source`* | File column holding the original, `table.column`. |
| `destination`* | File column that receives the de-identified file, `table.column`. |
| `outputFileNameSuffix` | Appended to the output file name, for example `_redacted` turns `invoice.pdf` into `invoice_redacted.pdf`. |
| `entitiesDestination` | File column for the entities JSON, `table.column`. Must be in the **same table as `source`** and a different column from the others. If unset, entities aren't stored in the vault. |
| `objectEntitiesDestination` | File column for the object entities JSON; same rules as `entitiesDestination`. |

Example configuration for a vault file column (`documents` table with file columns `original_file`, `redacted_file`, `entities_json`):

```json
{
  "name": "documents-file-column",
  "description": "De-identify files uploaded to documents.original_file",
  "vaultId": "f4b3a2c1d0e9f8a7b6c5d4e3f2a1b0c9",
  "detect": {
    "entities": [
      { "entityType": "ALL", "deidentificationType": "ENTITY_UNIQUE_COUNTER" }
    ],
    "returnEntities": "EXCLUDE_SENSITIVE_DATA"
  },
  "fileMapping": [
    {
      "source": "documents.original_file",
      "destination": "documents.redacted_file",
      "outputFileNameSuffix": "_redacted",
      "entitiesDestination": "documents.entities_json"
    }
  ]
}
```

### `media`

| Path | Fields (default) | Rules |
|---|---|---|
| `media.audio` | `outputProcessedAudio` (`true`), `outputTranscription` (`NONE`), `bleep` | **One or the other**: `outputProcessedAudio: true` with any `outputTranscription` other than `NONE` returns `400`. For a transcript, set `outputProcessedAudio: false`. `outputTranscription`: `NONE`, `TRANSCRIPTION`, `MEDICAL_TRANSCRIPTION`, `DIARIZED_TRANSCRIPTION`, `MEDICAL_DIARIZED_TRANSCRIPTION`. |
| `media.audio.bleep` | `startPadding` (`0.5` s, 0–20), `stopPadding` (`0.2` s, 0–20), `frequency` (`600` Hz, 20–20000), `gain` (`-3`, minimum -60) | Applies to processed (bleeped) audio. |
| `media.document.pdf` | `processingMode` (`TEXT_LAYER`), `density` (`200`, max 1000), `maxResolution` (`3000`, 72–3000) | `TEXT_LAYER` replaces entities in the PDF's text layer with tokens; fast, for PDFs with selectable text. `OCR` rasterizes pages and covers entities with boxes; for scanned PDFs, output can be much larger. `density` and `maxResolution` apply only to `OCR`. |
| `media.image` | `outputProcessedImage` (`true`), `outputOcrText` (`false`), `maskingMethod` (`BLACKBOX`) | `maskingMethod`: `BLACKBOX` or `BLUR`. `outputOcrText: true` adds de-identified OCR text (`REDACTED_TEXT`). |

**Defaults apply only when a whole sub-object is omitted.** If you include `media.audio`, `media.audio.bleep`, `media.document.pdf`, or `media.image`, set every field in it explicitly:

- `media.image` without `maskingMethod` → `400`.
- `media.document.pdf` without `processingMode` → `400`.
- `media.audio` without `outputProcessedAudio` → treated as `false` (no bleeped audio).
- `media.audio.bleep` with some fields missing → missing fields become `0`.

Omit `media` entirely (or a sub-object you don't need) to get the defaults in the table.

---

## Example configurations

Each example below is a complete Create body that passes validation, assuming its destination columns exist as described. Replace `vaultId` (and table names) with yours, save to a file, and create it:

```bash
curl -X POST "$MANAGEMENT_URL/v2/detect/configurations" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d @config.json
```

### 1. LLM prompts and chat text (one-way counters)

Detects everything, replaces it with consistent counters the model can reason about (`[NAME_1]` is the same person throughout one request), keeps your company name in plain text, and adds a custom employee ID type. Nothing is stored in the vault, so the output can't be re-identified. For restorable prompts, use example 2's `VAULT_TOKEN` pattern on the entities you need back.

```json
{
  "name": "llm-prompt-counters",
  "description": "One-way de-identification of prompts before LLM inference",
  "vaultId": "f4b3a2c1d0e9f8a7b6c5d4e3f2a1b0c9",
  "detect": {
    "entities": [
      { "entityType": "ALL", "deidentificationType": "ENTITY_UNIQUE_COUNTER" },
      { "entityType": "CREDIT_CARD", "deidentificationType": "ENTITY_ONLY" },
      { "entityType": "CVV", "deidentificationType": "ENTITY_ONLY" }
    ],
    "skip": ["Acme Corp"],
    "customTypes": [
      { "label": "EMPLOYEE_ID", "match": ["EMP-[0-9]{6}"] }
    ],
    "returnEntities": "NONE"
  }
}
```

### 2. PII and PCI in documents (restorable vault tokens)

Stores names, SSNs, emails, phone numbers, card numbers, and bank accounts in the Detect template's tokenized columns and returns vault tokens that can be re-identified later. CVVs are replaced without being stored. Dates of birth are shifted. Works for strings and `txt`, `json`, `jsonl`, `csv`, `xml`, `docx`, `xlsx`, `pptx`, and `eml` files.

```json
{
  "name": "pii-pci-documents-vault-tokens",
  "description": "Vault tokens for restorable PII and PCI; counters for everything else",
  "vaultId": "f4b3a2c1d0e9f8a7b6c5d4e3f2a1b0c9",
  "detect": {
    "entities": [
      { "entityType": "NAME", "deidentificationType": "VAULT_TOKEN", "destination": "table1.name_entity" },
      { "entityType": "SSN", "deidentificationType": "VAULT_TOKEN", "destination": "table1.ssn_entity" },
      { "entityType": "EMAIL_ADDRESS", "deidentificationType": "VAULT_TOKEN", "destination": "table1.email_address_entity" },
      { "entityType": "PHONE_NUMBER", "deidentificationType": "VAULT_TOKEN", "destination": "table1.phone_number_entity" },
      { "entityType": "CREDIT_CARD", "deidentificationType": "VAULT_TOKEN", "destination": "table1.credit_card_entity" },
      { "entityType": "BANK_ACCOUNT", "deidentificationType": "VAULT_TOKEN", "destination": "table1.bank_account_entity" },
      { "entityType": "CVV", "deidentificationType": "ENTITY_ONLY" },
      {
        "entityType": "DOB",
        "deidentificationType": "ENTITY_UNIQUE_COUNTER",
        "transformation": { "shiftDates": { "minDays": 5, "maxDays": 30 } }
      },
      { "entityType": "ALL", "deidentificationType": "ENTITY_UNIQUE_COUNTER" }
    ],
    "returnEntities": "EXCLUDE_SENSITIVE_DATA"
  }
}
```

`table1` is the table created by the Detect vault template; use your own table name. Re-identify the output with [Re-identify string](detect-api.md#post-reidentify-string---restore-vault-tokens-in-text) or [Re-identify file](detect-api.md#post-reidentify-file---restore-vault-tokens-in-a-file).

### 3. Call recordings to a diarized transcript

Produces a de-identified, speaker-labeled transcript instead of bleeped audio. For clinical conversations, use `MEDICAL_DIARIZED_TRANSCRIPTION`.

```json
{
  "name": "call-recordings-diarized-transcript",
  "description": "Diarized transcript only, PII replaced with counters",
  "vaultId": "f4b3a2c1d0e9f8a7b6c5d4e3f2a1b0c9",
  "detect": {
    "entities": [
      { "entityType": "NAME", "deidentificationType": "ENTITY_UNIQUE_COUNTER" },
      { "entityType": "PHONE_NUMBER", "deidentificationType": "ENTITY_UNIQUE_COUNTER" },
      { "entityType": "EMAIL_ADDRESS", "deidentificationType": "ENTITY_UNIQUE_COUNTER" },
      { "entityType": "SSN", "deidentificationType": "ENTITY_ONLY" },
      { "entityType": "CREDIT_CARD", "deidentificationType": "ENTITY_ONLY" },
      { "entityType": "LOCATION_ADDRESS", "deidentificationType": "ENTITY_UNIQUE_COUNTER" },
      { "entityType": "DOB", "deidentificationType": "ENTITY_ONLY" }
    ],
    "returnEntities": "EXCLUDE_SENSITIVE_DATA"
  },
  "media": {
    "audio": {
      "outputProcessedAudio": false,
      "outputTranscription": "DIARIZED_TRANSCRIPTION"
    }
  }
}
```

The run returns a `REDACTED_DEEPGRAM_TRANSCRIPTION_DIARIZE_JSON` output (speaker-labeled transcript) and `ENTITIES`. To get bleeped audio instead, make a separate configuration with `"outputProcessedAudio": true`, `"outputTranscription": "NONE"`, and a complete `bleep` object.

### 4. Scanned PDFs and images (OCR, blur, object redaction)

Redacts text found by OCR in scanned PDFs, blurs entities in images, and redacts faces, signatures, and license plates.

```json
{
  "name": "scanned-docs-and-images",
  "description": "OCR for scanned PDFs, blur for images, redact faces and signatures",
  "vaultId": "f4b3a2c1d0e9f8a7b6c5d4e3f2a1b0c9",
  "detect": {
    "entities": [
      { "entityType": "ALL", "deidentificationType": "ENTITY_UNIQUE_COUNTER" }
    ],
    "objectEntities": [
      { "entityType": "FACE", "deidentificationType": "REDACT" },
      { "entityType": "SIGNATURE", "deidentificationType": "REDACT" },
      { "entityType": "LICENSE_PLATE", "deidentificationType": "REDACT" }
    ],
    "returnEntities": "EXCLUDE_SENSITIVE_DATA"
  },
  "media": {
    "document": {
      "pdf": {
        "processingMode": "OCR",
        "density": 300,
        "maxResolution": 3000
      }
    },
    "image": {
      "outputProcessedImage": true,
      "outputOcrText": false,
      "maskingMethod": "BLUR"
    }
  }
}
```

For PDFs with selectable text, `TEXT_LAYER` is faster and keeps the file small. Runs return `REDACTED_FILE`, `ENTITIES`, and, when objects are found, `OBJECT_ENTITIES`.

---

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `400` mentioning `Destination` | `destination` missing on a `VAULT_TOKEN` entry, or set on a non-`VAULT_TOKEN` entry. |
| `400` "Table ... is missing" / "Column ... is missing" | Wrong `table.column`. Flow Vault names are case-sensitive; schemaless Flow Vault expects a token group name. |
| `400` "tokenization is not enabled" / "no token group" | Enable a token policy (Skyflow vault) or add a token group (Flow Vault) on the destination column. |
| `400` "has the required attribute" | The destination table has a required column. Use a table without required columns. |
| `400` "output_transcription is not allowed with output_processed_audio" | Set `outputProcessedAudio: false` when requesting a transcript. |
| `400` "invalid masking method" / "invalid processing mode" | A partial `media.image` or `media.document.pdf`; set `maskingMethod` or `processingMode`. |
| `400` "Shift Min days ... must be greater than 0" | Use positive `minDays`/`maxDays`, on date entity types only. |
| `400` "collides with a built-in entity name" | Rename the custom type label. |
| `400` on List with `limit` above 25 | Use `limit` ≤ 25 and page with `page`. |
| A setting didn't take effect | The Management API drops unknown fields. Check spelling (`fileMapping`, not `fileMappings`; `restrict` is an array, not `{"pattern": [...]}`) and read the configuration back with Get. |

## Related documentation

- [detect-api.md](detect-api.md): Detect endpoints that use these configurations
- [deidentify-sensitive-data](../deidentify-sensitive-data/SKILL.md): choosing entities, de-identification types, and patterns
- [Configurations guide](https://docs.skyflow.com/docs/de-identification/configurations)
- [File formats and tokenization](https://docs.skyflow.com/docs/de-identification/capabilities/file-formats)
- [Management API reference](https://docs.skyflow.com/api/management)
