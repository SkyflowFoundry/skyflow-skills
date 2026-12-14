# Flow Vault API

Flow Vault is Skyflow's high-performance vault. Its API is different from the classic Skyflow Vault's: it uses two hosts, sends every data call as a `POST` with `vaultID` in the body, and uses named **token groups** instead of column tags. This file covers what every Flow Vault call has in common. The endpoint references are split in two:

| File | Covers | Host |
| --- | --- | --- |
| [flow-vault-data-api.md](flow-vault-data-api.md) | Records (insert, get, update, delete), tokens (detokenize, getTokens), query, files, vault metrics | `$FLOW_VAULT_URL` |
| [flow-vault-management-api.md](flow-vault-management-api.md) | Vaults, hashing secrets, policies, roles, service accounts, authentication, token exchange, users, workspaces | `$FLOW_MANAGEMENT_URL` |

To design and create a new Flow Vault step by step, use the [create-flow-vault](../create-flow-vault/SKILL.md) skill.

**OpenAPI spec**: [flow-vault.openapi.json](flow-vault.openapi.json). The spec lists a single `https://{vault_url}` server for every operation; use the two hosts below instead.

## Is this a Flow Vault?

Check before you pick an API. Calls built for one vault type fail on the other.

| Tell | Flow Vault | Classic Skyflow Vault |
| --- | --- | --- |
| Data host | Contains `.skyvault.`, for example `https://abc123.skyvault.skyflowapis.com` | Contains `.vault.`, for example `https://abc123.vault.skyflowapis.com` |
| How it was created | `POST /v2/vaults` with a flat `schema` that has `tables`, `columns`, and `tokenGroup` | `POST /v1/vaults` with a nested `vaultSchema` and tags |
| Schema vocabulary | `tokenGroup`, `tokenGroups`, `dataType: STRING` | `tags`, `skyflow.options.*`, `datatype: DT_STRING` |
| Studio | Vault details show the Flow Vault data URL (`.skyvault.`) | Vault details show the vault URL (`.vault.`) |

If you can't tell, ask the user to open the vault details in Studio and copy the URLs. Never guess a host.

## Hosts and environment variables

| Variable | Use for | Production | Sandbox |
| --- | --- | --- | --- |
| `FLOW_VAULT_URL` | Data plane: Records, Tokens, Query, Files, vault metrics | `https://<identifier>.skyvault.skyflowapis.com` | `https://<identifier>.skyvault.skyflowapis-preview.com` |
| `FLOW_MANAGEMENT_URL` | Control plane: Vaults, upload secrets, Policies, Roles, Service Accounts, Authentication, Token Exchange, Users, Workspaces | `https://<identifier>.skyflowapis.com` | `https://<identifier>.skyflowapis-preview.com` |

Copy both URLs from Studio rather than building them from the identifier. Set them with the other shared variables:

```bash
export FLOW_VAULT_URL="https://<identifier>.skyvault.skyflowapis.com"   # copy from Studio
export FLOW_MANAGEMENT_URL="https://<identifier>.skyflowapis.com"       # copy from Studio
export SKYFLOW_ACCOUNT_ID="<account-id>"
export WORKSPACE_ID="<workspace-id>"
export VAULT_ID="<vault-id>"                 # after you create or pick a vault
# SKYFLOW_BEARER_TOKEN comes from your secret store or a gitignored .env, never from the chat
```

## Headers on every call

Every Flow Vault request, on either host, needs both of these headers. A missing `X-SKYFLOW-ACCOUNT-ID` fails even with a valid token.

```text
Authorization: Bearer $SKYFLOW_BEARER_TOKEN
X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID
Content-Type: application/json
```

