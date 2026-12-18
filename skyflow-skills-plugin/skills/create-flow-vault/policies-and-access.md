# Flow Vault Access: Policies, Roles, Service Accounts

How identities get access to Flow Vault data, with request bodies checked against the published spec and the service's validation rules. All calls go to `$FLOW_MANAGEMENT_URL` with `Authorization: Bearer $SKYFLOW_BEARER_TOKEN` and `X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID`. The full operation reference is in [flow-vault-management-api.md](../call-rest-apis/flow-vault-management-api.md).

## The access model

```
policy (rules on columns, tables, token groups)
   │ assigned to
   ▼
role (custom role on the vault)
   │ assigned to
   ▼
member (service account or user) ──► bearer token ──► data API calls
```

- **Policies** decide what data an identity can touch and how it's redacted.
- **Roles** group identities. On Flow Vault, a role's data access comes only from its policies; don't use role `permissions` for data.
- **Service accounts** are machine identities. Your backend signs a JWT with the service account's key and exchanges it for a short-lived bearer token.

When a vault is created, Skyflow also creates system roles for it (including Vault Owner, Vault Editor, and Vault Viewer) with built-in plain-text policies. The creator holds Vault Owner, so the creator's own token can run the first round trip. Give every application its own service account, custom role, and least-privilege policy instead of a system role.

## Policy rules

Each rule in `ruleParams` has a `name` and exactly one of `columnRuleParams`, `tableRuleParams`, or `tokenGroupRuleParams`. Each of those needs `vaultID`, the target, `actions`, and `effect` (`ALLOW` or `DENY`).

| Rule | Target | Actions | Redaction | Row filter |
| --- | --- | --- | --- | --- |
| Column | `columns`: exactly **one** `"table.column"` (or `"table.*"` for all columns, with `plain_text` or `redacted` only) | `READ`, `CREATE`, `UPDATE`, `DELETE`, `ALL` | **Required** for `READ` or `ALL` with `ALLOW`; rejected on other actions | `READ` + `ALLOW` only |
| Table | `tableName`: one table | `CREATE`, `READ`, `UPDATE`, `DELETE`, `ALL` | None | `READ` + `ALLOW` only |
| Token group | `tokenGroups`: exactly **one** group (or `"*"`) | `DETOKENIZATION`, `TOKENIZATION`, `DELETE` (and token lookup; see below) | Optional, only on `DETOKENIZATION` + `ALLOW` | Not allowed |

Validation rules that trip people up:

- **One column per column rule, one token group per token-group rule.** Put two columns in one rule and the request fails. Write one rule per column.
- **Redactions are lowercase**: `plain_text`, `redacted`, or a custom redaction name. A custom redaction must be listed in the column's `redactions` (column rules) or the token group's `constraints.redactions` (token-group rules). Wildcard targets (`table.*`, `*`) accept only `plain_text` and `redacted`.
- `DENY` rules take no redaction and no row filter.
- `ALL` with a row filter is rejected; list the actions instead.
- `activated` defaults to `false`. An inactive policy grants nothing.
- What each data call needs:

| Call | Needs |
| --- | --- |
| Insert | `CREATE` on the columns written (a table rule is simplest) |
| Upsert onto an existing record | `CREATE` and `UPDATE` |
| Get, Query (selected columns) | `READ` on each column returned, with a redaction |
| Query (`WHERE` columns) | `READ` with `plain_text` on each filtered column |
| Update | `UPDATE` |
| Delete records | `DELETE` |
| File upload | `CREATE` (new record) or `UPDATE` (existing record) on the table |
| Detokenize | `DETOKENIZATION` on each token group |
| getTokens | Token lookup on each token group |

### Example: column reads with redaction, table writes, detokenize

A backend that writes customers, reads email in plain text and SSN masked, and detokenizes emails:

