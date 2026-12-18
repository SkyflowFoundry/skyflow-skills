# Use Case Patterns

This guide provides pre-built implementation patterns for common Skyflow use cases. Use these patterns as starting points and customize based on your specific requirements.

## Payment Processing (PCI)

### Overview

| Aspect | Details |
|--------|---------|
| **Primary Compliance** | PCI-DSS |
| **Data Types** | Card numbers, CVV, expiration dates |
| **Typical Timeline** | 4-6 weeks |
| **Key Features** | Tokenization, transient CVV storage, format-preserving tokens |

### Recommended Schema

```json
{
  "name": "payments_vault",
  "vaultSchema": {
    "schemas": [
      {
        "name": "cards",
        "fields": [
          {
            "name": "card_number",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.data_type", "values": ["skyflow.CardNumber"]},
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_FPT"]},
              {"name": "skyflow.options.format_preserving_regex", "values": ["^[0-9]{12}([0-9]{4})$"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["MASK"]},
              {"name": "skyflow.options.find_pattern", "values": ["^([0-9]{4})[0-9]{8}([0-9]{4})$"]},
              {"name": "skyflow.options.replace_pattern", "values": ["${1} **** **** ${2}"]},
              {"name": "skyflow.options.personal_information_type", "values": ["PCI"]}
            ]
          },
          {
            "name": "cvv",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.data_type", "values": ["skyflow.CVV"]},
              {"name": "skyflow.options.default_token_policy", "values": ["NON_DETERMINISTIC_TRANSIENT_UUID"]},
              {"name": "skyflow.options.ttl", "values": ["15"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["REDACT"]},
              {"name": "skyflow.options.personal_information_type", "values": ["PCI"]}
            ]
          },
          {
            "name": "expiry_month",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["PLAIN_TEXT"]}
            ]
          },
          {
            "name": "expiry_year",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["PLAIN_TEXT"]}
            ]
          },
          {
            "name": "cardholder_name",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["REDACT"]},
              {"name": "skyflow.options.personal_information_type", "values": ["PII"]}
            ]
          }
        ]
      },
      {
        "name": "transactions",
        "fields": [
          {
            "name": "card_skyflow_id",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]}
            ]
          },
          {
            "name": "amount",
            "datatype": "DT_FLOAT32",
            "tags": [
              {"name": "skyflow.options.operation", "values": ["AGGREGATION"]}
            ]
          },
          {
            "name": "status",
            "datatype": "DT_STRING"
          }
        ]
      }
    ]
  }
}
```

### Integration Pattern

```
User Browser                  Your Backend                    Skyflow                    Payment Processor
    │                              │                             │                              │
    │ 1. Enter card details        │                             │                              │
    │ (via Skyflow Elements)       │                             │                              │
    │─────────────────────────────>│                             │                              │
    │                              │                             │                              │
    │                              │ 2. Collect & tokenize       │                              │
    │                              │─────────────────────────────>│                              │
    │                              │                             │                              │
    │                              │ 3. Return tokens            │                              │
    │                              │<─────────────────────────────│                              │
    │                              │                             │                              │
    │ 4. Return tokens             │                             │                              │
    │<─────────────────────────────│                             │                              │
    │                              │                             │                              │
    │ 5. Submit payment            │                             │                              │
    │─────────────────────────────>│                             │                              │
    │                              │                             │                              │
    │                              │ 6. Process via Connection   │                              │
    │                              │─────────────────────────────>│                              │
    │                              │                             │ 7. Detokenize & forward      │
    │                              │                             │─────────────────────────────>│
    │                              │                             │                              │
```

### PCI Compliance Checklist

- [ ] Card data never touches your servers (use Skyflow Elements)
- [ ] CVV stored transiently (15-minute TTL max)
- [ ] Card numbers tokenized with format-preserving tokens
- [ ] Access to plain card numbers strictly limited
- [ ] Audit logging enabled for all card access
- [ ] Annual PCI assessment scheduled

### Access Control Matrix

| Role | Cards Table | Transactions Table | Detokenize |
|------|-------------|-------------------|------------|
| Frontend (collection) | Insert | - | No |
| Backend (processing) | Read (masked) | Insert, Read | Via Connection only |
| Support | Read (masked) | Read | Last 4 only |
| Admin | Full | Full | Yes (audited) |

---

## Healthcare (HIPAA/PHI)

### Overview

| Aspect | Details |
|--------|---------|
| **Primary Compliance** | HIPAA |
| **Data Types** | Medical records, SSN, insurance info |
| **Typical Timeline** | 6-8 weeks |
| **Key Features** | Audit logging, strict access controls, data retention |

