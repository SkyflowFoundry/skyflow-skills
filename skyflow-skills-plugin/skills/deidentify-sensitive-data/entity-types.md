# Detect Entity Types

Values for `detect.entities[].entityType` (and `redactionLevel[].entityName`). Names are uppercase and exact: `EMAIL_ADDRESS`, not `EMAIL`; `NAME`, not `PERSON`; `LOCATION_ADDRESS`, not `ADDRESS`. The authoritative list is the `Detect_Entity.entityType` enum in [detect.openapi.json](../call-rest-apis/detect.openapi.json). The categories below follow the [Entity types](https://docs.skyflow.com/docs/de-identification/capabilities/entity-types) docs page.

Special values: `ALL` (every type below; use it as a catch-all entry, then override specific types with their own entries) and `NONE` (rejected in configurations).

## Recommended groups

Starting points from the Skyflow docs. Add or remove types to fit your data.

| Group | Entity types |
|---|---|
| **PII** (identifies a person directly or in combination) | `NAME_GIVEN`, `NAME_FAMILY`, `EMAIL_ADDRESS`, `PHONE_NUMBER`, `URL`, `LOCATION_ADDRESS`, `LOCATION_ADDRESS_STREET`, `LOCATION_CITY`, `LOCATION_STATE`, `LOCATION_ZIP`, `LOCATION_COUNTRY`, `SSN`, `DOB` |
| **PCI** (cardholder and payment account data) | `CREDIT_CARD`, `CREDIT_CARD_EXPIRATION`, `CVV`, `BANK_ACCOUNT` |
| **PHI** (the 18 HIPAA Safe Harbor identifiers) | `NAME`, `LOCATION_ADDRESS`, `LOCATION_CITY`, `LOCATION_ZIP`, `DATE`, `DOB`, `PHONE_NUMBER`, `EMAIL_ADDRESS`, `SSN`, `HEALTHCARE_NUMBER`, `ACCOUNT_NUMBER`, `BANK_ACCOUNT`, `CREDIT_CARD`, `DRIVER_LICENSE`, `PASSPORT_NUMBER`, `VEHICLE_ID`, `URL`, `IP_ADDRESS` |

The PHI group covers Safe Harbor identifiers only. To redact clinical content too, add `CONDITION`, `DRUG`, `DOSE`, `INJURY`, and `MEDICAL_PROCESS` (and optionally `BLOOD_TYPE`, `STATISTICS`, `EFFECT`, `MEDICAL_CODE`, `NAME_MEDICAL_PROFESSIONAL`, `ORGANIZATION_MEDICAL_FACILITY`).

`NAME` covers full names; `NAME_GIVEN` and `NAME_FAMILY` cover their parts. The PII group uses the parts and the PHI group uses `NAME`. If names must always be caught, list all three (or keep an `ALL` catch-all entry) and test on your own data.

Example `detect.entities` for the PCI group, with the card number restorable and the rest one-way:

```json
{
  "entities": [
    { "entityType": "CREDIT_CARD", "deidentificationType": "VAULT_TOKEN", "destination": "table1.credit_card_entity" },
    { "entityType": "CREDIT_CARD_EXPIRATION", "deidentificationType": "ENTITY_ONLY" },
    { "entityType": "CVV", "deidentificationType": "ENTITY_ONLY" },
    { "entityType": "BANK_ACCOUNT", "deidentificationType": "ENTITY_UNIQUE_COUNTER" }
  ]
}
```

## All entity types

### Personally identifiable information (PII)

| Area | Entity types |
|---|---|
| People and attributes | `NAME`, `NAME_GIVEN`, `NAME_FAMILY`, `NAME_MEDICAL_PROFESSIONAL`, `AGE`, `GENDER`, `SEXUALITY`, `MARITAL_STATUS`, `ORIGIN`, `PHYSICAL_ATTRIBUTE`, `RELIGION`, `POLITICAL_AFFILIATION`, `LANGUAGE`, `OCCUPATION`, `ZODIAC_SIGN` |
| Contact and online | `EMAIL_ADDRESS`, `PHONE_NUMBER`, `URL`, `IP_ADDRESS`, `USERNAME`, `PASSWORD`, `FILENAME` |
| Location | `LOCATION` (any named place), `LOCATION_ADDRESS`, `LOCATION_ADDRESS_STREET`, `LOCATION_CITY`, `LOCATION_STATE`, `LOCATION_ZIP`, `LOCATION_COUNTRY`, `LOCATION_COORDINATE` |
| Dates and time | `DATE`, `DATE_INTERVAL`, `DOB`, `DAY`, `MONTH`, `YEAR`, `TIME`, `DURATION` |
| Identifiers | `SSN` (and international equivalents), `DRIVER_LICENSE`, `PASSPORT_NUMBER`, `HEALTHCARE_NUMBER`, `ACCOUNT_NUMBER`, `VEHICLE_ID`, `NUMERICAL_PII` (other numeric or alphanumeric PII), `ORGANIZATION_ID` |
| Organizations and other | `ORGANIZATION`, `ORGANIZATION_MEDICAL_FACILITY`, `EVENT`, `PROJECT`, `MONEY`, `EFFECT` (medical side effects) |

Date shifting (`transformation.shiftDates`) works only on `DATE`, `DATE_INTERVAL`, `DOB`, and `DATE_OF_DEATH`.

### Health information (PHI)

`BLOOD_TYPE`, `CONDITION`, `DOSE`, `DRUG`, `INJURY`, `MEDICAL_PROCESS`, `STATISTICS` (medical statistics)

### Financial data (PCI)

`BANK_ACCOUNT` (including IBAN), `CREDIT_CARD`, `CREDIT_CARD_EXPIRATION`, `CVV`, `ROUTING_NUMBER`

### Beta entity types (English only)

`CORPORATE_ACTION`, `FINANCIAL_METRIC`, `MEDICAL_CODE` (for example ICD-10, SNOMED, NDC codes), `PRODUCT`, `TREND`. These are detected only in English text.

### Also in the API enum

These are accepted by the published API but aren't described on the docs page yet: `DATE_OF_DEATH` (a date stated as the date a person died), `CREDIT_SCORE` (a numeric creditworthiness score), `SSN_IN_AADHAAR` (India's 12-digit Aadhaar number). Test them on sample data before relying on them.

