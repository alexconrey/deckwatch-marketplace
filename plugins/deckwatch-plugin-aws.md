# deckwatch-plugin-aws

**Version:** 0.8.1 &nbsp;|&nbsp; **Author:** [alexconrey](https://github.com/alexconrey) &nbsp;|&nbsp; **Trust:** verified

A deckwatch plugin that provisions AWS infrastructure for Kubernetes applications
and wires it to them with **one IAM role and one ServiceAccount per application**
(IRSA). It runs as a WASM module inside deckwatch, calls AWS APIs directly, and
works in both commercial AWS and AWS GovCloud (US).

Source: [github.com/alexconrey/deckwatch-plugin-aws](https://github.com/alexconrey/deckwatch-plugin-aws)

---

## What it does

| AWS service | What the plugin does |
|---|---|
| **IAM** | Creates the application's workload role with a trust policy scoped to its ServiceAccount, and attaches one inline policy per resource |
| **RDS** (PostgreSQL, MySQL) | Creates an encrypted, private instance with IAM database auth and 14 days of automated backups, and creates the IAM database user |
| **S3** | Creates a bucket (public access blocked by default) and grants the workload object read/write |
| **SQS** | Creates a standard or FIFO queue and grants the workload send/receive |
| **Secrets Manager** | Creates an empty secret the workload can read and write (`SM_SECRET_ARN`), or grants read access to existing secrets |
| **ECR** | Grants image pull permissions |
| **AWS Backup** | Schedules extra RDS snapshots on a cron (optional) |

Resources are added from an application's page in deckwatch (or over MCP), or
with `*.deckwatch.io/*` annotations on a Deployment. Connection details reach the
application as environment variables (`DB_HOST`, `S3_BUCKET`, `QUEUE_URL`, …), and
the pods run as the application's ServiceAccount, so no static keys are stored in
the workload.

Removing a resource never destroys data without a way to get it back: RDS takes a
final snapshot, S3 buckets are kept, SQS queues with messages are kept, and secrets
keep a 30-day recovery window.

### Capabilities provided

| Capability ID | Description |
|---|---|
| `aws:iam-role` | IAM role created for this workload |
| `aws:service-account` | ServiceAccount with IRSA annotation applied |
| `aws:rds-connection` | RDS instance provisioned |
| `aws:s3-bucket` | S3 bucket provisioned |
| `aws:sqs-queue` | SQS queue provisioned |
| `aws:secret-access` | Secrets Manager access granted |
| `aws:ecr-pull` | ECR image pull granted |

Downstream plugins can declare `depends_on: ["aws:iam-role"]` to run after this
plugin and read its outputs.

---

## Prerequisites

- deckwatch with plugin support
- An EKS cluster with an IAM OIDC provider, for IRSA
- AWS credentials for the plugin itself (IRSA recommended), with the permissions
  listed in [Plugin IAM permissions](https://github.com/alexconrey/deckwatch-plugin-aws/blob/v0.8.1/docs/configuration.md#plugin-iam-permissions).
  The tagging permissions are required: every create call carries tags.
- For AWS Backup snapshots: an IAM role that `backup.amazonaws.com` can assume

---

## Installing via the deckwatch Marketplace

1. In the deckwatch UI, go to **Settings → Plugins → Marketplace**
2. Find the **AWS** plugin and click **Install**
3. deckwatch will prompt you to confirm the `allowed_hosts` list (see
   [Allowed hosts](#allowed-hosts))
4. After install, open the `aws` plugin under **Settings → Plugins** and fill in
   the configuration keys (see below)

The Marketplace install also pins the release's checksum (`sha256`), so deckwatch
refuses to load any binary other than the v0.8.1 `plugin.wasm`.

### Installing via Settings (direct)

Add the plugin to your plugin settings:

```json
{
  "name": "aws",
  "enabled": true,
  "source": {
    "type": "github",
    "repo": "alexconrey/deckwatch-plugin-aws",
    "ref": "v0.8.1",
    "path": "plugin.wasm",
    "use_release": true
  },
  "allowed_hosts": [
    "iam.amazonaws.com",
    "iam.us-gov.amazonaws.com",
    "sts.*.amazonaws.com",
    "rds.*.amazonaws.com",
    "*.s3.*.amazonaws.com",
    "sqs.*.amazonaws.com",
    "secretsmanager.*.amazonaws.com",
    "backup.*.amazonaws.com"
  ],
  "sha256": "3ae8be682fbae82bad4baf8ccf3ebf224b3f75a0991bb94b69fe1902b6e9d22a"
}
```

`sha256` is the SHA-256 of the v0.8.1 release's `plugin.wasm`. deckwatch checks the
download against it and refuses to load a binary that doesn't match.

---

## Allowed hosts

extism only lets the plugin reach hosts listed in its `allowed_hosts`. The catalog
pre-fills one pattern for each AWS endpoint the plugin calls, covering every region
in both partitions:

| Service | Pattern | Commercial (`us-east-1`) | GovCloud (`us-gov-west-1`) |
|---|---|---|---|
| IAM | `iam.amazonaws.com`, `iam.us-gov.amazonaws.com` | `iam.amazonaws.com` | `iam.us-gov.amazonaws.com` |
| STS (IRSA) | `sts.*.amazonaws.com` | `sts.us-east-1.amazonaws.com` | `sts.us-gov-west-1.amazonaws.com` |
| RDS | `rds.*.amazonaws.com` | `rds.us-east-1.amazonaws.com` | `rds.us-gov-west-1.amazonaws.com` |
| S3 (per-bucket hostnames) | `*.s3.*.amazonaws.com` | `<bucket>.s3.us-east-1.amazonaws.com` | `<bucket>.s3.us-gov-west-1.amazonaws.com` |
| SQS | `sqs.*.amazonaws.com` | `sqs.us-east-1.amazonaws.com` | `sqs.us-gov-west-1.amazonaws.com` |
| Secrets Manager | `secretsmanager.*.amazonaws.com` | `secretsmanager.us-east-1.amazonaws.com` | `secretsmanager.us-gov-west-1.amazonaws.com` |
| AWS Backup | `backup.*.amazonaws.com` | `backup.us-east-1.amazonaws.com` | `backup.us-gov-west-1.amazonaws.com` |

- To narrow the list, replace `*` with your region and leave out the services you
  don't use.
- S3 requests use virtual-hosted style (`<bucket>.s3.<region>.amazonaws.com`), so the
  S3 entry needs the leading `*.`.
- If you set `IAM_ENDPOINT`, or `AWS_ENDPOINT_URL` (testing only), add that host as
  well.

---

## Configuration

Set the following keys in the plugin's `config`. The
[config reference](https://github.com/alexconrey/deckwatch-plugin-aws/blob/v0.8.1/docs/configuration.md#config-reference)
lists every key, including the RDS defaults and endpoint overrides.

| Key | Default | Description |
|---|---|---|
| `AWS_REGION` | `us-east-1` | Region for API calls and provisioned resources. `us-gov-*` selects the GovCloud partition. |
| `OIDC_PROVIDER_ARN` | *(none)* | ARN of the cluster's IAM OIDC provider. **Required for IRSA:** without it, workload roles get an empty trust policy and pods can't assume them. |
| `ROLE_PATH` | `/deckwatch-plugin/` | IAM path for every role the plugin creates. Scope the plugin's IAM permissions to it. |
| `RESOURCE_NAME_PREFIX` | *(empty)* | Prepended to the names of new SQS queues, secrets and S3 buckets, so the plugin's IAM policy can be scoped to `<prefix>*`. Existing resources keep their names. |
| `RESOURCE_TAGS` | *(empty)* | Tags applied to every managed resource, as `Key=Value` pairs separated by commas or newlines. |
| `BUCKET_PREFIX` | *(empty)* | **Deprecated:** use `RESOURCE_NAME_PREFIX`. |

### Credentials

The plugin resolves AWS credentials on every call, in this order:

1. **IRSA (recommended):** `AWS_ROLE_ARN` and `AWS_IDENTITY_TOKEN`, exchanged for
   temporary credentials with STS `AssumeRoleWithWebIdentity`. To use deckwatch's own
   IRSA identity, add these to the plugin's settings:

   ```json
   {
     "inherit_env_keys": ["AWS_ROLE_ARN", "AWS_REGION"],
     "inherit_env_file_keys": { "AWS_IDENTITY_TOKEN": "AWS_WEB_IDENTITY_TOKEN_FILE" }
   }
   ```

2. **Static keys:** `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`, plus an optional
   `AWS_SESSION_TOKEN`.

---

## Annotations and resources

The plugin acts on annotations under `aws.deckwatch.io/`, `rds.deckwatch.io/`,
`s3.deckwatch.io/`, `sqs.deckwatch.io/`, `ecr.deckwatch.io/` and
`secretsmanager.deckwatch.io/`, and offers `rds`, `s3`, `sqs` and `secretsmanager`
resources under **Add resource**. The
[resources and annotations reference](https://github.com/alexconrey/deckwatch-plugin-aws/blob/v0.8.1/docs/resources.md)
lists every annotation, form field, injected environment variable and naming
default.

---

## Plugin outputs

Downstream plugins can read the following keys from `ctx.plugin_outputs["aws"]`:

| Key | Description |
|---|---|
| `role_arn` | Workload role ARN (empty if role creation failed) |
| `service_account_name` | `<app>-aws-sa` |
| `rds_endpoint`, `db_status` | RDS hostname and status, when RDS is enabled |
| `s3_bucket` | Full bucket name (prefix applied) |
| `queue_url` | SQS queue URL |
| `sm_secret_arn` | ARN of the created secret |

---

## Upgrading

Read the *Upgrade notes* in the plugin's
[CHANGELOG](https://github.com/alexconrey/deckwatch-plugin-aws/blob/v0.8.1/CHANGELOG.md)
before you change `ref`, and update `sha256` in the same save.

- **From 0.7.x or earlier:** 0.8.0 needs new IAM permissions for the plugin's role,
  including the required tagging permissions, and changes existing resources on
  reconcile. Back up first as described in
  [Upgrading the plugin](https://github.com/alexconrey/deckwatch-plugin-aws/blob/v0.8.1/docs/operations.md#upgrading-the-plugin),
  and upgrade straight to 0.8.1.
- **From a version before 0.8.0:** refresh each S3, SQS and Secrets Manager resource
  once after upgrading, so it gets the IAM policy those versions didn't attach.

---

## Changelog

### v0.8.1
- Reconciles skip AWS writes when nothing changed
- `RESOURCE_NAME_PREFIX` also names new S3 buckets; `BUCKET_PREFIX` is deprecated
- Setting `RESOURCE_NAME_PREFIX` no longer renames existing queues, secrets or buckets

### v0.8.0
- `RESOURCE_NAME_PREFIX` and `RESOURCE_TAGS`; every managed resource is tagged
- Apps can write the secrets the plugin creates for them (`PutSecretValue`)
- Removing a resource keeps its data recoverable and cleans up IAM
- RDS keeps 14 days of automated backups by default
- Provisioning S3, SQS and Secrets Manager now grants the workload access; GovCloud ARN fixes

### v0.7.0 – v0.7.2
- `provision()` creates the workload role for RDS IAM auth, and a bootstrap Job
  creates the IAM database user

### v0.6.0
- One IRSA ServiceAccount per application (`<app>-aws-sa`); MCP tuning fields

### v0.5.0
- SQS, ECR and Secrets Manager
- IRSA trust policy scoped to the workload's ServiceAccount via `OIDC_PROVIDER_ARN`

### v0.3.0 – v0.4.0
- `provision()` export with `rds` and `s3` resources; errors reported in results
- GovCloud S3 virtual-hosted addressing

Earlier versions are listed in the plugin's
[CHANGELOG](https://github.com/alexconrey/deckwatch-plugin-aws/blob/v0.8.1/CHANGELOG.md).
