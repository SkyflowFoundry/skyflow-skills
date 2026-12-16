# Flow Vault Management API

Control-plane operations for Flow Vault: vaults, hashing secrets, policies, roles, service accounts, authentication, token exchange, users, and workspaces. Read [flow-vault-api.md](flow-vault-api.md) first for hosts, headers, and the error model.

**Base URL**: `$FLOW_MANAGEMENT_URL` (`https://<identifier>.skyflowapis.com`; sandbox `https://<identifier>.skyflowapis-preview.com`). Copy it from Studio.

**Every call**: headers `Authorization: Bearer $SKYFLOW_BEARER_TOKEN`, `X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID`, and `Content-Type: application/json` on calls with a body.

**OpenAPI spec**: [flow-vault.openapi.json](flow-vault.openapi.json). The published spec omits query parameters on list operations; the ones shown here are the ones the service reads.

For a guided schema design, see the [create-flow-vault](../create-flow-vault/SKILL.md) skill and its [schema-design.md](../create-flow-vault/schema-design.md) field reference.

---

## Vaults

## GET LIST VAULTS - List Flow Vaults

**Endpoint**: `GET /v2/vaults`
**Operation**: `list-vaults`

Lists the vaults you can access.

```bash
curl -X GET "$FLOW_MANAGEMENT_URL/v2/vaults?workspaceID=$WORKSPACE_ID&limit=25&offset=0" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

**Response**:

```json
{
  "vaults": [
    {
      "ID": "d408485953784308a000f8dcf81901ef",
      "name": "customer_pii",
      "description": "Customer PII for the onboarding service",
      "status": "ACTIVE"
    }
  ]
}
```

**Query parameters**:

- `workspaceID`: Only vaults in this workspace.
- `limit`: Page size, 1 to 25 (default 25).
- `offset`: Number of vaults to skip.

---

## POST CREATE VAULT - Validate, then create a vault

**Endpoint**: `POST /v2/vaults`
**Operation**: `create-vault`

Creates a Flow Vault from a flat schema. Always send the same body with `"dryRun": true` first: it validates the schema and creates nothing.

```bash
curl -X POST "$FLOW_MANAGEMENT_URL/v2/vaults" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "employee_records",
    "description": "Employee PII",
    "workspaceID": "'"$WORKSPACE_ID"'",
    "dryRun": true,
    "schema": {
      "vaultType": "STRUCTURED",
      "tables": [
        { "name": "employees", "unique": [{ "values": ["email"] }] }
      ],
      "columns": [
        { "name": "email", "tableName": "employees", "dataType": "STRING", "notNull": true, "tokenGroups": ["email_det_rtf"] },
        { "name": "full_name", "tableName": "employees", "dataType": "STRING", "tokenGroups": ["name_det"] },
        { "name": "ssn", "tableName": "employees", "dataType": "STRING", "tokenGroups": ["ssn_fpt"], "hashings": ["ssn_hash"], "redactions": ["ssn_last4"] }
      ],
      "tokenGroup": [
        { "name": "email_det_rtf", "type": "DETERMINISTIC", "rightToForget": true },
        { "name": "name_det", "type": "DETERMINISTIC" },
        { "name": "ssn_fpt", "type": "DETERMINISTIC", "format": "FPT", "regex": "^[A-Za-z0-9]{10}$", "rightToForget": true }
      ],
      "redactions": [
        { "name": "ssn_last4", "findPattern": "^\\d{3}-\\d{2}", "replacePattern": "XXX-XX" }
      ],
      "hashings": [
        { "name": "ssn_hash", "algorithm": "SHA256" }
      ]
    }
  }'
