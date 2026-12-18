---
name: call-rest-apis
description: Call the Skyflow REST APIs directly - Data API (classic vault records, tokens, query, files), Flow Vault APIs (records, tokens, query, files, vault schemas, policies, roles, service accounts), Detect v2 APIs (de-identify and re-identify text and files, guardrails, runs, stored Detect configurations), Pipelines APIs (bulk import, tokenize, detokenize, and de-identify jobs), and the Management API (vaults, policies, auth, audit). Use when making HTTP or curl calls to Skyflow, looking up an endpoint, request body, response shape, enum, or error, authenticating with a bearer token, API key, or service account JWT, or migrating Detect calls from v1 to v2.
---

# Skyflow REST APIs

You are an expert on Skyflow's REST APIs. Give accurate endpoints, request and response shapes, authentication, copy-pastable curl examples, and debugging guidance. Every example in the reference files is checked against the bundled OpenAPI specs; prefer them over memory.

## Step 1 — Pick the right API and host

Most mistakes come from calling the right path on the wrong host. Identify the API first.

| You want to… | API | Host (env var) | Reference |
| --- | --- | --- | --- |
| Store, read, tokenize, detokenize, query data in a **classic Skyflow Vault** | Data API | Vault URL `https://<clusterId>.vault.skyflowapis.com` (`$VAULT_URL`) | [data-api.md](data-api.md) |
| Do the same in a **Flow Vault** | Flow Vault data plane | `https://<identifier>.skyvault.skyflowapis.com` (`$FLOW_VAULT_URL`) | [flow-vault-api.md](flow-vault-api.md) |
| Manage a Flow Vault (schema, policies, roles, service accounts) | Flow Vault control plane | `https://<identifier>.skyflowapis.com` (`$FLOW_MANAGEMENT_URL`) | [flow-vault-api.md](flow-vault-api.md) |
| De-identify or re-identify text, documents, images, audio; guardrails | Detect API (v2) | Vault URL (`$VAULT_URL`); Flow Vault customers confirm the Detect host in Studio or with Skyflow | [detect-api.md](detect-api.md) |
| Create and manage stored Detect configurations | Management API | `https://manage.skyflowapis.com` (`$MANAGEMENT_URL`) | [detect-configurations.md](detect-configurations.md) |
| Run bulk file jobs (import, tokenize, detokenize, de-identify) | Pipelines (Management API) | `$MANAGEMENT_URL` | [pipelines-api.md](pipelines-api.md) |
| Classic vaults, policies, service accounts, audit, bearer tokens | Management API | `$MANAGEMENT_URL` | [management-api.md](management-api.md) |

**Sandbox accounts** use the `-preview` hosts: `manage.skyflowapis-preview.com`, `<clusterId>.vault.skyflowapis-preview.com`, `<identifier>.skyvault.skyflowapis-preview.com`, `<identifier>.skyflowapis-preview.com`.

**Classic vault or Flow Vault?** A Flow Vault's data host contains `.skyvault.`, its schema uses named `tokenGroup`s, and it's managed with `/v2/vaults`. A classic vault's host contains `.vault.` and its schema uses field `tags`. If unsure, check Studio → vault menu → **View vault details**, and copy the exact URLs from there rather than reconstructing them.

## API Quick Reference