```bash
curl -X POST "$FLOW_MANAGEMENT_URL/v1/policies" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "onboarding_backend_access",
    "displayName": "Onboarding backend access",
    "description": "Write customers, read email and masked SSN, detokenize email",
    "resource": { "ID": "'"$VAULT_ID"'", "type": "VAULT" },
    "activated": true,
    "ruleParams": [
      {
        "name": "write_customers",
        "tableRuleParams": {
          "vaultID": "'"$VAULT_ID"'",
          "tableName": "customers",
          "actions": ["CREATE", "UPDATE"],
          "effect": "ALLOW"
        }
      },
      {
        "name": "read_email",
        "columnRuleParams": {
          "vaultID": "'"$VAULT_ID"'",
          "columns": ["customers.email"],
          "actions": ["READ"],
          "effect": "ALLOW",
          "redaction": "plain_text"
        }
      },
      {
        "name": "read_ssn_masked",
        "columnRuleParams": {
          "vaultID": "'"$VAULT_ID"'",
          "columns": ["customers.ssn"],
          "actions": ["READ"],
          "effect": "ALLOW",
          "redaction": "ssn_last4"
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

Response: `{"ID": "<policy ID>"}`. Save it as `POLICY_ID`.

## Row filters with `$ctx`

A row filter limits a rule to rows that match a condition, usually a value from the caller's bearer token (`ctx`). Use it to let each end user, tenant, or region see only their own records.

**Grammar** (anything else is rejected when you save the policy):

- `table.column = value`, where the table is the rule's table. Combine conditions with `AND` and parentheses.
- The column is `STRING`, `NUMBER`, or `BOOL`, supports exact match (not `NO_OPERATION`), and isn't transient.
- `value` is `$ctx` (string context), `$ctx.attribute` (JSON context), a quoted literal (`'eu'`), an unquoted number on a `NUMBER` column, or `true`/`false` on a `BOOL` column.
- A path inside a JSON column works only if the path is declared in the column's `inner`: `profiles.profile->'address'->>'city' = $ctx.city`.
- Not supported: `OR`, `NOT`, `!=`, `<`, `>`, `IN`, `LIKE`, `IS NULL`, functions, other tables' columns.

**Where filters apply**: Get, Query, and (when enabled for your account) Update and Delete. They're accepted on `READ` `ALLOW` column and table rules. They don't apply to detokenize or getTokens.

**ALLOW rules add up.** If any rule grants `READ` on a column without a filter, the filter on another rule doesn't hide anything. Put the same filter on **every** rule that grants the identity `READ` on that table.

### Example: each caller reads only their own customers

```bash
curl -X POST "$FLOW_MANAGEMENT_URL/v1/policies" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "own_customers_only",
    "displayName": "Own customers only",
    "description": "Read customers whose owner_id matches the ctx claim",
    "resource": { "ID": "'"$VAULT_ID"'", "type": "VAULT" },
    "activated": true,
    "ruleParams": [
      {
        "name": "read_own_rows",
        "tableRuleParams": {
          "vaultID": "'"$VAULT_ID"'",
          "tableName": "customers",
          "actions": ["READ"],
          "effect": "ALLOW",
          "rowFilter": "customers.owner_id = $ctx.owner_id"
        }
      },
      {
        "name": "read_own_email",
        "columnRuleParams": {
          "vaultID": "'"$VAULT_ID"'",
          "columns": ["customers.email"],
          "actions": ["READ"],
          "effect": "ALLOW",
          "redaction": "plain_text",
          "rowFilter": "customers.owner_id = $ctx.owner_id"
        }
      },
      {
        "name": "read_own_full_name",
        "columnRuleParams": {
          "vaultID": "'"$VAULT_ID"'",
          "columns": ["customers.full_name"],
          "actions": ["READ"],
          "effect": "ALLOW",
          "redaction": "plain_text",
          "rowFilter": "customers.owner_id = $ctx.owner_id"
        }
      }
    ]
  }'
```

The caller's JWT then carries `"ctx": {"owner_id": "user_123"}` (see [JWT with ctx](#bearer-tokens-for-a-service-account)). Behavior to expect:

- A record the filter excludes returns the same per-record `404` as a missing record.
- Get with `limit`/`offset` fails with 400 when a filter applies; page with Query instead.
- Comparisons are exact and case-sensitive. `NUMBER` columns compare as floats, so keep long numeric IDs in `STRING` columns and send them in `ctx` as strings.
- A missing `ctx` (or missing attribute) is treated as the empty string: on a `STRING` column it matches only empty values; on `NUMBER` or `BOOL` columns the request fails.
- The filter column doesn't need to be readable or returned.
- Turn on `enforceContextID` for service accounts that rely on row filters, so a token without `ctx` can't be issued.

## Token lookup for getTokens

`POST /v2/records/getTokens` needs token-lookup permission on each deterministic token group: a token-group rule with the action `TOKENLOOKUP` and `effect: ALLOW`, with no redaction. For example, a rule named `lookup_email` whose `tokenGroupRuleParams` has `vaultID`, `"tokenGroups": ["email_det_rtf"]`, `"actions": ["TOKENLOOKUP"]`, and `"effect": "ALLOW"`.

`TOKENLOOKUP` appears in the Flow Vault docs and in the built-in Vault Owner, Editor, and Viewer policies, but it isn't in the published policy action enum yet. Clients generated from the spec may refuse to send it; send the JSON directly. If the API rejects it, ask Skyflow to grant token lookup. It can't be granted on non-deterministic token groups, and it doesn't grant read or detokenize.

## Roles

Create a custom role on the vault, assign the policy to it, then assign the role to members.

```bash
curl -X POST "$FLOW_MANAGEMENT_URL/v1/roles" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "roleDefinition": {
      "name": "onboarding_backend",
      "displayName": "Onboarding backend",
      "description": "Service role for the onboarding backend",
      "levels": ["vault"]
    },
    "resource": { "ID": "'"$VAULT_ID"'", "type": "VAULT" }
  }'