### Recommended Schema

```json
{
  "name": "healthcare_vault",
  "vaultSchema": {
    "schemas": [
      {
        "name": "patients",
        "fields": [
          {
            "name": "first_name",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["REDACT"]},
              {"name": "skyflow.options.personal_information_type", "values": ["PHI"]},
              {"name": "skyflow.options.privacy_law", "values": ["HIPAA"]}
            ]
          },
          {
            "name": "last_name",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["REDACT"]},
              {"name": "skyflow.options.personal_information_type", "values": ["PHI"]},
              {"name": "skyflow.options.privacy_law", "values": ["HIPAA"]}
            ]
          },
          {
            "name": "date_of_birth",
            "datatype": "DT_DATE",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["REDACT"]},
              {"name": "skyflow.options.personal_information_type", "values": ["PHI"]},
              {"name": "skyflow.options.privacy_law", "values": ["HIPAA"]}
            ]
          },
          {
            "name": "ssn",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.data_type", "values": ["skyflow.SSN"]},
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_FPT"]},
              {"name": "skyflow.options.format_preserving_regex", "values": ["^[0-9]{3}-[0-9]{2}-([0-9]{4})$"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["MASK"]},
              {"name": "skyflow.options.find_pattern", "values": ["^([0-9]{3})-([0-9]{2})-([0-9]{4})$"]},
              {"name": "skyflow.options.replace_pattern", "values": ["XXX-XX-${3}"]},
              {"name": "skyflow.options.sensitivity", "values": ["HIGH"]},
              {"name": "skyflow.options.personal_information_type", "values": ["PHI", "PII"]},
              {"name": "skyflow.options.privacy_law", "values": ["HIPAA"]}
            ]
          },
          {
            "name": "medical_record_number",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.configuration_tags", "values": ["UNIQUE"]},
              {"name": "skyflow.options.operation", "values": ["EXACT_MATCH"]}
            ]
          }
        ]
      },
      {
        "name": "medical_records",
        "fields": [
          {
            "name": "patient_skyflow_id",
            "datatype": "DT_STRING"
          },
          {
            "name": "diagnosis",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["REDACT"]},
              {"name": "skyflow.options.personal_information_type", "values": ["PHI"]},
              {"name": "skyflow.options.privacy_law", "values": ["HIPAA"]}
            ]
          },
          {
            "name": "treatment_notes",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["REDACT"]},
              {"name": "skyflow.options.personal_information_type", "values": ["PHI"]},
              {"name": "skyflow.options.privacy_law", "values": ["HIPAA"]}
            ]
          },
          {
            "name": "provider_id",
            "datatype": "DT_STRING"
          },
          {
            "name": "visit_date",
            "datatype": "DT_DATETIME"
          }
        ]
      }
    ]
  }
}
```

### HIPAA Compliance Checklist

- [ ] All PHI fields tagged with HIPAA compliance
- [ ] Audit logging enabled for all data access
- [ ] Role-based access control implemented
- [ ] Minimum necessary access principle applied
- [ ] Business Associate Agreement (BAA) with Skyflow
- [ ] Data retention policies configured
- [ ] Breach notification procedures documented

### Access Control Matrix

| Role | Patients | Medical Records | Detokenize |
|------|----------|-----------------|------------|
| Physician | Read (plain text) | Read, Insert (plain text) | Yes (own patients) |
| Nurse | Read (masked) | Read (masked) | Limited fields |
| Admin Staff | Read (masked) | - | No |
| Billing | Limited fields | Limited fields | Insurance only |
| Auditor | Metadata only | Metadata only | No |

---

## Identity & KYC

### Overview

| Aspect | Details |
|--------|---------|
| **Primary Compliance** | KYC/AML regulations |
| **Data Types** | Government IDs, addresses, documents |
| **Typical Timeline** | 4-6 weeks |
| **Key Features** | Document storage, verification workflows |

### Recommended Schema