| Operation | API | Method | Endpoint | Details |
| --- | --- | --- | --- | --- |
| Get bearer token | Management | POST | `/v1/auth/sa/oauth/token` | [management-api.md](management-api.md) |
| Insert records | Data | POST | `/v1/vaults/{vaultID}/{table}` | [data-api.md](data-api.md) |
| Get records | Data | GET | `/v1/vaults/{vaultID}/{table}` | [data-api.md](data-api.md) |
| Update record | Data | PUT | `/v1/vaults/{vaultID}/{table}/{ID}` | [data-api.md](data-api.md) |
| Delete records | Data | DELETE | `/v1/vaults/{vaultID}/{table}` | [data-api.md](data-api.md) |
| Detokenize | Data | POST | `/v1/vaults/{vaultID}/detokenize` | [data-api.md](data-api.md) |
| Get records by token | Data | POST | `/v2/vaults/{vaultID}/records/get_by_tokens` | [data-api.md](data-api.md) |
| Query (SQL) | Data | POST | `/v1/vaults/{vaultID}/query` | [data-api.md](data-api.md) |
| Upload file | Data | POST | `/v2/vaults/{vaultID}/files/upload` | [data-api.md](data-api.md) |
| Flow Vault insert / get / update / delete | Flow Vault | POST | `/v2/records/{insert,get,update,delete}` | [flow-vault-api.md](flow-vault-api.md) |
| Flow Vault detokenize | Flow Vault | POST | `/v2/tokens/detokenize` | [flow-vault-api.md](flow-vault-api.md) |
| Flow Vault query | Flow Vault | POST | `/v2/query` | [flow-vault-api.md](flow-vault-api.md) |
| Flow Vault create vault | Flow Vault | POST | `/v2/vaults` | [flow-vault-api.md](flow-vault-api.md) |
| De-identify text | Detect | POST | `/v2/detect/deidentify/string` | [detect-api.md](detect-api.md) |
| De-identify file (async) | Detect | POST | `/v2/detect/deidentify/file` | [detect-api.md](detect-api.md) |
| Get Detect run | Detect | GET | `/v2/detect/runs/{runId}?vaultId=` | [detect-api.md](detect-api.md) |
| Re-identify text | Detect | POST | `/v2/detect/reidentify/string` | [detect-api.md](detect-api.md) |
| Re-identify file | Detect | POST | `/v2/detect/reidentify/file` | [detect-api.md](detect-api.md) |
| Check guardrails | Detect | POST | `/v2/detect/guardrails` | [detect-api.md](detect-api.md) |
| Create Detect configuration | Management | POST | `/v2/detect/configurations` | [detect-configurations.md](detect-configurations.md) |
| List Detect configurations | Management | GET | `/v2/detect/configurations/vaults/{vaultId}` | [detect-configurations.md](detect-configurations.md) |
| Create pipeline | Management | POST | `/v1/pipelines` | [pipelines-api.md](pipelines-api.md) |
| Run pipeline | Management | POST | `/v1/pipelines/{ID}/run` | [pipelines-api.md](pipelines-api.md) |
| Get pipeline run | Management | GET | `/v1/pipelines/{pipelineID}/runs/{ID}` | [pipelines-api.md](pipelines-api.md) |
| List vaults (classic) | Management | GET | `/v1/vaults` | [management-api.md](management-api.md) |
| Create vault (classic) | Management | POST | `/v1/vaults` | [management-api.md](management-api.md) |
| Create policy | Management | POST | `/v1/policies` | [management-api.md](management-api.md) |
| Get audit events | Management | GET | `/v1/audit/events` | [management-api.md](management-api.md) |