### Country-specific identifiers

Country-specific numbers (for example Canada's SIN, the UK's NI number, India's Aadhaar) map to the general types above, typically `SSN`, `HEALTHCARE_NUMBER`, `DRIVER_LICENSE`, `PASSPORT_NUMBER`, or `NUMERICAL_PII`. The docs page lists the mapping per country.

## Object entities (images and documents)

Visual objects, configured separately in `detect.objectEntities[]` with `deidentificationType: "REDACT"` (they're off by default):

| `entityType` | What's redacted |
|---|---|
| `FACE` | Faces |
| `LICENSE_PLATE` | Vehicle license plates |
| `LOGO` | Logos and brand marks (in documents, supported for DOCX and PPTX) |
| `SIGNATURE` | Handwritten signatures |
| `ALL` | All of the above |

They apply to images, PDFs, DICOM, and embedded images in Office files.

## Custom types

For identifiers no built-in type covers (employee IDs, internal case numbers), add `detect.customTypes[]` with a `label` and regex `match` patterns. The label can't reuse a built-in entity name. See [detect-configurations.md](../call-rest-apis/detect-configurations.md#detectcustomtypes-entry).

## Languages

Detection language is automatic: there's no language parameter, and one request can contain several languages.

| Support level | Languages | Coverage |
|---|---|---|
| Core | Dutch, English, French, German, Hindi, Italian, Japanese, Korean, Mandarin (simplified), Portuguese, Russian, Spanish, Tagalog, Ukrainian | Text for all; audio for all except Tagalog; files for most (not Hindi, Korean, Russian, Tagalog, or Ukrainian) |
| Extended | About 40 more, including Arabic, Czech, Danish, Finnish, Greek, Hebrew, Hungarian, Indonesian, Norwegian, Polish, Romanian, Swedish, Thai, Turkish, and Vietnamese | Text; a few (for example Indonesian, Norwegian, Polish, Swedish, Turkish) also audio; Polish also files |

Beta entity types work only in English. Some types note "full support for English; multilingual in progress" (for example `ACCOUNT_NUMBER`, `DURATION`). See [Supported languages](https://docs.skyflow.com/docs/de-identification/capabilities/languages) for the full matrix.