```json
{
  "name": "identity_vault",
  "vaultSchema": {
    "schemas": [
      {
        "name": "persons",
        "fields": [
          {
            "name": "full_name",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["REDACT"]},
              {"name": "skyflow.options.personal_information_type", "values": ["PII"]}
            ]
          },
          {
            "name": "email",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["MASK"]},
              {"name": "skyflow.options.find_pattern", "values": ["^(.{2})(.*)(@.*)$"]},
              {"name": "skyflow.options.replace_pattern", "values": ["${1}***${3}"]},
              {"name": "skyflow.options.configuration_tags", "values": ["UNIQUE"]},
              {"name": "skyflow.options.operation", "values": ["EXACT_MATCH"]}
            ]
          },
          {
            "name": "phone",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["MASK"]},
              {"name": "skyflow.options.find_pattern", "values": ["^(.*)([0-9]{4})$"]},
              {"name": "skyflow.options.replace_pattern", "values": ["***-***-${2}"]}
            ]
          },
          {
            "name": "date_of_birth",
            "datatype": "DT_DATE",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["REDACT"]}
            ]
          }
        ]
      },
      {
        "name": "identifiers",
        "fields": [
          {
            "name": "person_skyflow_id",
            "datatype": "DT_STRING"
          },
          {
            "name": "id_type",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.validation.predefinedvalues", "values": ["PASSPORT", "DRIVERS_LICENSE", "SSN", "NATIONAL_ID"]}
            ]
          },
          {
            "name": "id_number",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["MASK"]},
              {"name": "skyflow.options.find_pattern", "values": ["^(.*)(.{4})$"]},
              {"name": "skyflow.options.replace_pattern", "values": ["****${2}"]},
              {"name": "skyflow.options.sensitivity", "values": ["HIGH"]}
            ]
          },
          {
            "name": "expiry_date",
            "datatype": "DT_DATE"
          },
          {
            "name": "verification_status",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.validation.predefinedvalues", "values": ["PENDING", "VERIFIED", "REJECTED", "EXPIRED"]}
            ]
          }
        ]
      },
      {
        "name": "documents",
        "fields": [
          {
            "name": "person_skyflow_id",
            "datatype": "DT_STRING"
          },
          {
            "name": "document_type",
            "datatype": "DT_STRING"
          },
          {
            "name": "document_file",
            "datatype": "DT_FILE",
            "tags": [
              {"name": "skyflow.options.default_dlp_policy", "values": ["REDACT"]}
            ]
          },
          {
            "name": "uploaded_at",
            "datatype": "DT_DATETIME"
          }
        ]
      }
    ]
  }
}
```

### KYC Workflow

```
1. User Onboarding
   └─> Collect identity info via Skyflow Elements
       └─> Store tokenized, return tokens

2. Document Upload
   └─> Upload ID documents to Skyflow (DT_FILE)
       └─> Store securely, return document token

3. Verification
   └─> Send to verification service via Connection
       └─> Skyflow detokenizes and forwards
       └─> Receive verification result

4. Ongoing Access
   └─> Display masked data to support
   └─> Full access only for compliance team
```

---

## AI/LLM Data Protection

### Overview

| Aspect | Details |
|--------|---------|
| **Primary Use** | Protect PII in LLM prompts, responses, and agent workflows |
| **Data Types** | Any text containing PII, PHI, or PCI |
| **Typical Timeline** | 3-4 weeks |
| **Key Features** | Detect v2 de-identification with a stored configuration, vault tokens for restorable values, re-identification, guardrails |

For the full workflow (entity selection, configuration examples, files and audio), use the [deidentify-sensitive-data](../deidentify-sensitive-data/SKILL.md) skill. Endpoint reference: [detect-api.md](../call-rest-apis/detect-api.md).

### Integration Pattern

```
User Input                 Your Application                  Skyflow Detect ($VAULT_URL)         LLM Provider
    │                             │                                     │                              │
    │ "I'm John Doe, SSN          │                                     │                              │
    │  123-45-6789"               │                                     │                              │
    │────────────────────────────>│                                     │                              │
    │                             │ 0. (optional) POST /v2/detect/guardrails                           │
    │                             │────────────────────────────────────>│                              │
    │                             │    validation: PASSED               │                              │
    │                             │<────────────────────────────────────│                              │
    │                             │ 1. POST /v2/detect/deidentify/string│                              │
    │                             │    { text, configurationId }        │                              │
    │                             │────────────────────────────────────>│                              │
    │                             │ 2. processedText:                   │                              │
    │                             │   "I'm [NAME_DiUMseb], SSN [SSN]"   │                              │
    │                             │<────────────────────────────────────│                              │
    │                             │ 3. Send processedText               │                              │
    │                             │───────────────────────────────────────────────────────────────────>│
    │                             │ 4. "Hello [NAME_DiUMseb], ..."      │                              │
    │                             │<───────────────────────────────────────────────────────────────────│
    │                             │ 5. POST /v2/detect/reidentify/string│                              │
    │                             │    { vaultId, text }                │                              │
    │                             │────────────────────────────────────>│                              │
    │                             │ 6. "Hello John Doe, ..."            │                              │
    │                             │<────────────────────────────────────│                              │
    │ Response (SSN never restored│                                     │                              │
    │  or sent to the LLM)        │                                     │                              │
    │<────────────────────────────│                                     │                              │
```