```

**Response** (`dryRun: true`, valid schema):

```json
{
  "schemaValid": true
}
```

**Response** (invalid schema with `dryRun: true`, status `400`; without `dryRun`, expect the same `400` with `validationErrors` and don't rely on `schemaValid`):

```json
{
  "schemaValid": false,
  "validationErrors": [
    {
      "path": "columns[2].tokenGroups",
      "message": "Token group ssn_fpt is not defined in the schema."
    }
  ]
}
```

Fix every `validationErrors` entry, dry-run again, then send the body without `dryRun`.

**Response** (created):

```json
{
  "ID": "d408485953784308a000f8dcf81901ef"
}
```

**Request body**:

- `name`*: Vault name: letters, digits, `-`, and `_` only, unique in the workspace. The name is checked even on a dry run.
- `workspaceID`*: Workspace to create the vault in.
- `schema`*: Flat schema with `vaultType: "STRUCTURED"`, `tables`, `columns`, and optional `tokenGroup`, `redactions`, `hashings`. See [schema-design.md](../create-flow-vault/schema-design.md).
- `description`: Vault description.
- `owners`: Members to make vault owners, each `{ "ID": "...", "type": "USER" | "SERVICE_ACCOUNT" }`. Without it, the caller becomes the owner. Owners get the Vault Owner role, which includes plain-text data access.
- `useMasterKey`: Master key to encrypt the vault's data keys, `{ "ID": "...", "type": "INTERNAL" | "EXTERNAL" }`. Omit to use the default. Ask Skyflow before using customer-managed keys.
- `dryRun`: `true` validates only and returns `schemaValid` (and `validationErrors`).

**After creating**: if the schema has `hashings`, [upload the secrets](#post-upload-secrets---set-hmac-keys-for-hashings). Copy the data URL (`$FLOW_VAULT_URL`) from the vault details in Studio.

---

## GET GET VAULT - Read a vault

**Endpoint**: `GET /v2/vaults/{ID}`
**Operation**: `get-vault`

```bash
curl -X GET "$FLOW_MANAGEMENT_URL/v2/vaults/$VAULT_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

**Response**:

```json
{
  "vault": {
    "ID": "d408485953784308a000f8dcf81901ef",
    "name": "employee_records",
    "description": "Employee PII",
    "status": "ACTIVE"
  },
  "workspaceID": "z10198d5553411def9f2360c609gt3yx"
}
```

Responses also carry the vault's current schema, but that field isn't in the published spec yet. Keep your schema JSON in source control as the source of truth for updates.

**Path parameters**:

- `ID`*: Vault ID.

---

## PATCH UPDATE VAULT - Replace the schema or rename

**Endpoint**: `PATCH /v2/vaults/{ID}`
**Operation**: `update-vault`

Updates the name, description, or schema. `schema` is a **full replacement**: send the whole schema, including every table, column, token group, redaction, and hashing you want to keep. Anything you leave out is deleted, which fails if it holds data. Dry-run first.

```bash
curl -X PATCH "$FLOW_MANAGEMENT_URL/v2/vaults/$VAULT_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "dryRun": true,
    "schema": {
      "vaultType": "STRUCTURED",
      "tables": [
        { "name": "employees", "unique": [{ "values": ["email"] }] }
      ],
      "columns": [
        { "name": "email", "tableName": "employees", "dataType": "STRING", "notNull": true, "tokenGroups": ["email_det_rtf"] },
        { "name": "full_name", "tableName": "employees", "dataType": "STRING", "tokenGroups": ["name_det"] },
        { "name": "ssn", "tableName": "employees", "dataType": "STRING", "tokenGroups": ["ssn_fpt"], "hashings": ["ssn_hash"], "redactions": ["ssn_last4"] },
        { "name": "department", "tableName": "employees", "dataType": "STRING" }
      ],
      "tokenGroup": [
        { "name": "email_det_rtf", "type": "DETERMINISTIC", "rightToForget": true },
        { "name": "name_det", "type": "DETERMINISTIC" },
        { "name": "ssn_fpt", "type": "DETERMINISTIC", "format": "FPT", "regex": "^[A-Za-z0-9]{10}$", "rightToForget": true }
      ],
      "redactions": [
        { "name": "ssn_last4", "findPattern": "^\\d{3}-\\d{2}", "replacePattern": "XXX-XX" }
      ],
      "hashings": [
        { "name": "ssn_hash", "algorithm": "SHA256" }
      ]
    }
  }'
```

**Response** (`dryRun: true`):

```json
{
  "schemaValid": true,
  "validationErrors": []
}
```

**Response** (applied):

```json
{
  "ID": "d408485953784308a000f8dcf81901ef"
}
```

**Request body**:

- `name`, `description`: New values.
- `schema`: Complete new schema.
- `dryRun`: `true` validates only.
- `skipDataValidation`: Skips the checks against existing data. Leave it unset unless Skyflow tells you otherwise.