```

- `levels` is one lowercase resource type: `["vault"]`. `"VAULT"` is rejected. You can omit `levels`.
- Leave `permissions` out. `records.*` permissions are rejected, and data access comes from policies.
- Save the returned `ID` as `ROLE_ID`.

Assign the policy to the role:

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

## Service accounts

Create the service account. The response contains the private key and API key **once**; write it straight to a gitignored file or secrets manager, not to the terminal or chat:

```bash
grep -qxF 'sa-credentials.json' .gitignore || echo 'sa-credentials.json' >> .gitignore
curl -s -X POST "$FLOW_MANAGEMENT_URL/v1/serviceAccounts" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "serviceAccount": {
      "name": "onboarding-backend",
      "displayName": "Onboarding backend",
      "description": "Writes and reads customer records"
    },
    "clientConfiguration": {
      "enforceContextID": false,
      "enforceSignedDataTokens": false
    },
    "accountID": "'"$SKYFLOW_ACCOUNT_ID"'"
  }' -o sa-credentials.json && chmod 600 sa-credentials.json
export SERVICE_ACCOUNT_ID=$(jq -r '.clientID' sa-credentials.json)
```

> **Keep `enforceSignedDataTokens` set to `false` for Flow Vault.** Flow Vault detokenize doesn't pass signed data tokens to policy evaluation, so with `true` every detokenize call from this service account is denied. Set `enforceContextID: true` if your policies use `$ctx` row filters.

Assign the role to the service account (its member ID is `clientID`):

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

## Bearer tokens for a service account

The backend builds a JWT, signs it with RS256 and the service account's `privateKey`, and exchanges it at the `tokenURI` from the credentials file. Claims:

| Claim | Value |
| --- | --- |
| `iss`, `sub` | `clientID` |
| `key` | `keyID` |
| `aud` | `tokenURI` (must equal the URL you post to) |
| `exp` | Unix time, for example now + 3600 |
| `ctx` | Optional. String (`"user_123"`) or JSON object (`{"owner_id": "user_123"}`) that row filters read as `$ctx` / `$ctx.owner_id` |

A minimal Node.js signer (requires `npm install jsonwebtoken`); run it server-side only:

```javascript
const fs = require("fs");
const jwt = require("jsonwebtoken");

const creds = JSON.parse(fs.readFileSync("sa-credentials.json", "utf8"));
const now = Math.floor(Date.now() / 1000);
const assertion = jwt.sign(
  { iss: creds.clientID, sub: creds.clientID, key: creds.keyID, aud: creds.tokenURI, exp: now + 3600, ctx: { owner_id: "user_123" } },
  creds.privateKey,
  { algorithm: "RS256" }
);

fetch(creds.tokenURI, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ grant_type: "urn:ietf:params:oauth:grant-type:jwt-bearer", assertion }),
})
  .then((r) => r.json())
  .then(({ accessToken }) => {
    // Hand accessToken to your API client; don't log it.
  });
```

Add `"scope": "role:<roleID>"` to the exchange body to limit the token to some of the service account's roles. Skyflow's server-side SDKs (`generateBearerToken` and equivalents) do the signing for you and accept a `ctx` option. Cache the token and refresh it before it expires.

## Token exchange (STS) overview

If your users already sign in with an identity provider, token exchange avoids distributing Skyflow keys:

1. Register the provider once: `POST /v1/sts/config` with `issuer`, `audience`, `publicKeyJWKURI`, the `serviceAccountIDs` allowed to be exchanged for, and optional `contextClaims` to copy into the Skyflow token's context.
2. At runtime, post the user's provider JWT to `POST /v1/auth/sts/token` with `grant_type: urn:ietf:params:oauth:grant-type:token-exchange`, `subject_token_type: urn:ietf:params:oauth:token-type:jwt`, and `service_account_id`.
3. Use the returned `accessToken` as the bearer token. Context claims flow into `$ctx` row filters.

Details: [Token exchange](https://docs.skyflow.com/docs/governance/token-exchange) and [flow-vault-management-api.md](../call-rest-apis/flow-vault-management-api.md#token-exchange-sts).

## Least-privilege checklist

- [ ] One service account per application and environment
- [ ] A custom role per application; no system roles for applications
- [ ] Column `READ` rules use the most redacted value the application can work with
- [ ] Detokenize granted only for the token groups the application must reveal
- [ ] Row filters on every `READ` rule when users must see only their own data, plus `enforceContextID`
- [ ] `enforceSignedDataTokens` left `false`
- [ ] Credentials file gitignored or in a secrets manager; keys rotated on a schedule

## Related documentation

- [Manage policies](https://docs.skyflow.com/docs/flow-vault/policies)
- [Manage roles](https://docs.skyflow.com/docs/flow-vault/roles)
- [Manage service accounts](https://docs.skyflow.com/docs/flow-vault/service-accounts)
- [Context-aware authorization](https://docs.skyflow.com/docs/governance/context-aware-auth)
- [API authentication](https://docs.skyflow.com/docs/fundamentals/api-authentication)