Only `VAULT_TOKEN` output (for example `[NAME_DiUMseb]`) can be re-identified. Use it for every entity you need to restore in the answer, and one-way types (`ENTITY_ONLY`, `ENTITY_UNIQUE_COUNTER`, `MASK`) for everything else. Counter tokens like `[SSN_1]` can't be restored.

### Detect API Usage

**One-time setup: create a stored configuration** (Management API). `table1.*_entity` are the tokenized columns created by the Detect vault template; use your own `table.column` names otherwise.

```bash
curl -X POST "$MANAGEMENT_URL/v2/detect/configurations" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "llm-prompt-protection",
    "vaultId": "'"$VAULT_ID"'",
    "detect": {
      "entities": [
        { "entityType": "NAME", "deidentificationType": "VAULT_TOKEN", "destination": "table1.name_entity" },
        { "entityType": "EMAIL_ADDRESS", "deidentificationType": "VAULT_TOKEN", "destination": "table1.email_address_entity" },
        { "entityType": "PHONE_NUMBER", "deidentificationType": "VAULT_TOKEN", "destination": "table1.phone_number_entity" },
        { "entityType": "LOCATION_ADDRESS", "deidentificationType": "VAULT_TOKEN", "destination": "table1.location_address_entity" },
        { "entityType": "SSN", "deidentificationType": "ENTITY_ONLY" },
        { "entityType": "CREDIT_CARD", "deidentificationType": "ENTITY_ONLY" },
        { "entityType": "DOB", "deidentificationType": "ENTITY_ONLY" }
      ],
      "returnEntities": "NONE"
    }
  }'
# → {"configurationId": "..."}; store it as DETECT_CONFIGURATION_ID
```

**Guard, de-identify, call the LLM, re-identify (Node.js 18+):**

```javascript
const VAULT_URL = process.env.VAULT_URL; // e.g. https://abc123.vault.skyflowapis.com
const VAULT_ID = process.env.VAULT_ID;
const CONFIGURATION_ID = process.env.DETECT_CONFIGURATION_ID;

async function detect(path, body, token) {
  const res = await fetch(`${VAULT_URL}${path}`, {
    method: 'POST',
    headers: { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' },
    body: JSON.stringify(body),
  });
  if (!res.ok) throw new Error(`Detect ${path} failed: ${res.status} ${await res.text()}`);
  return res.json();
}

async function protectedCompletion(userInput, serviceToken, callLLM) {
  // 0. Optional: block toxic or off-topic prompts
  const guard = await detect('/v2/detect/guardrails', {
    vaultId: VAULT_ID, text: userInput, checkToxicity: true, denyTopics: ['politics'],
  }, serviceToken);
  if (guard.validation === 'FAILED') return 'Sorry, I can\'t help with that request.';

  // 1. De-identify the prompt with the stored configuration
  const { processedText } = await detect('/v2/detect/deidentify/string', {
    text: userInput, configurationId: CONFIGURATION_ID,
  }, serviceToken);
  // "I'm [NAME_DiUMseb], SSN [SSN]"

  // 2. Send only de-identified text; ask the model to keep tokens verbatim
  const llmResponse = await callLLM(processedText);

  // 3. Restore vault tokens; detokenize permissions decide what the caller sees
  const restored = await detect('/v2/detect/reidentify/string', {
    vaultId: VAULT_ID, text: llmResponse,
  }, serviceToken);
  return restored.processedText;
}
```

To reveal less for some readers, add `redactionLevel` to the re-identify call, for example `[{ "entityName": "EMAIL_ADDRESS", "redactionType": "REDACTED" }]` (Skyflow vault; Flow Vault uses `tokenGroupName` + `redactionPattern`).

### Supported Entity Types

Use exact Detect enum values. Full list and PII/PCI/PHI groups: [entity-types.md](../deidentify-sensitive-data/entity-types.md).

