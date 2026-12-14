# Datastore Setup for Pipelines

Pipelines read from and write to datastores you own. Set up access before you create the pipeline; most failed first runs are access problems.

| Datastore | Object in the pipeline | You provide |
|---|---|---|
| Amazon S3 | `s3Bucket: {name, region, assumedRoleARN}` | An IAM role Skyflow can assume |
| SFTP server | `ftpServer: {transferProtocol: "SFTP", plainText or encrypted}` | Host, port, username, and a password or SSH key |

SFTP is the only file-transfer protocol (FTPS isn't supported). For other storage, such as Google Cloud Storage, contact Skyflow.

---

## Amazon S3

Pipelines reach your bucket by assuming a role in your AWS account (cross-account role assumption). The trust policy limits who can assume the role, and the external ID ties it to your Skyflow account.

### 1. Create the permissions policy

Scope the role to one bucket and grant only what pipelines need: listing the bucket, and reading and writing objects. Cover **both** the bucket ARN and the object ARN (`/*`). A policy with only the bucket ARN lets the run list files but fail to read or write them.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListBucket",
      "Effect": "Allow",
      "Action": ["s3:ListBucket", "s3:GetBucketLocation"],
      "Resource": "arn:aws:s3:::acme-skyflow-inbound"
    },
    {
      "Sid": "ReadWriteObjects",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:AbortMultipartUpload"],
      "Resource": "arn:aws:s3:::acme-skyflow-inbound/*"
    }
  ]
}
```

The Skyflow docs show a broader `"Action": "s3:*"` policy. Prefer the least-privilege version above (it doesn't let the role delete the bucket or change its policy); if a test run fails with an access error you can't otherwise explain, compare against the docs policy with your Skyflow contact. A source-only bucket can drop `s3:PutObject` and `s3:AbortMultipartUpload`.

Using one bucket for source and another for destination? Either list both buckets (each with and without `/*`) in one role, or create a role per bucket and use each role's ARN on the matching datastore.

If the bucket uses SSE-KMS encryption with a customer-managed key, AWS also requires the role to have `kms:Decrypt`, `kms:Encrypt`, and `kms:GenerateDataKey` on that key, and the key policy must allow the role.

### 2. Create the trust policy

Get the Skyflow principal ARN for your region and environment from Skyflow support (the docs show it as Skyflow's `pipeline-user` IAM user). Set `sts:ExternalId` to **your Skyflow account ID**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SkyflowPipelinesAssumeRole",
      "Effect": "Allow",
      "Principal": {
        "AWS": "<SKYFLOW_PRINCIPAL_ARN>"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "<YOUR_SKYFLOW_ACCOUNT_ID>"
        }
      }
    }
  ]
}
```

Replace both placeholders before saving. Don't leave the external ID out: it's what stops another Skyflow account from using your role.

### 3. Create the role

With the AWS CLI (or the IAM console), save the two policies above as `trust-policy.json` and `s3-policy.json`, then:

```bash
aws iam create-role \
  --role-name skyflow-pipelines-access \
  --assume-role-policy-document file://trust-policy.json

aws iam put-role-policy \
  --role-name skyflow-pipelines-access \
  --policy-name skyflow-pipelines-s3 \
  --policy-document file://s3-policy.json

aws iam get-role --role-name skyflow-pipelines-access --query 'Role.Arn' --output text
```

### 4. Send Skyflow the role details

Contact Skyflow support with:

- The role ARN (for example `arn:aws:iam::123456789012:role/skyflow-pipelines-access`)
- The bucket name and region
- Your Skyflow account ID and vault ID

Skyflow enables its side of the trust relationship. Until it confirms, runs fail with access errors even if your policies are correct.

### 5. Reference the bucket

```json
{
  "dataFormat": "CSV",
  "fileNameRegexes": ["inbound/cards/.*\\.csv$"],
  "s3Bucket": {
    "name": "acme-skyflow-inbound",
    "region": "us-west-2",
    "assumedRoleARN": "arn:aws:iam::123456789012:role/skyflow-pipelines-access"
  }
}
```

S3 path rules:

- Source patterns match from the start of the object key, which has **no leading slash**: `inbound/cards/.*\\.csv$` in JSON.
- A destination takes one entry, the output prefix: `"fileNameRegexes": ["tokenized/"]`. Output objects keep the source file's base name (`tokenized/cards_2026-12-14.csv`), unless you set `reportOptions.exportDirectoryTrim`.

---

## SFTP servers

### Plaintext credentials

```json
{
  "dataFormat": "CSV",
  "fileNameRegexes": ["/home/skyflow/inbound/customers_.*\\.csv$"],
  "ftpServer": {
    "transferProtocol": "SFTP",
    "plainText": {
      "hostname": "sftp.acme.example",
      "port": "22",
      "username": "skyflow",
      "password": "<SFTP_PASSWORD>"
    }
  }
}
```

Rules:

- `transferProtocol` is always `"SFTP"`. `port` is a **string**.
- `hostname`, `port`, `username`, and **exactly one** of `password` or `sshKeyID` are required.
- Every `fileNameRegexes` entry, on source and destination, must be an **absolute path starting with `/`**. On a source, the directory part must be a literal, existing directory (the pipeline walks it recursively and matches each file's full path against the pattern); put regex syntax only in the file-name part.
- A destination takes one entry, the output directory: `"/home/skyflow/outbound"`.
- Skyflow stores the credentials and never returns the username or password on GET. To rotate a password, use update-pipeline with `username` and the new `password`.
- `skyflowHosted` is no longer supported; use your own server.
- If the server only accepts connections from known IP addresses, ask Skyflow which addresses to allow.

**SSH key authentication**: set `sshKeyID` instead of `password`. It must reference an SSH key registered to your Skyflow account; the published key-management API creates only PGP keys, so ask Skyflow to provision the SSH key and give you its ID and public key to install on the server.

Build bodies that contain secrets from environment variables, not literals typed into chat or committed to a repo:

```bash
export SFTP_PASSWORD="<read from your secret manager>"
```

### Encrypted SFTP credentials

When a third party owns the SFTP server, they can send you credentials encrypted to your PGP key instead of plaintext:

1. Create a Skyflow-generated PGP key (it has a private key) and give the third party its `publicKey` ([PGP keys](#pgp-keys)).
2. They encrypt, ASCII-armored, a JSON document with `hostname`, `port`, `username`, and `password`:

```json
{
  "hostname": "sftp.partner.example",
  "port": "2222",
  "username": "acme-feed",
  "password": "x3C2rhLB4KbbYjjPgm936T"
}
```

3. In the datastore, set `encryptionProtocol: "PGP"`, `encryptionKeyID` to that key, and pass the armored message as `ftpServer.encrypted.encryptedCredentials`. Skyflow decrypts it with the same key at create time and validates the contents.

```json
{
  "dataFormat": "CSV",
  "fileNameRegexes": ["/outbound/acme/settlement_.*\\.csv\\.pgp$"],
  "encryptionProtocol": "PGP",
  "encryptionKeyID": "a1b2c3d4e5f60718293a4b5c6d7e8f90",
  "ftpServer": {
    "transferProtocol": "SFTP",
    "encrypted": {
      "encryptedCredentials": "-----BEGIN PGP MESSAGE-----\n\nhQIMA0xexampleciphertext\n-----END PGP MESSAGE-----"
    }
  }
}
```

The datastore's `encryptionKeyID` does double duty: on a source it also decrypts the files, so the same key must fit both. Armored messages contain line breaks; build the body with `jq --arg creds "$(cat creds.json.asc)"` rather than pasting.

---

## PGP keys

PGP keys belong to the account and are referenced by ID from any pipeline. Roles: Pipeline Manager, Vault Owner, or Account Admin. Key material always goes inside `pgpKey`; anything at the top level other than `encryptionProtocol` is ignored, and Skyflow then generates a new pair instead of using your key. Endpoint reference: [pipelines-api.md](../call-rest-apis/pipelines-api.md#pgp-encryption-keys).

| Goal | Create the key with | Use it on |
|---|---|---|
| Partners send you encrypted files | `{"encryptionProtocol": "PGP"}`: Skyflow generates the pair and returns `publicKey`. Send that public key to the partner | `source.encryptionProtocol: "PGP"` + `source.encryptionKeyID` |
| Files are encrypted to a key you already own | `pgpKey.privateKey` (ASCII-armored, passphrase-protected) + `pgpKey.passphrase` | `source` |
| You send encrypted output to a partner | `pgpKey.publicKey` set to the partner's public key | `destination.encryptionProtocol: "PGP"` + `destination.encryptionKeyID`. Output files get a `.pgp` suffix |
| Partner-owned SFTP credentials | Skyflow-generated pair | `ftpServer.encrypted` on that datastore |

Create a Skyflow-generated key:

```bash
curl -X POST "$MANAGEMENT_URL/v1/accounts/$SKYFLOW_ACCOUNT_ID/pipelines/encryptionKeys" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "encryptionProtocol": "PGP"
  }'
```

Upload a partner's public key (`jq` escapes the armored key's line breaks):

```bash
jq -n --arg pub "$(cat partner-public.asc)" \
  '{encryptionProtocol: "PGP", pgpKey: {publicKey: $pub}}' |
curl -X POST "$MANAGEMENT_URL/v1/accounts/$SKYFLOW_ACCOUNT_ID/pipelines/encryptionKeys" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d @-
```

Upload your own private key (keep the passphrase in an environment variable):

```bash
jq -n --arg key "$(cat my-private.asc)" --arg pass "$PGP_PASSPHRASE" \
  '{encryptionProtocol: "PGP", pgpKey: {privateKey: $key, passphrase: $pass}}' |
curl -X POST "$MANAGEMENT_URL/v1/accounts/$SKYFLOW_ACCOUNT_ID/pipelines/encryptionKeys" \
  -H "Authorization: Bearer $SKYFLOW_BEARER_TOKEN" \
  -H "X-SKYFLOW-ACCOUNT-ID: $SKYFLOW_ACCOUNT_ID" \
  -H "Content-Type: application/json" \
  -d @-
```

Save each returned `ID`. Check a key with GET: `hasPrivateKey: true` means it can decrypt (usable on a source); a public key is required to encrypt (usable on a destination).

### Rotate and retire keys

1. **Before `validBeforeTime`**, rotate: `PUT /v1/accounts/{accountID}/pipelines/encryptionKeys/{ID}/rotate` with the same body shape as create. The key ID stays the same, so pipelines need no change.
2. For a Skyflow-generated key, rotation produces a **new public key**. Send it to every partner that encrypts files for you, and have them switch before your next run, or their files won't decrypt.
3. For an uploaded key, send the new material in `pgpKey`.
4. To retire a key, first update or delete every pipeline that references it (update-pipeline can swap `encryptionKeyID` on datastores created with encryption), then `DELETE /v1/accounts/{accountID}/pipelines/encryptionKeys/{ID}`.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Run fails with an S3 access or permission error | Check the policy has both `arn:aws:s3:::<bucket>` and `arn:aws:s3:::<bucket>/*`; the trust policy principal is the ARN Skyflow gave you; `sts:ExternalId` equals your Skyflow account ID; and Skyflow has confirmed the role is enabled |
| S3 run lists no files | Source patterns must not start with `/` for S3; check the prefix and escape dots |
| Create fails: SFTP file name regex malformed | SFTP patterns must start with `/` |
| Create fails: SFTP credentials | Provide `hostname`, `port` (string), `username`, and exactly one of `password` or `sshKeyID` |
| Create fails decrypting SFTP credentials | The credentials must be encrypted to the public key of the datastore's `encryptionKeyID`, and that key must have a private key |
| Inbound files fail to decrypt | The source key has no private key, or the sender used an old public key after rotation |
| Partner can't open output | The destination key must be the partner's public key; output files end in `.pgp` |

## Related documentation

- [run-pipelines skill](SKILL.md)
- [Pipelines API reference](../call-rest-apis/pipelines-api.md)
- [Use S3 as a source or destination](https://docs.skyflow.com/docs/workflows/pipelines/s3) (sign-in required)
- [AWS: cross-account resource access in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies-cross-account-resource-access.html)