**What can change after a table holds data**: you can add tables, columns, token groups, redactions, hashings, and input-validation patterns. You can't change a column's `tableName`, `dataType`, `operations`, `tokenGroups`, or `notNull`; a table's `unique` groups; or a token group's `type`, `transientTime`, `regex`, `rightToForget`, or `subType`. You can't delete a table, column, or token group that holds data through an update (see [Delete tables and columns](#delete-tables-and-columns-with-data)). Token groups with the `cvv` subtype can only be added when the vault is created.

---

## DELETE DELETE VAULT - Delete a vault and its data

**Endpoint**: `DELETE /v2/vaults/{ID}`
**Operation**: `delete-vault`

Permanently deletes the vault, its records, and its tokens. This can't be undone. Confirm with the user before you run it.

```bash
curl -X DELETE "$FLOW_MANAGEMENT_URL/v2/vaults/$VAULT_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

**Response**:

```json
{
  "ID": "d408485953784308a000f8dcf81901ef"
}
```

---

## POST UPLOAD SECRETS - Set HMAC keys for hashings

**Endpoint**: `POST /v2/uploadSecrets`
**Operation**: `upload-vault-secrets`

Uploads the secret (HMAC key) for each hashing in the schema. Until a hashing's secret is uploaded, records don't include `hashedData` for it. `hashName` must exactly match a hashing `name`. The vault must be `ACTIVE`. Use a random secret of at least 32 bytes (for example `openssl rand -base64 32`) generated and stored in a secrets manager. The API accepts an empty string, but an unkeyed HMAC of low-entropy values such as SSNs can be brute-forced, so never use one.

Keep the secret in an environment variable or secrets manager, never inline in a committed script:

```bash
curl -X POST "$FLOW_MANAGEMENT_URL/v2/uploadSecrets" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "vaultID": "'"$VAULT_ID"'",
    "secrets": [
      { "hashName": "ssn_hash", "secret": "'"$SSN_HASH_SECRET"'" }
    ]
  }'
```

**Response**:

```json
{
  "vaultID": "d408485953784308a000f8dcf81901ef"
}
```

**Request body**:

- `vaultID`*: Vault ID.
- `secrets`*: Array of `{ hashName*, secret* }`.

The same input and secret always produce the same hash, so rotating a secret changes every hash computed afterward. Plan rotation with any system that stores or compares the hashes.

---

## Delete tables and columns with data

A schema update can't remove a table or column that holds data. Flow Vault has asynchronous operations for that:

- `POST /v2/vaults/{vaultID}/tables` (`delete-tables`) and `POST /v2/vaults/{vaultID}/columns` (`delete-columns`) start a deletion and return an operation ID.
- `GET /v2/operations/{operationID}` (`get-operation`) reports the operation's status and result.

Their request and response fields aren't in the published spec yet. Deleting data this way is irreversible; use Studio or ask Skyflow for the current request format, and confirm with the user before running it.

---

## Policies

Flow Vault data access comes from **policies**: sets of rules that allow or deny actions on columns, tables, and token groups. Assign a policy to a role, then assign the role to users or service accounts. The creator of a vault already has full plain-text access through the Vault Owner role, so you need custom policies only for other identities.

Rule rules that the API enforces:

| Rule type | Field | Actions | Redaction | Row filter |
| --- | --- | --- | --- | --- |
| Column | `columnRuleParams` with **one** entry in `columns` (`"table.column"`; `"table.*"` matches every column) | `READ`, `CREATE`, `UPDATE`, `DELETE`, `ALL` | **Required** on `READ`/`ALL` ALLOW rules; not allowed otherwise. `plain_text`, `redacted`, or a custom redaction listed on the column | `READ` ALLOW only |
| Table | `tableRuleParams` with one `tableName` | `CREATE`, `READ`, `UPDATE`, `DELETE`, `ALL` | None | `READ` ALLOW only |
| Token group | `tokenGroupRuleParams` with **one** entry in `tokenGroups` (`"*"` matches every group) | `DETOKENIZATION`, `TOKENIZATION`, `DELETE`; see [getTokens](flow-vault-data-api.md#post-get-tokens---look-up-deterministic-tokens-for-values) for token lookup | Only on `DETOKENIZATION` ALLOW rules: `plain_text`, `redacted`, or a custom redaction in the group's `constraints.redactions` | Not allowed |

- Redaction names must be **lowercase**.
- `DENY` rules take no redaction and no row filter.
- Grant reads per column with an explicit redaction. Use table rules for writes (`CREATE`, `UPDATE`, `DELETE`) and for row filters.
- Row filters (`$ctx`) are covered in [policies-and-access.md](../create-flow-vault/policies-and-access.md#row-filters-with-ctx).

## GET LIST POLICIES - List a vault's policies

**Endpoint**: `GET /v1/policies`
**Operation**: `list-policies`

```bash
curl -X GET "$FLOW_MANAGEMENT_URL/v1/policies?resource.ID=$VAULT_ID&resource.type=VAULT" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