| Entity | Examples | Use Case | Suggested type |
|--------|----------|----------|----------------|
| `NAME` | John Smith | Customer names in prompts | `VAULT_TOKEN` (restore in answers) |
| `EMAIL_ADDRESS` | john@example.com | Contact information | `VAULT_TOKEN` |
| `PHONE_NUMBER` | (555) 123-4567 | Phone numbers | `VAULT_TOKEN` |
| `SSN` | 123-45-6789 | Social security numbers | `ENTITY_ONLY` (never restore) |
| `CREDIT_CARD` | 4111 1111 1111 1111 | Card numbers | `ENTITY_ONLY` |
| `LOCATION_ADDRESS` | 123 Main St, Springfield | Physical addresses | `VAULT_TOKEN` or `ENTITY_UNIQUE_COUNTER` |
| `DOB` | 01/15/1990 | Birthdates | `ENTITY_ONLY`, or shift dates |

### LLM Protection Checklist

- [ ] Detect v2 enabled for the account (a `404 V2 APIs are not Implemented` means it isn't)
- [ ] Stored Detect configuration created; `VAULT_TOKEN` only for entities that must be restored
- [ ] Destination columns tokenized, in a table with no required columns (Detect vault template works)
- [ ] De-identify called on every prompt before any LLM call, with failures blocking the request (fail closed)
- [ ] Guardrails checked on prompts (and optionally on model output)
- [ ] System prompt tells the model to keep bracketed tokens unchanged
- [ ] Re-identification uses scoped credentials and a detokenize policy; `redactionLevel` for partial reveal
- [ ] Only tokens issued for the current conversation are re-identified (allowlist from the de-identify response; strip other token-shaped strings from model output)
- [ ] Logging excludes raw prompts and re-identified responses

---

## Bulk Data De-identification

### Overview

| Aspect | Details |
|--------|---------|
| **Primary Use** | Remove sensitive data from large collections of files: document archives, call recordings, support transcripts, AI training datasets, data shared with partners |
| **Data Types** | PDFs, Office files, images, audio, text, CSV, JSON, JSONL |
| **Typical Timeline** | 3-5 weeks |
| **Key Features** | Stored Detect configurations, Pipelines, Triggers, Skyflow vault for restorable values |

### Choosing the Mechanism

| Volume and shape | Mechanism | Skill |
|------------------|-----------|-------|
| Individual files within Detect's per-file limits, processed on demand | Detect API: `POST /v2/detect/deidentify/file`, then poll the run | **deidentify-sensitive-data** |
| Files uploaded to a vault file column, de-identified as they arrive | Triggers (beta): `vaultColumn.updated` → `deidentifyFile.invoke` with a configuration that has `fileMapping` | **deidentify-sensitive-data** |
| Buckets of files, backfills, or files above per-file limits | Detect pipeline (`DEIDENTIFY` action, beta), configured by Skyflow and run through the Pipelines API | **run-pipelines** |
| Structured records (CSV, Parquet, JSON) where sensitive columns should become vault tokens | Pipelines `TOKENIZE` (values stored in the vault, tokens in the output file) | **run-pipelines** |

### Integration Pattern

```
Source bucket (S3)              Skyflow                                   Destination bucket (S3)
    │                              │                                              │
    │ raw/docs/*.pdf, *.mp3        │                                              │
    │─────────────────────────────>│ Pipeline run (DEIDENTIFY)                     │
    │                              │   each file → Detect v2 with a stored         │
    │                              │   configurationId (entities, media options)   │
    │                              │                                              │
    │                              │ <name>_redacted.<ext>, _entities.json,        │
    │                              │ transcripts ────────────────────────────────>│
    │                              │                                              │
    │                              │ Run report (deidentifyReportFileURL)          │
    │                              │ → your team reviews failures, re-runs         │
```

### Implementation Steps

1. **Classify the data** with the **inventory-sensitive-data** skill: which file types, which entity groups (PII, PCI, PHI), which values must be restorable.
2. **Design the configuration**: entity list, de-identification type per entity (`VAULT_TOKEN` only where values must come back; counters, `ENTITY_ONLY`, or `MASK` elsewhere), and complete `media` options for audio, PDFs, and images. Create it with `POST /v2/detect/configurations` and validate it on a sample of real file types.
3. **Pilot on a sample** with the Detect API before scaling: check redaction quality, entity coverage, and output formats.
4. **Scale up**: for buckets and backfills, set up S3 access and ask Skyflow to configure a `DEIDENTIFY` pipeline with your configuration; run it with the Pipelines API and monitor runs and reports. For ongoing uploads into a vault file column, add a trigger.
5. **Operationalize**: download run reports within 7 days, re-run failed files, and restrict who can read the source bucket once outputs are verified.

### Bulk De-identification Checklist

- [ ] Entity groups chosen per data set (PII, PCI, PHI) and validated on samples
- [ ] Only values that must be restored use `VAULT_TOKEN`, with tokenized destination columns
- [ ] `media` sub-objects fully specified (audio: bleeped audio **or** transcript)
- [ ] Pilot run reviewed for redaction quality before the full backfill
- [ ] S3 IAM role and trust policy in place; source and destination prefixes agreed with Skyflow
- [ ] Run reports downloaded and failures re-run; reports retained in your systems
- [ ] Access to raw source data restricted after de-identified outputs are verified

---

## General PII Protection

### Overview

| Aspect | Details |
|--------|---------|
| **Primary Compliance** | GDPR, CCPA |
| **Data Types** | Customer data, employee data |
| **Typical Timeline** | 3-5 weeks |
| **Key Features** | Tokenization, access control, data subject rights |

### Recommended Schema

```json
{
  "name": "pii_vault",
  "vaultSchema": {
    "schemas": [
      {
        "name": "customers",
        "fields": [
          {
            "name": "first_name",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["REDACT"]},
              {"name": "skyflow.options.personal_information_type", "values": ["PII"]},
              {"name": "skyflow.options.privacy_law", "values": ["GDPR", "CCPA"]}
            ]
          },
          {
            "name": "last_name",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["REDACT"]},
              {"name": "skyflow.options.personal_information_type", "values": ["PII"]},
              {"name": "skyflow.options.privacy_law", "values": ["GDPR", "CCPA"]}
            ]
          },
          {
            "name": "email",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["MASK"]},
              {"name": "skyflow.options.find_pattern", "values": ["^(.{2})(.*)(@.*)$"]},
              {"name": "skyflow.options.replace_pattern", "values": ["${1}***${3}"]},
              {"name": "skyflow.options.configuration_tags", "values": ["UNIQUE"]},
              {"name": "skyflow.options.operation", "values": ["EXACT_MATCH"]},
              {"name": "skyflow.options.privacy_law", "values": ["GDPR", "CCPA"]}
            ]
          },
          {
            "name": "phone",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["MASK"]},
              {"name": "skyflow.options.find_pattern", "values": ["^(.*)([0-9]{4})$"]},
              {"name": "skyflow.options.replace_pattern", "values": ["***-***-${2}"]}
            ]
          },
          {
            "name": "address",
            "datatype": "DT_STRING",
            "tags": [
              {"name": "skyflow.options.default_token_policy", "values": ["DETERMINISTIC_UUID"]},
              {"name": "skyflow.options.default_dlp_policy", "values": ["REDACT"]}
            ]
          }
        ]
      }
    ]
  }
}
```

### GDPR/CCPA Compliance Checklist

- [ ] All PII fields tagged with applicable privacy laws
- [ ] Data subject access request (DSAR) process implemented
- [ ] Right to deletion supported
- [ ] Data portability export available
- [ ] Consent management integrated
- [ ] Data retention policies configured
- [ ] Cross-border transfer controls in place

### Data Subject Rights Implementation

#### Right to Access (DSAR)

```javascript
// Export all data for a user
async function handleDSAR(userId) {
  const records = await skyflowClient.get({
    records: [{
      table: 'customers',
      ids: [userId],
      redaction: 'PLAIN_TEXT'  // Full access for data subject
    }]
  });

  return formatForExport(records);
}
```

#### Right to Deletion

```javascript
// Delete user data
async function handleDeletionRequest(userId) {
  await skyflowClient.delete({
    records: [{
      table: 'customers',
      ids: [userId]
    }]
  });

  // Log deletion for compliance
  await logDeletionEvent(userId);
}
```

---

## Choosing the Right Pattern

| If You Need | Use This Pattern |
|-------------|------------------|
| Credit card storage | Payment Processing (PCI) |
| Medical data | Healthcare (HIPAA/PHI) |
| User verification | Identity & KYC |
| LLM/AI protection | AI/LLM Data Protection |
| De-identifying archives, recordings, or datasets | Bulk Data De-identification |
| Customer data | General PII Protection |

### Combining Patterns

Many implementations combine multiple patterns. For example:

- **E-commerce**: Payment + General PII
- **Healthcare portal**: Healthcare + Payment
- **Fintech**: Payment + Identity + General PII
- **AI assistants**: AI/LLM + any other pattern
- **AI training data**: Bulk Data De-identification + AI/LLM

When combining patterns, create separate tables for each data type and apply the appropriate compliance tags and access controls to each.