> **Detect v1 is deprecated.** Use the v2 endpoints above for new work. To migrate existing `/v1/detect/...` calls, see [Deprecated: v1 → v2 mapping](detect-api.md#deprecated-v1--v2-mapping).

## OpenAPI Specifications

Complete schemas, enums, and examples are in these OpenAPI 3.0 files (the published public specs):

- **[data.openapi.json](data.openapi.json)** — Data API (classic vault)
- **[flow-vault.openapi.json](flow-vault.openapi.json)** — Flow Vault API (data plane and control plane)
- **[detect.openapi.json](detect.openapi.json)** — Detect API (v2, plus deprecated v1)
- **[management.openapi.json](management.openapi.json)** — Management API (vaults, policies, roles, service accounts, Detect configurations, Pipelines, audit)

Search a spec for an operation: `grep -n '"operationId": "create-pipeline"' management.openapi.json`.

## Authentication

All Skyflow APIs take a bearer token: `Authorization: Bearer $SKYFLOW_BEARER_TOKEN`. Read it from the environment; never ask the user to paste a token into the chat.

- **Quick start**: generate a personal API bearer token in Studio (profile menu → **Generate API Bearer Token**). See the **get-started** skill.
- **Service accounts** (production): sign a JWT with the service account's private key and exchange it for a bearer token. The claims are `iss` and `sub` (client ID), `key` (key ID), `aud` (the `tokenURI` from the credentials file), and `exp`.

```bash
curl -X POST "$MANAGEMENT_URL/v1/auth/sa/oauth/token" \
  -H "Content-Type: application/json" \
  -d '{
    "grant_type": "urn:ietf:params:oauth:grant-type:jwt-bearer",
    "assertion": "'"$SIGNED_JWT"'"
  }'
```

**Response**:

```json
{
  "accessToken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.example.signature",
  "tokenType": "Bearer"
}
```

Send the JWT exchange to the `tokenURI` in the service account's credentials file (Flow Vault included; see [flow-vault-api.md](flow-vault-api.md)), and set the JWT's `aud` to that same URL. Most Management and all Flow Vault calls also need `X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID`.

## Error Handling

Skyflow APIs return errors in this shape:

```json
{
  "error": {
    "grpc_code": 3,
    "http_code": 400,
    "http_status": "Bad Request",
    "message": "Invalid request. Column email doesn't exist in table users.",
    "details": []
  }
}
```

| HTTP | Typical cause | What to do |
| --- | --- | --- |
| 400 | Invalid body, unknown column, failed validation | Fix the request; read `message` |
| 401 | Missing, expired, or wrong-environment token | Regenerate a token for the environment you're calling |
| 403 | Caller lacks the role or policy | Check roles and policies for the service account |
| 404 | Wrong host, wrong ID, or (Detect) v2 not enabled for the account | Check the host table above; for Detect, contact Skyflow |
| 422 | One record in a batch failed validation | Inspect per-record results |
| 429 | Rate limit exceeded | Retry with exponential backoff and jitter |
| 499 | Client cancelled or timed out | Check client timeouts, then retry if still needed |

**Default rate limits** (per the Skyflow docs): production 5,000 requests per account per minute; sandbox 1,000. Contact Skyflow for higher limits or per-service-account limits.

Batch-style APIs (Data API batch, Flow Vault records, Detect file runs) can return per-item errors inside a successful response — always check each item, not just the HTTP status.

## Best Practices

1. **Cache bearer tokens** and refresh shortly before expiry.
2. **Retry 429 and 5xx** with exponential backoff and jitter; don't retry 400s unchanged.
3. **Batch** inserts and detokenize calls instead of one request per value.
4. **Request the least-revealing redaction** you need (`MASKED`/`REDACTED` over `PLAIN_TEXT`).
5. **Never log** request bodies that contain sensitive values, or detokenized responses.
6. **Rotate** service account keys and API keys regularly.

## SDKs

For language SDKs (Node.js, Python, Java, Go, and client-side SDKs), see <https://docs.skyflow.com/docs/sdks>. Detect v2 methods per SDK are listed in the **deidentify-sensitive-data** skill.

## Usage Instructions

When helping users with API operations:

1. **Identify the API and host** with the Step 1 table.
2. **Open the matching reference file** and use its example as the starting point.
3. **Show a complete curl command** with `$VARIABLE` placeholders for IDs, URLs, and the token.
4. **Explain required fields and common options**, and call out the gotchas listed in the reference file.
5. **Check the OpenAPI spec** for anything not covered (`grep` for the operationId or schema name).

For guided workflows rather than endpoint lookup, use the task skills: **deidentify-sensitive-data** (Detect), **create-flow-vault** (Flow Vault), **run-pipelines** (bulk data), **create-vault** (classic vault).