**Response**:

```json
{
  "policies": [
    {
      "ID": "p3a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5",
      "name": "support_agent_access",
      "displayName": "Support agent access",
      "description": "Masked reads and detokenize for support agents",
      "activated": true
    }
  ]
}
```

**Query parameters**:

- `resource.ID`: Vault ID.
- `resource.type`: `VAULT`.

## POST CREATE POLICY - Create a policy

**Endpoint**: `POST /v1/policies`
**Operation**: `create-policy`

```bash
curl -X POST "$FLOW_MANAGEMENT_URL/v1/policies" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "support_agent_access",
    "displayName": "Support agent access",
    "description": "Masked reads and detokenize for support agents",
    "resource": { "ID": "'"$VAULT_ID"'", "type": "VAULT" },
    "activated": true,
    "ruleParams": [
      {
        "name": "read_email",
        "columnRuleParams": {
          "vaultID": "'"$VAULT_ID"'",
          "columns": ["employees.email"],
          "actions": ["READ"],
          "effect": "ALLOW",
          "redaction": "plain_text"
        }
      },
      {
        "name": "read_ssn_masked",
        "columnRuleParams": {
          "vaultID": "'"$VAULT_ID"'",
          "columns": ["employees.ssn"],
          "actions": ["READ"],
          "effect": "ALLOW",
          "redaction": "ssn_last4"
        }
      },
      {
        "name": "write_employees",
        "tableRuleParams": {
          "vaultID": "'"$VAULT_ID"'",
          "tableName": "employees",
          "actions": ["CREATE", "UPDATE"],
          "effect": "ALLOW"
        }
      },
      {
        "name": "detokenize_email",
        "tokenGroupRuleParams": {
          "vaultID": "'"$VAULT_ID"'",
          "tokenGroups": ["email_det_rtf"],
          "actions": ["DETOKENIZATION"],
          "effect": "ALLOW",
          "redaction": "plain_text"
        }
      }
    ]
  }'
```

**Response**:

```json
{
  "ID": "p3a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5"
}
```

**Request body**:

- `name`*: Policy name.
- `resource`*: `{ "ID": "<vault ID>", "type": "VAULT" }`.
- `ruleParams`*: Array of rules. Each has a `name` and exactly one of `columnRuleParams`, `tableRuleParams`, or `tokenGroupRuleParams`. Each of those takes `vaultID`*, the target (`columns`, `tableName`, or `tokenGroups`), `actions`*, `effect`* (`ALLOW` or `DENY`), and where allowed `redaction` and `rowFilter`.
- `displayName`, `description`: Labels.
- `activated`: `true` to enforce immediately. Defaults to `false`; an inactive policy grants nothing.

The policy does nothing until you [assign it](#post-assign-policy---assign-a-policy-to-roles).

## GET GET POLICY - Read a policy

**Endpoint**: `GET /v1/policies/{ID}`
**Operation**: `get-policy`

```bash
curl -X GET "$FLOW_MANAGEMENT_URL/v1/policies/$POLICY_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

**Response**:

```json
{
  "policy": {
    "ID": "p3a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5",
    "name": "support_agent_access",
    "displayName": "Support agent access",
    "activated": true
  }
}
```

The response lists the policy's rules with their IDs; you need a rule's `ID` to change or remove it.

## PATCH UPDATE POLICY - Change a policy

**Endpoint**: `PATCH /v1/policies/{ID}`
**Operation**: `update-policy`

Updates labels, activation, or rules. Rules in `ruleParams` are merged into the existing set:

- A rule **without** `ID` is added.
- A rule **with** an existing `ID` and rule params replaces that rule.
- A rule with an `ID` and no rule params deletes that rule.
- Existing rules you don't mention stay unchanged.

```bash
curl -X PATCH "$FLOW_MANAGEMENT_URL/v1/policies/$POLICY_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "ruleParams": [
      {
        "name": "read_full_name",
        "columnRuleParams": {
          "vaultID": "'"$VAULT_ID"'",
          "columns": ["employees.full_name"],
          "actions": ["READ"],
          "effect": "ALLOW",
          "redaction": "redacted"
        }
      }
    ]
  }'
