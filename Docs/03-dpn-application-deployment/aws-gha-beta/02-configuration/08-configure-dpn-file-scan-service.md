# DPN File Scan Service Configuration 

This section describes how to configure and deploy the **DPN File Scan Service** on AWS. The AWS path uses **Amazon GuardDuty Malware Protection for S3** to scan inbound files, and the service consumes GuardDuty's scan-result events from an **SNS → SQS** fan-out rather than polling a scan API directly.

---

## Table of Contents

- [Overview](#overview)
- [Step1: Prepare IAM Role for the Service](#step1-prepare-iam-role-for-the-service)
- [Step2: AWS Resource Setup (SNS/SQS/GuardDuty)](#step2-aws-resource-setup-snssqsguardduty)
- [Step3: Configure File Scan Deployment Workflow](#step3-configure-file-scan-deployment-workflow)
  - [Step3a: Configure Environment JSON File](#step3a-configure-environment-json-file)
- [Step4: Configure Helm Chart Files](#step4-configure-helm-chart-files)
- [Step5: Configure Secrets](#step5-configure-secrets)
- [Review Notes](#review-notes)

---

## Overview

The DPN File Scan Service is a FastAPI application that runs as a single EKS Deployment. GuardDuty Malware Protection scans every object landed in the inbound ("raw"/quarantine) S3 bucket; on completion it publishes a scan-result event to an SNS topic, which fans out to an SQS queue the service long-polls. For files scanned clean, the service copies the object to the outbound ("stage") bucket and deletes it from the inbound bucket; for files flagged with threats, the object is copied to the quarantine bucket (`env.quarantineBucket`), deleted from inbound, and a `malicious_files` metric is incremented.

**Deployment and part of the AWS prerequisite setup both use pipelines.** `dpn-gha-file-scan-cd.yaml` deploys this service via Helm. `dpn-gha-file-scan-prerequisites-cd.yaml` also runs on `cloud: aws`: it creates the IRSA role (`dpn-file-scan-service-secrets-role`) and seeds the two Secrets Manager entries (`FILESCAN_CLIENT_ID`/`FILESCAN_CLIENT_SECRET`, with a `REPLACE_ME` placeholder value on first creation) and verifies the SNS→SQS→GuardDuty wiring — but it does **not** create the SNS topic, SQS queue, or GuardDuty Malware Protection plan themselves. The SNS/SQS/GuardDuty setup in [Step2](#step2-aws-resource-setup-snssqsguardduty) stays a required manual step regardless.

**CD Workflow**

Both workflows, and the service's Helm chart:

| Workflow | Display name | File | Purpose |
|---|---|---|---|
| Main deploy | **DPN CD - File Scan Service** | `.github/workflows/dpn-gha-file-scan-cd.yaml` | Builds nothing itself — deploys the already-built container image via Helm (release `dpn-file-scan-service`, chart `charts/file-scan-service`) |
| Prerequisites | **DPN CD - File Scan Prerequisites** | `.github/workflows/dpn-gha-file-scan-prerequisites-cd.yaml` | On `cloud: aws`, creates the IRSA role and seeds the Secrets Manager entries above, and verifies (but does not create) the SNS/SQS/GuardDuty wiring |

Both take the `environment` (`dev`/`test`, default `dev`), `cluster` (`dpn01`/`dpn02`, default `dpn01`) and `cloud` (default `aws`) inputs, run under the GitHub Environment `<environment>-<cluster>` on a self-hosted runner labelled `[self-hosted, vmss]`, and log in through the `.github/actions/cloud-login` composite action (OIDC into the shared hub role `oidc_github_runner_hub`, then role-chaining into the target account's `oidc_github_runner_admin` role — no AWS secret is needed, but that role and its trust must exist). The prerequisites workflow's remaining inputs (`containerName`, `serviceBusNamespace`, `serviceBusResourceGroup`, `serviceBusTopicName`, `eventGridResourceGroup`, `eventGridTopicResourceGroup`, `eventGridCustomTopicName`) are Azure-only and optional — they are ignored on `cloud: aws`, so leave them blank (or at their defaults).

---

## Step1: Prepare IAM Role for the Service

The File Scan Service requires an IAM role (via IRSA — IAM Roles for Service Accounts) for its pod, granting only what it needs:

| Action | Resource | Purpose |
|---|---|---|
| `s3:GetObject`, `s3:GetObjectTagging`, `s3:DeleteObject`, `s3:ListBucket` | `<inbound-bucket>` and `<inbound-bucket>/*` | Read the scanned object (and its GuardDuty scan-result tag) to copy it out, then remove it from inbound once handled |
| `s3:GetObject`, `s3:PutObject`, `s3:PutObjectTagging`, `s3:ListBucket` | `<outbound-bucket>` and `<outbound-bucket>/*` | Write the clean copy |
| `s3:PutObject` | `<quarantine-bucket>/*` | Write the quarantined copy of a malicious object before it is removed from inbound |
| `sqs:GetQueueUrl`, `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:GetQueueAttributes` | the scan-results SQS queue | Resolve the queue URL, long-poll and acknowledge scan-result events |
| `secretsmanager:GetSecretValue`, `secretsmanager:DescribeSecret` | `arn:aws:secretsmanager:<region>:<account-id>:secret:dpn/<environment>-<cluster>/file-scan-service/*` | Lets the AWS Secrets Store CSI driver read `FILESCAN_CLIENT_ID`/`FILESCAN_CLIENT_SECRET` for this ServiceAccount |

The role's trust policy must allow `sts:AssumeRoleWithWebIdentity` from the EKS cluster's OIDC provider, scoped to `system:serviceaccount:<namespace>:dpn-file-scan-service`.

Trust policy (`trust-policy.json`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<account-id>:oidc-provider/oidc.eks.<region>.amazonaws.com/id/<oidc-provider-id>"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.eks.<region>.amazonaws.com/id/<oidc-provider-id>:aud": "sts.amazonaws.com",
          "oidc.eks.<region>.amazonaws.com/id/<oidc-provider-id>:sub": "system:serviceaccount:ns-dpn-01:dpn-file-scan-service"
        }
      }
    }
  ]
}
```

Permission policy (`dpn-file-scan-service-permissions.json`), matching the table above:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["secretsmanager:GetSecretValue", "secretsmanager:DescribeSecret"],
      "Resource": "arn:aws:secretsmanager:<region>:<account-id>:secret:dpn/<environment>-<cluster>/file-scan-service/*"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:GetObjectTagging", "s3:DeleteObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::<inbound-bucket>",
        "arn:aws:s3:::<inbound-bucket>/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:PutObjectTagging", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::<outbound-bucket>",
        "arn:aws:s3:::<outbound-bucket>/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject"],
      "Resource": "arn:aws:s3:::<quarantine-bucket>/*"
    },
    {
      "Effect": "Allow",
      "Action": ["sqs:GetQueueUrl", "sqs:ReceiveMessage", "sqs:DeleteMessage", "sqs:GetQueueAttributes"],
      "Resource": "arn:aws:sqs:<region>:<account-id>:<scan-results-queue>"
    }
  ]
}
```

To create the role manually instead of using the prerequisites workflow:

```bash
aws iam create-role \
  --role-name dpn-file-scan-service-secrets-role \
  --assume-role-policy-document file://trust-policy.json

aws iam put-role-policy \
  --role-name dpn-file-scan-service-secrets-role \
  --policy-name dpn-file-scan-service-permissions \
  --policy-document file://dpn-file-scan-service-permissions.json
```

No AWS access key/secret is configured directly — the container relies on the IRSA role attached to its ServiceAccount, falling back to boto3's default credential chain.

> **Note:** `dpn-gha-file-scan-prerequisites-cd.yaml` (run with `cloud: aws`) can create this role for you — idempotently, under the fixed name `dpn-file-scan-service-secrets-role`, with the inline policy `dpn-file-scan-service-permissions` — with the trust policy and permissions above already attached (bucket and queue names come from `FILESCAN_SOURCE_BUCKET`, `FILESCAN_DEST_BUCKET` and `FILESCAN_SQS_QUEUE_NAME` in the config JSON). On re-run it updates the trust policy and permissions of the existing role. The workflow's inline policy covers only the inbound and outbound buckets, not the quarantine bucket, so add the quarantine `s3:PutObject` statement above to the role yourself. Set `serviceAccount.irsaRoleArn` in [Step4](#step4-configure-helm-chart-files) to the resulting ARN (printed at the end of the step) either way.

## Step2: AWS Resource Setup (SNS/SQS/GuardDuty)

**Create the inbound, outbound and quarantine S3 buckets first.** Neither `dpn-gha-file-scan-prerequisites-cd.yaml` nor `dpn-gha-file-scan-cd.yaml` creates them; the prerequisites workflow assumes the inbound and outbound buckets already exist, and nothing reads the quarantine bucket name from the config JSON (it is only the `env.quarantineBucket` Helm value). The inbound bucket is the one GuardDuty scans (`FILESCAN_SOURCE_BUCKET`), and the outbound bucket receives the clean copy (`FILESCAN_DEST_BUCKET`). The outbound bucket is also the data pipeline's consumer *stage* bucket, so create it here and the data pipeline reuses it. Bucket names are global across AWS, so use the `<account-id>`/`<region>` suffix:

```bash
AWS_REGION=<region>        # must not be us-east-1 (it rejects LocationConstraint)
ACCOUNT_ID=<account-id>
ENV=<environment>          # dev / test
NN=<cluster-no>            # 01 / 02

create_bucket() {
  aws s3api create-bucket --bucket "$1" --region "$AWS_REGION" \
    --create-bucket-configuration LocationConstraint="$AWS_REGION"
  aws s3api put-public-access-block --bucket "$1" \
    --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
  aws s3api put-bucket-encryption --bucket "$1" \
    --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
}

# Inbound (raw/quarantine): GuardDuty scans it, the Federator Client writes to it
create_bucket "dp-consumer-raw-${ENV}-${NN}-${ACCOUNT_ID}-${AWS_REGION}"

# Outbound (stage): clean files are copied here, the data pipeline consumer reads from it
create_bucket "dpn-${ENV}-${NN}-dp-consumer-stage-${ACCOUNT_ID}-${AWS_REGION}"

# Quarantine: files GuardDuty flags as malicious are copied here (env.quarantineBucket)
create_bucket "dpn-${ENV}-${NN}-dp-consumer-quarantine"
```

Put the two names in `FILESCAN_SOURCE_BUCKET` and `FILESCAN_DEST_BUCKET` in the config JSON ([Step3a](#step3a-configure-environment-json-file)), and in the `<inbound-bucket>` / `<outbound-bucket>` placeholders of the Step1 policy; put the quarantine bucket name in `env.quarantineBucket` ([Step4](#step4-configure-helm-chart-files)) and the `<quarantine-bucket>` placeholder. Check: `aws s3api head-bucket --bucket <bucket-name>` returns no error.

Create the SNS topic and SQS queue GuardDuty publishes scan results to, and subscribe the queue to the topic. The names below are the `dev-dpn01` ones; use the same names for `FILESCAN_SNS_TOPIC_NAME` and `FILESCAN_SQS_QUEUE_NAME` in the environment config file `.github/config/aws/<environment>-<cluster>.json` (e.g. `.github/config/aws/dev-dpn01.json` — see [Step3a](#step3a-configure-environment-json-file) for all `FILESCAN_*` keys) and for `env.sqsQueueName` in the Helm values:

```bash
TOPIC_ARN=$(aws sns create-topic --name dpn-dev-01-guardduty-findings2 --query TopicArn --output text)

QUEUE_URL=$(aws sqs create-queue --queue-name dpn-dev-01-file-scan-results2 --query QueueUrl --output text)
QUEUE_ARN=$(aws sqs get-queue-attributes --queue-url "$QUEUE_URL" --attribute-names QueueArn --query Attributes.QueueArn --output text)

aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol sqs --notification-endpoint "$QUEUE_ARN"

# Allow SNS to publish to the queue
aws sqs set-queue-attributes --queue-url "$QUEUE_URL" --attributes '{
  "Policy": "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",\"Principal\":{\"Service\":\"sns.amazonaws.com\"},\"Action\":\"sqs:SendMessage\",\"Resource\":\"'"$QUEUE_ARN"'\",\"Condition\":{\"ArnEquals\":{\"aws:SourceArn\":\"'"$TOPIC_ARN"'\"}}}]}"
}'
```

Then enable GuardDuty Malware Protection for S3 on the inbound bucket (console or `aws guardduty create-malware-protection-plan`). GuardDuty has no SNS setting: it publishes each scan result as an event on the account's default **EventBridge** bus, so an EventBridge rule is required to forward those events to the SNS topic, as follows.

**1. Allow EventBridge to publish to the topic.** Without this the rule's SNS target is silently rejected:

```bash
aws sns set-topic-attributes --topic-arn "$TOPIC_ARN" --attribute-name Policy --attribute-value '{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "AllowEventBridgePublish",
    "Effect": "Allow",
    "Principal": {"Service": "events.amazonaws.com"},
    "Action": "sns:Publish",
    "Resource": "'"$TOPIC_ARN"'",
    "Condition": {"ArnEquals": {"aws:SourceArn": "arn:aws:events:<region>:<account-id>:rule/dpn-dev-01-guardduty-findings2"}}
  }]
}'
```

**2. Create the EventBridge rule** (named after the topic) that matches this bucket's GuardDuty scan results, and target the topic:

```bash
aws events put-rule --name dpn-dev-01-guardduty-findings2 --region <region> --event-pattern '{
  "source": ["aws.guardduty"],
  "detail-type": ["GuardDuty Malware Protection Object Scan Result"],
  "detail": {"s3ObjectDetails": {"bucketName": ["<inbound-bucket>"]}}
}'

aws events put-targets --rule dpn-dev-01-guardduty-findings2 --region <region> \
  --targets "Id=SendFileScanResultsToSNS,Arn=$TOPIC_ARN"
```

Scan results then flow GuardDuty → EventBridge rule → SNS topic → SQS queue → File Scan Service. The service reads the event's `detail.scanStatus`, `detail.scanResultDetails.scanResultStatus` and `detail.s3ObjectDetails` (bucket and object key). If a scan result never reaches the queue, check the rule, its SNS target and the topic policy first.

> **Note:** Organisation must set up soft-delete/object retention on the malicious-object handling at the bucket/lifecycle level per your organisation's policy — the service itself does not enable bucket versioning or retention.

> **Note:** Once this is provisioned, `dpn-gha-file-scan-prerequisites-cd.yaml` (run with `cloud: aws`) can verify the topic, subscription, queue policy, and GuardDuty detector/plan against the `FILESCAN_SNS_TOPIC_NAME`/`FILESCAN_SQS_QUEUE_NAME` values in the config JSON below — it only checks this wiring, it does not create it. Its "Verify SNS Topic and Subscription" step fails if there is no **confirmed** subscription from the topic to the queue; the GuardDuty step only reports the Malware Protection plans and does not fail on their content.

---

## Step3: Configure File Scan Deployment Workflow

Organisations should prepare a `.github/config/aws/<environment>-<cluster>.json` file per environment/cluster where the file scan service is deployed. Both workflows read this file (`PARAMETERS_FILE`) and export every key into the job environment.

```text
dpn-file-scan-service/
└── .github/
    └── config/
        └── aws/
            └── <environment>-<cluster>.json     # e.g. dev-dpn01.json
```

### Step3a: Configure Environment JSON File

| Key | Purpose | Example (`dev-dpn01`) |
|---|---|---|
| `AWS_REGION` | Region the S3/SNS/SQS resources live in | `eu-west-2` |
| `AWS_ACCOUNT_ID` | AWS account ID | `<account-id>` |
| `EKS_CLUSTER` | Name of your EKS cluster | `<eks-cluster-name>` |
| `NAMESPACE` | Target namespace | `ns-dpn-01` |
| `IMAGE_REGISTRY` | Base registry URL | `ghcr.io/energy-dsi` |
| `FILESCAN_SOURCE_BUCKET` | S3 bucket GuardDuty scans (source/raw uploads) | `dp-consumer-raw-dev-01-<account-id>-<region>` |
| `FILESCAN_DEST_BUCKET` | S3 bucket clean files are copied to | `dpn-dev-01-dp-consumer-stage-<account-id>-<region>` |
| `FILESCAN_SNS_TOPIC_NAME` | The SNS topic name created in [Step2](#step2-aws-resource-setup-snssqsguardduty) (same value) — a **name**, not an ARN; the chart derives the ARN itself | `dpn-dev-01-guardduty-findings2` |
| `FILESCAN_SQS_QUEUE_NAME` | The SQS queue name created in [Step2](#step2-aws-resource-setup-snssqsguardduty) (same value) — a **name**, not a URL | `dpn-dev-01-file-scan-results2` |

> The four `FILESCAN_*` keys are used only by `dpn-gha-file-scan-prerequisites-cd.yaml` (its "Validate Required Values (AWS)" step fails if any is empty). The deploy workflow `dpn-gha-file-scan-cd.yaml` uses `AWS_REGION`, `AWS_ACCOUNT_ID`, `EKS_CLUSTER`, `NAMESPACE` and `IMAGE_REGISTRY` (the last only when its `imageRepository` input is set); the bucket and queue names the running service uses come from the Helm values file ([Step4](#step4-configure-helm-chart-files)), so keep the two in sync. The prerequisites workflow also fails if **any** value in the JSON file still starts with `<` (an unreplaced placeholder such as `<account-id>`).
>
> The same JSON file is shared with other components, so it also carries keys this service does not read (e.g. `OAUTH2_PROXY_EXTERNAL_URL`, `EFS_FILESYSTEM_ID`) — leave those as they are.

> **No `KEY_VAULT_NAME` or IRSA-role-ARN key in this JSON file.** The IAM permissions come entirely from the IRSA role already attached to the ServiceAccount ([Step1](#step1-prepare-iam-role-for-the-service)), which this config file does not need to reference — there is no `FILESCAN_IRSA_ROLE_ARN`-style key. This component's real AWS config file also carries no `KEY_VAULT_NAME` entry at all: nothing in its GitHub Actions workflow reads one.

---

## Step4: Configure Helm Chart Files

Set the parameters below in your environment/cluster's values file. The CD workflow sets `CHART_LOCATION=charts/file-scan-service` and resolves `VALUES_FILE=charts/file-scan-service/values/aws/<environment>-<cluster>.yaml` from the `environment`/`cluster`/`cloud` inputs you select at runtime.

```text
dpn-file-scan-service/
└── charts/
    └── file-scan-service/
        ├── values.yaml                              <- Reference file; do not edit directly
        └── values/
            └── aws/
                └── <environment>-<cluster>.yaml     <- Your environment overrides
```

The following values to be modified in that file

| Item | Value |
|---|---|
| cloudProvider | Must be `aws` (the chart default is `azure`) — selects the AWS SecretProviderClass and the AWS-only environment variables below |
| image:repository | `ghcr.io/energy-dsi/dpn-file-scan-service` |
| image:tag | Leave `""` — the workflow sets it from its required `imageTag` input (`--set image.tag=<imageTag>`); the workflow also sets `namespace` from `NAMESPACE` in the config JSON |
| imagePullSecret | `ghcr-pull-secret` — the Deployment adds it as `imagePullSecrets` when set (see the installation guide, Step3b) |
| serviceAccount.create | Chart default `false`; set `true` on AWS. Renders the IRSA-annotated ServiceAccount (`serviceaccount.yaml`) and sets the Deployment's `serviceAccountName` (AWS only) |
| serviceAccount.name | ServiceAccount name (chart default `dpn-file-scan-service`); the IRSA trust policy must be scoped to `system:serviceaccount:<namespace>:<name>` |
| serviceAccount.irsaRoleArn | ARN of the IRSA role from [Step1](#step1-prepare-iam-role-for-the-service) — set as the `eks.amazonaws.com/role-arn` annotation |
| env.awsRegion | AWS region the S3/SQS resources live in |
| env.sourceBucket | S3 bucket GuardDuty scans (inbound). Passed to the container as `S3_BUCKET_INBOUND` |
| env.destBucket | S3 bucket clean files are copied to (outbound). Passed to the container as `S3_BUCKET_OUTBOUND` |
| env.quarantineBucket | S3 bucket malicious files are copied to before removal from inbound (chart default `""`; e.g. `dpn-dev-01-dp-consumer-quarantine`). Passed to the container as `S3_BUCKET_QUARANTINE` |
| env.sqsQueueName | The **plain queue name** (not the queue URL) from [Step2](#step2-aws-resource-setup-snssqsguardduty) — the app resolves the URL itself via `boto3`'s `get_queue_url`. Passed to the container as `SQS_QUEUE` |
| env.cloudprovidertype | `AWS`. Passed to the container as `CLOUD_PROVIDER_TYPE` |
| env.otelEndpoint | OTel collector's OTLP endpoint (passed as `OTEL_EXPORTER_OTLP_ENDPOINT`), e.g. `https://dpn-otel-collector.ns-dpn-health-01.svc.cluster.local:4318` |
| env.otelOauthTokenEndpointUrl | Keycloak token endpoint used to authenticate OTLP exports as `dpn-service-client`, e.g. `https://dpn-keycloak.ns-dpn-01.svc.cluster.local:8443/realms/dpn-realm/protocol/openid-connect/token` |
| keyvault.otelOauthClientSecretName | Set to `KC_SERVICE_CLIENT_SECRET` (as in the provided AWS values files) to inject `OTEL_OAUTH_CLIENT_SECRET`; on AWS the value is read from the existing `dpn-keycloak-secrets` Kubernetes secret (key `KC_SERVICE_CLIENT_SECRET`) in the namespace, not from Secrets Manager. Leave empty to disable OTLP OAuth |

> Optionally, `env.truststorePath` gates whether the chart mounts the `dpn-tls` OTLP truststore volume at all — leave it unset for an environment with no `dpn-tls` secret provisioned. The provided AWS values files set it (and `env.otelExporterCertificate`) to `/etc/secrets/truststore.jks`. Independently of this, the Deployment always reads `TRUSTSTORE_PASSWORD` from the shared `tls-auth-secret` (key `TRUSTSTORE_PASSWORD`), created by **DPN CD - Prerequisite Pipeline (AWS Universal TLS) #1** (`dpn-gha-tls-cd.yaml`), so that secret must exist in the namespace. The CD workflow's "Check tls-auth-secret Exists" step fails the run early (before the Helm deploy) if the secret or key is missing — re-run the TLS workflow against the environment in that case.

---

## Step5: Configure Secrets

The service's OAuth client credentials can now be sourced from **AWS Secrets Manager** instead, via the AWS Secrets Store CSI driver:

| Parameter | Purpose | Example |
|-----------|---------|---------|
| secretsManager.enabled | Use the AWS Secrets Store CSI driver instead of Key Vault | `true` |
| secretsManager.secretPrefix | Secrets Manager path prefix holding `FILESCAN_CLIENT_ID` and `FILESCAN_CLIENT_SECRET` | `dpn/<environment>-<cluster>/file-scan-service` |

When `secretsManager.enabled: true`, both `FILESCAN_CLIENT_ID` and `FILESCAN_CLIENT_SECRET` must already exist under `secretsManager.secretPrefix` before the first deploy, and the IRSA role from [Step1](#step1-prepare-iam-role-for-the-service) must additionally grant `secretsmanager:GetSecretValue` on that prefix. The AWS SecretProviderClass only mounts these two objects (aliased `FILESCAN-CLIENT-ID` and `FILESCAN-CLIENT-SECRET`). When `keyvault.otelOauthClientSecretName` is set, `OTEL_OAUTH_CLIENT_SECRET` is read directly from the `dpn-keycloak-secrets` Kubernetes secret (key `KC_SERVICE_CLIENT_SECRET`) in the namespace, so nothing needs to be created for it under this prefix. All provided AWS values files set `secretsManager.enabled: true`; the Deployment always mounts the `dpn-file-scan-service-kv-secrets` SecretProviderClass, which on `cloudProvider: aws` is only rendered when `secretsManager.enabled: true`, so do not leave it at the chart default `false` on AWS.

> **Note:** `dpn-gha-file-scan-prerequisites-cd.yaml` (run with `cloud: aws`) can create both `FILESCAN_CLIENT_ID`/`FILESCAN_CLIENT_SECRET` entries under `dpn/<environment>-<cluster>/file-scan-service/` for you if they don't already exist — it seeds each with a `REPLACE_ME` placeholder value, which must be updated with the real credential before the service relies on it. It leaves an existing secret's value untouched.
---

## Review Notes

| Review Date | Last Reviewed By | Status | Semver Version (Major.Minor.Patch) |
|-------------|------------------|--------|----------|
| Sep-2026 | DSI Assurance   | Final  | V1.0.0 |
| Oct-2026 | DSI Assurance   | Final  | V1.1.0 |
| Dec-2026 | DSI Assurance   | Final  | V1.1.1 |