The one exception is the `PUT` of file bytes to a signed upload URL, which carries its own authorization and must not include Skyflow headers. See [Upload a file](flow-vault-data-api.md#files).

## Authentication

Bearer tokens work the same way as for the classic vault:

- **Getting started:** generate a personal bearer token in Studio (account menu, **Generate API Bearer Token**). The user who creates a vault gets the Vault Owner role on it, which includes plain-text data access, so this token is enough for a first round trip.
- **Production:** a service account signs a JWT and exchanges it for a short-lived bearer token at `POST /v1/auth/sa/oauth/token`. The JWT carries `iss` and `sub` (the client ID), `key` (the key ID), `aud` (the token URI), `exp`, and, optionally, `ctx` for context-aware row filters. An optional `scope` limits the token to some of the service account's roles. See [GET BEARER TOKEN](flow-vault-management-api.md#post-get-bearer-token---exchange-a-service-account-jwt).
- **Token exchange (STS):** exchange a JWT from your own identity provider for a Skyflow bearer token at `POST /v1/auth/sts/token`, after you register the provider with an STS config. See [Token exchange](flow-vault-management-api.md#token-exchange-sts).

Read credentials from environment variables or a secrets manager. Never ask the user to paste a token, private key, or API key into the chat. See the `get-started` skill's credentials guide.

> **Don't enable `enforceSignedDataTokens` on service accounts that call Flow Vault.** Flow Vault detokenize doesn't pass signed data tokens to policy evaluation, so with that setting on, every detokenize call from the service account is denied. `enforceContextID` is fine.

## Operations at a glance

| Operation | Method | Path | operationId | Host | Reference |
| --- | --- | --- | --- | --- | --- |
| Insert or upsert records | POST | `/v2/records/insert` | `insert-records` | data | [data](flow-vault-data-api.md#post-insert-records---insert-or-upsert-records) |
| Get records | POST | `/v2/records/get` | `get-records` | data | [data](flow-vault-data-api.md#post-get-records---read-records) |
| Update records | POST | `/v2/records/update` | `update-records` | data | [data](flow-vault-data-api.md#post-update-records---merge-new-values-into-records) |
| Delete records | POST | `/v2/records/delete` | `delete-records` | data | [data](flow-vault-data-api.md#post-delete-records---delete-records) |
| Get tokens for values | POST | `/v2/records/getTokens` | `getTokens` | data | [data](flow-vault-data-api.md#post-get-tokens---look-up-deterministic-tokens-for-values) |
| Detokenize | POST | `/v2/tokens/detokenize` | `detokenize` | data | [data](flow-vault-data-api.md#post-detokenize---return-values-for-tokens) |
| Query | POST | `/v2/query` | `execute-query` | data | [data](flow-vault-data-api.md#query) |
| Get file upload URLs | POST | `/v2/files/upload` | `upload-files` | data | [data](flow-vault-data-api.md#files) |
| Delete files | POST | `/v2/files/delete` | `delete-files` | data | [data](flow-vault-data-api.md#post-delete-files---clear-file-columns) |
| Vault metrics | POST | `/v2/vaults/metrics` | `flow-vault-metrics` | data | [data](flow-vault-data-api.md#post-vault-metrics---count-records-per-table) |
| List vaults | GET | `/v2/vaults` | `list-vaults` | management | [management](flow-vault-management-api.md#get-list-vaults---list-flow-vaults) |
| Create vault | POST | `/v2/vaults` | `create-vault` | management | [management](flow-vault-management-api.md#post-create-vault---validate-then-create-a-vault) |
| Get vault | GET | `/v2/vaults/{ID}` | `get-vault` | management | [management](flow-vault-management-api.md#get-get-vault---read-a-vault) |
| Update vault | PATCH | `/v2/vaults/{ID}` | `update-vault` | management | [management](flow-vault-management-api.md#patch-update-vault---replace-the-schema-or-rename) |
| Delete vault | DELETE | `/v2/vaults/{ID}` | `delete-vault` | management | [management](flow-vault-management-api.md#delete-delete-vault---delete-a-vault-and-its-data) |
| Upload hashing secrets | POST | `/v2/uploadSecrets` | `upload-vault-secrets` | management | [management](flow-vault-management-api.md#post-upload-secrets---set-hmac-keys-for-hashings) |
| Delete tables / columns | POST | `/v2/vaults/{vaultID}/tables`, `/v2/vaults/{vaultID}/columns` | `delete-tables`, `delete-columns` | management | [management](flow-vault-management-api.md#delete-tables-and-columns-with-data) |
| Get operation | GET | `/v2/operations/{operationID}` | `get-operation` | management | [management](flow-vault-management-api.md#delete-tables-and-columns-with-data) |
| Policies | GET, POST, PATCH, DELETE | `/v1/policies`, `/v1/policies/{ID}`, `/v1/policies/assign`, `/v1/policies/unassign` | `*-policy` | management | [management](flow-vault-management-api.md#policies) |
| Roles | GET, POST, PATCH, DELETE | `/v1/roles`, `/v1/roles/{ID}`, `/v1/roles/assign`, `/v1/roles/unassign` | `*-role` | management | [management](flow-vault-management-api.md#roles) |
| Service accounts | GET, POST, PATCH, DELETE | `/v1/serviceAccounts`, `/v1/serviceAccounts/{ID}` | `*-service-account` | management | [management](flow-vault-management-api.md#service-accounts) |
| Get bearer token | POST | `/v1/auth/sa/oauth/token` | `get-bearer-token` | management | [management](flow-vault-management-api.md#post-get-bearer-token---exchange-a-service-account-jwt) |
| Get STS token | POST | `/v1/auth/sts/token` | `get-sts-token` | management | [management](flow-vault-management-api.md#token-exchange-sts) |
| Users, workspaces, accounts | GET, POST, PATCH, DELETE | `/v1/users`, `/v1/workspaces`, `/v1/accounts` | various | management | [management](flow-vault-management-api.md#users-workspaces-and-accounts) |

## Error model

### Request-level errors

When a whole request fails (bad body, missing auth, unknown vault, policy denial before any record is processed), the response has a non-2xx status and this body:

```json
{
  "error": {
    "grpc_code": 3,
    "http_code": 400,
    "http_status": "Bad Request",
    "message": "Invalid request. Table name is missing. Specify a valid table name either outside the records or inside each record.",
    "details": []
  }
}
```

Read `message` first; it usually names the field or rule that failed. Every response also carries an `X-Request-ID` header; include it when you contact Skyflow support.

### Per-record results

Batch data operations (insert, get, update, delete, getTokens, detokenize, file upload and delete) report a result for each record or token. Each item has its own `httpCode` and `error`. When some items succeed and others fail, the request returns `207`. Always check every item, even on a 200:

```json
{
  "records": [
    {
      "skyflowID": "97cdd1af-02ac-47eb-ab0d-8339dbef6ccb",
      "error": null,
      "httpCode": 200
    },
    {
      "skyflowID": "",
      "error": "Database rate limit exceeded.",
      "httpCode": 429
    }
  ]
}
```

### Retries and idempotency

- Retry only the failed items, and only for `429` and `5xx`, with exponential backoff and jitter. Don't retry `400`, `403`, or `404` items unchanged.
- There are no idempotency keys. A retried insert creates a second record unless the table has a unique column group. To make inserts safe to retry, define a unique group and send the insert as an upsert with `upsert.uniqueColumns`.
- Detokenize and getTokens are reads, so retrying them is safe.

### Common errors

| Status | Typical cause | Fix |
| --- | --- | --- |
| 400 | Field misspelled, wrong data type for a column, `tableName` at both request and record level, more than one Get mode, query syntax outside the supported subset | Fix the body; the `message` names the problem |
| 401 | Missing, expired, or malformed bearer token | Regenerate the token; check the `Authorization` header |
| 403 | No policy allows the action, or the requested redaction is more permissive than the policy grants | Add or adjust a policy rule; see [Policies](flow-vault-management-api.md#policies) |
| 404 | Unknown vault, table, Skyflow ID, unique value, or token; or a row filter hides the row | Check IDs and names; a row-filtered record looks exactly like a missing one |
| 429 | Rate limited (per request or per record) | Back off and retry the failed items |
| 5xx | Transient server error | Back off and retry the failed items |

## Limits and consistency

| Item | Limit or behavior |
| --- | --- |
| Get by `skyflowIDs` | Up to 1,000 IDs per request by default |
| Query results | `LIMIT` from 1 up to your account's maximum (100 by default); a larger `LIMIT` fails with 400. Without `LIMIT`, the maximum applies |
| List vaults | `limit` up to 25 per page; page with `offset` |
| Signed file URLs | Upload and download URLs expire after the column's `fileUploadUrlExpiry` / `fileDownloadUrlExpiry` (15 minutes by default) |
| Consistency | Insert, update, delete, and Get are consistent: read your own writes with Get. Query reads an eventually consistent copy, so new or changed records can take a moment to appear in query results |
| Token lifetime | Tokens stay valid after their record is deleted, unless the token group has `rightToForget: true`. Transient tokens expire after the group's `transientTime` |

## Classic Skyflow Vault vs Flow Vault

| Area | Classic Skyflow Vault | Flow Vault |
| --- | --- | --- |
| Data host | `https://<id>.vault.skyflowapis.com` (`$VAULT_URL`) | `https://<id>.skyvault.skyflowapis.com` (`$FLOW_VAULT_URL`) |
| Control-plane host | `https://manage.skyflowapis.com` (`$MANAGEMENT_URL`) | `https://<identifier>.skyflowapis.com` (`$FLOW_MANAGEMENT_URL`) |
| Account header | Required on management calls | Required on every call |
| Data paths | `/v1/vaults/{vaultID}/{table}`, mixed verbs | `/v2/records/*`, `/v2/tokens/*`, `/v2/query`, `/v2/files/*`, all `POST`, `vaultID` in the body |
| Vault creation | `POST /v1/vaults`, nested `vaultSchema`, templates, tags | `POST /v2/vaults`, flat `schema`, `dryRun` validation, no templates |
| Tokenization config | Column tags (`skyflow.options.default_token_policy`) | Named token groups (`tokenGroup[]`), columns list `tokenGroups` |
| Insert response tokens | `tokens: {column: "token"}` | `tokens: {column: [{token, tokenGroupName}]}` (a column can have several) |
| Detokenize | `detokenizationParameters[]` with `redaction` → `records` | `tokens[]` plus optional `tokenGroupRedactions` → `response` |
| Redaction names | Uppercase (`PLAIN_TEXT`, `MASKED`, `REDACTED`, `DEFAULT`) | Lowercase (`plain_text`, `redacted`, custom names) |
| Update | `PUT` one record, `tokenization` flag | `POST /v2/records/update`, batch, merges into the record |
| Upsert | `upsert` column name | `upsert.uniqueColumns` matching a unique group |
| Query | SQL over the vault, joins allowed | Single-table `SELECT` with `json_value()`, `token()`, `redact()`; eventually consistent |
| Hashing | Not available | HMAC-SHA256 hashings with secrets uploaded via `/v2/uploadSecrets`, returned as `hashedData` |
| Policies | Rule expressions | Structured `ruleParams`: column, table, and token-group rules; one column or token group per rule |
| Files | File columns and `/v2/vaults/{vaultID}/files/*` | `FILE` columns, `/v2/files/upload` signed URLs |
| Detect v2 | Supported | Supported (vault tokens use `tokenGroupName`) |

## Related documentation

- [Flow Vault overview](https://docs.skyflow.com/docs/flow-vault)
- [Create and manage vaults](https://docs.skyflow.com/docs/flow-vault/manage-vaults)
- [Manage records](https://docs.skyflow.com/docs/flow-vault/records)
- [Tokenize and detokenize](https://docs.skyflow.com/docs/flow-vault/tokens)
- [Flow Vault API reference](https://docs.skyflow.com/api/flow)
- [API authentication](https://docs.skyflow.com/docs/fundamentals/api-authentication)