```

**Response**:

```json
{
  "ID": "p3a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5"
}
```

## DELETE DELETE POLICY - Delete a policy

**Endpoint**: `DELETE /v1/policies/{ID}`
**Operation**: `delete-policy`

```bash
curl -X DELETE "$FLOW_MANAGEMENT_URL/v1/policies/$POLICY_ID" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

**Response**:

```json
{
  "ID": "p3a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5"
}
```

## POST ASSIGN POLICY - Assign a policy to roles

**Endpoint**: `POST /v1/policies/assign`
**Operation**: `assign-policy`

Assigns a policy to roles (recommended) or directly to members. `exceptions` excludes members who would otherwise get the policy through a role.

```bash
curl -X POST "$FLOW_MANAGEMENT_URL/v1/policies/assign" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "ID": "'"$POLICY_ID"'",
    "roleIDs": ["'"$ROLE_ID"'"]
  }'
```

**Response**:

```json
{
  "ID": "p3a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5"
}
```

**Request body**:

- `ID`*: Policy ID.
- `roleIDs`: Roles to assign the policy to.
- `members`: Members to assign it to directly, each `{ "ID": "...", "type": "USER" | "SERVICE_ACCOUNT" }`.
- `exceptions`: Members to exclude.

`POST /v1/policies/unassign` (`unassign-policy`) takes the same body and removes the assignment.

---

## Roles

A role groups identities. On Flow Vault, a role's **data access comes from the policies assigned to it**, not from `permissions`. Skyflow creates system roles for each vault, including Vault Owner, Vault Editor, and Vault Viewer, each with a built-in plain-text policy. For least privilege, create a custom role and assign your own policy to it.

## GET LIST ROLES - List a vault's roles

**Endpoint**: `GET /v1/roles`
**Operation**: `list-roles`

```bash
curl -X GET "$FLOW_MANAGEMENT_URL/v1/roles?resource.ID=$VAULT_ID&resource.type=VAULT" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

**Response**:

```json
{
  "roles": [
    {
      "ID": "r1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6",
      "definition": {
        "name": "support_agent",
        "displayName": "Support agent",
        "description": "Support staff who look up customers",
        "levels": ["vault"],
        "type": "CUSTOM"
      }
    }
  ]
}
```

## POST CREATE ROLE - Create a custom role

**Endpoint**: `POST /v1/roles`
**Operation**: `create-role`

```bash
curl -X POST "$FLOW_MANAGEMENT_URL/v1/roles" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "roleDefinition": {
      "name": "support_agent",
      "displayName": "Support agent",
      "description": "Support staff who look up customers",
      "levels": ["vault"]
    },
    "resource": { "ID": "'"$VAULT_ID"'", "type": "VAULT" }
  }'
```

**Response**:

```json
{
  "ID": "r1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6"
}
```

**Request body**:

- `roleDefinition`*:
  - `name`*: Unique role name for the resource; can't match a system role name.
  - `displayName`, `description`: Labels.
  - `levels`: One level, the **lowercase** resource type (`["vault"]`). Omit it and the resource type is used. Uppercase values such as `"VAULT"` are rejected.
  - `permissions`: Control-plane permissions. Leave it out for data access roles. You can only grant permissions you hold, and `records.*` permissions are rejected.
- `resource`*: `{ "ID": "<vault ID>", "type": "VAULT" }`.

`GET /v1/roles/{ID}` (`get-role`), `PATCH /v1/roles/{ID}` (`update-role`, body `{ "roleDefinition": { ... } }`), and `DELETE /v1/roles/{ID}` (`delete-role`, custom roles only) work as expected.

## POST ASSIGN ROLE - Assign a role to members

**Endpoint**: `POST /v1/roles/assign`
**Operation**: `assign-role`

```bash
curl -X POST "$FLOW_MANAGEMENT_URL/v1/roles/assign" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "ID": "'"$ROLE_ID"'",
    "members": [
      { "ID": "'"$SERVICE_ACCOUNT_ID"'", "type": "SERVICE_ACCOUNT" }
    ]
  }'
```

**Response**:

```json
{
  "ID": "r1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6"
}
```

**Request body**:

- `ID`*: Role ID.
- `members`*: Array of `{ ID*, type* }`; `type` is `USER` or `SERVICE_ACCOUNT`. A service account's ID is the `clientID` from its creation response.
- `condition`: Optional expression that limits when the assignment applies.

`POST /v1/roles/unassign` (`unassign-role`) takes `ID` and `members` and removes the assignment.

---

## Service accounts

## POST CREATE SERVICE ACCOUNT - Create a machine identity

**Endpoint**: `POST /v1/serviceAccounts`
**Operation**: `create-service-account`

Creates a service account and returns its credentials. **The private key and API key are returned only once.** Have the user save the response straight to a secrets manager or a gitignored credentials file; don't print it or paste it into the chat.

```bash
curl -X POST "$FLOW_MANAGEMENT_URL/v1/serviceAccounts" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "serviceAccount": {
      "name": "onboarding-backend",
      "displayName": "Onboarding backend",
      "description": "Backend that writes customer records"
    },
    "clientConfiguration": {
      "enforceContextID": false,
      "enforceSignedDataTokens": false
    },
    "accountID": "'"$SKYFLOW_ACCOUNT_ID"'"
  }' -o sa-credentials.json && chmod 600 sa-credentials.json
```

**Response** (secrets abbreviated):

```json
{
  "clientID": "sa1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6",
  "clientName": "onboarding-backend",
  "tokenURI": "https://<identifier>.skyflowapis.com/v1/auth/sa/oauth/token",
  "keyID": "k1a2b3c4d5e6f7a8",
  "privateKey": "-----BEGIN PRIVATE KEY-----\nMIIEv...\n-----END PRIVATE KEY-----",
  "keyValidAfterTime": "2026-12-14T00:00:00Z",
  "keyValidBeforeTime": "2027-12-14T00:00:00Z",
  "apiKeyID": "ak1a2b3c4d5e6f7a8",
  "apiKey": "sky-ab12c-d3ef4567890abcdef",
  "keyAlgorithm": "KEY_ALG_RSA_2048"
}
```

Add `sa-credentials.json` to `.gitignore` before creating it.

**Request body**:

- `serviceAccount`: `name`, `displayName`, `description`.
- `clientConfiguration`:
  - `enforceContextID`: `true` requires a `ctx` claim in every JWT assertion. Use it when policies use `$ctx` row filters.
  - `enforceSignedDataTokens`: **Leave `false` for Flow Vault.** With `true`, every Flow Vault detokenize call from this service account is denied.
- `accountID`: Account ID.

Next, [assign a role](#post-assign-role---assign-a-role-to-members) to the service account (its ID is `clientID`).

Other operations: `GET /v1/serviceAccounts` (`list-service-accounts`), `GET /v1/serviceAccounts/{ID}` (`get-service-account`), `PATCH /v1/serviceAccounts/{ID}` (`update-service-account`), `DELETE /v1/serviceAccounts/{ID}` (`delete-service-account`). Keys: `/v1/serviceAccounts/{ID}/keys` (list, create, get, delete, and `PUT .../keys/{KeyID}/rotate`) and API keys: `/v1/serviceAccounts/{ID}/apikey` (list, create, get, delete, and `PUT .../apikey/{keyID}/rotate`). Rotate keys on a schedule.

---

## Authentication

## POST GET BEARER TOKEN - Exchange a service account JWT

**Endpoint**: `POST /v1/auth/sa/oauth/token`
**Operation**: `get-bearer-token`

Exchanges a JWT signed with the service account's private key for a short-lived bearer token. Always send it to the `tokenURI` from the credentials file (don't reconstruct the host), and set the JWT's `aud` to that same URL. This call needs no bearer token.

```bash
TOKEN_URI=$(jq -r .tokenURI sa-credentials.json)
curl -X POST "$TOKEN_URI" \
  -H "Content-Type: application/json" \
  -d '{
    "grant_type": "urn:ietf:params:oauth:grant-type:jwt-bearer",
    "assertion": "'"$SIGNED_JWT"'"
  }'
```

**Response**:

```json
{
  "accessToken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJzYTFhMmIzYzQifQ.c2lnbmF0dXJl",
  "tokenType": "Bearer"
}
```

**JWT claims** (sign with RS256 and the `privateKey`):

| Claim | Value |
| --- | --- |
| `iss` | `clientID` |
| `sub` | `clientID` |
| `key` | `keyID` |
| `aud` | `tokenURI` |
| `exp` | Expiry as a Unix timestamp, for example one hour from now |
| `ctx` | Optional. A string or JSON object (for example `{"owner_id": "user_123"}`) that `$ctx` row filters compare against. Required when `enforceContextID` is on |

**Request body**:

- `grant_type`*: `urn:ietf:params:oauth:grant-type:jwt-bearer`.
- `assertion`*: The signed JWT.
- `scope`: Limit the token to some of the service account's roles: `"role:<roleID1> role:<roleID2>"`.
- `subject_token`, `subject_token_type`, `requested_token_use` (`delegation` or `impersonation`): For delegated tokens; most integrations don't need them.

Skyflow's server-side SDKs can build and sign the JWT for you. Cache the bearer token and refresh it shortly before it expires.

## Token exchange (STS)

Token exchange lets an application trade a JWT from its own identity provider for a Skyflow bearer token, so it doesn't hold Skyflow service account keys.

1. Register the identity provider with `POST /v1/sts/config` (`create-sts-config`): `issuer`*, `audience`*, `publicKeyJWKURI`, `serviceAccountIDs`, `contextClaims` (claims copied into the Skyflow token's context), `name`, `description`, `accountID`. Manage configs with `GET /v1/sts/config`, `GET /v1/sts/config/{ID}`, `POST /v1/sts/config/{ID}` (update), and `DELETE /v1/sts/config/{ID}`.
2. Exchange a token:

```bash
curl -X POST "$FLOW_MANAGEMENT_URL/v1/auth/sts/token" \
  -H "Content-Type: application/json" \
  -d '{
    "grant_type": "urn:ietf:params:oauth:grant-type:token-exchange",
    "subject_token": "'"$EXTERNAL_IDP_JWT"'",
    "subject_token_type": "urn:ietf:params:oauth:token-type:jwt",
    "service_account_id": "'"$SERVICE_ACCOUNT_ID"'"
  }'
```

**Response**:

```json
{
  "accessToken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyQGV4YW1wbGUuY29tIn0.c2lnbmF0dXJl",
  "issuedTokenType": "urn:ietf:params:oauth:token-type:jwt",
  "tokenType": "Bearer"
}
```

See [Token exchange](https://docs.skyflow.com/docs/governance/token-exchange) for setup details.

---

## Users, workspaces, and accounts

These work like their classic counterparts, on `$FLOW_MANAGEMENT_URL`:

| Resource | Operations |
| --- | --- |
| Users | `GET /v1/users` (`list-users`), `POST /v1/users` (`create-user`), `GET`/`PATCH`/`DELETE /v1/users/{ID}` |
| Workspaces | `GET /v1/workspaces` (`list-workspaces`), `POST /v1/workspaces` (`create-workspace`), `GET`/`PATCH`/`DELETE /v1/workspaces/{ID}`, `GET /v1/workspaces/{ID}/members` (`list-workspace-members`) |
| Accounts | `GET /v1/accounts` (`list-accounts`), `GET`/`PATCH /v1/accounts/{ID}`, `GET /v1/accounts/{accountID}/regions` (`list-regions`), `GET /v1/resources` (`list-resources`) |

To find a workspace ID for vault creation:

```bash
curl -X GET "$FLOW_MANAGEMENT_URL/v1/workspaces" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID"
```

---

## Related documentation

- [Create and manage vaults](https://docs.skyflow.com/docs/flow-vault/manage-vaults)
- [Hash column data](https://docs.skyflow.com/docs/flow-vault/hashing)
- [Manage policies](https://docs.skyflow.com/docs/flow-vault/policies)
- [Manage roles](https://docs.skyflow.com/docs/flow-vault/roles)
- [Manage service accounts](https://docs.skyflow.com/docs/flow-vault/service-accounts)
- [Context-aware authorization](https://docs.skyflow.com/docs/governance/context-aware-auth)
- [Token exchange](https://docs.skyflow.com/docs/governance/token-exchange)
- [Flow Vault API reference](https://docs.skyflow.com/api/flow)
