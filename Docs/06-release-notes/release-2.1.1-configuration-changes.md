# Release 2.1.1 — Configuration Changes

This page lists every configuration-level change introduced since **Release 2.1.0**, organised by component. Each table marks an item as **Added**, **Removed**, or **Modified** so a participant already running Release 2.1.0 can see exactly what to review before upgrading.

This page covers **configuration and deployment surface only** (Helm values, pipeline and workflow inputs, secrets, endpoints, config JSON keys, values overlays). For narrative descriptions of each change, see the linked configuration guide for that component.

---

## Table of Contents

- [Shared DPN](#shared-dpn)
- [DPN Vault Service and TLS Prerequisite Pipeline](#dpn-vault-service-and-tls-prerequisite-pipeline)
- [DPN Authentication Service](#dpn-authentication-service)
- [DPN Health Monitoring Service](#dpn-health-monitoring-service)
- [DPN Federator Certificate Manager](#dpn-federator-certificate-manager)
- [DPN Federator Gateway](#dpn-federator-gateway)
- [DPN REST Federator Gateway](#dpn-rest-federator-gateway)
- [DPN Data Pipelines](#dpn-data-pipelines)
- [DPN File Scan Service](#dpn-file-scan-service)
- [Upgrade Checklist](#upgrade-checklist)

---

## Shared DPN

See [Set Up a Shared DPN](../07-shared-dpn-architecture/01-shared-dpn-setup.md).

| Change | Item | Details |
|--------|------|---------|
| Added | `shared-*` pipelines (`shared-vault-https-cd`, `shared-vault-load-bundle-cd`, `shared-vault-approle-setup-cd`, `shared-certificate-manager-cd`, `shared-federator-cd`, `shared-rest-federator-cd`, `shared-demo-runner-client-cd`), plus `shared-*-rollback` and `shared-*-uninstall-cd` pipelines | New Azure DevOps pipelines under `.pipelines/azure-pipelines/cd-pipelines/shared-dpn/` of each component repository. They deploy only the `-0N` releases and never touch the primary. The deploy pipelines run pre-deployment checks (overlay names and placeholders, `helm lint`, dry-run) and a Vault wiring check, and stop if any instance fails |
| Added | `totalDpnCount` pipeline parameter | Total DPNs **including the primary** (`2` deploys instance `02`; `3` deploys `02` and `03`). Must be the same in every run. Other inputs: `ServiceConnection`, `environment`, `dpnCluster` / `dpncluster` / `cluster` (name differs per repository), `imageTag` (required on all deploy pipelines except the Vault ones), `vaultImageTag` (`shared-vault-https-cd`, default `1.16`) |
| Added | Per-instance `values-<env>-<cluster>-0N.yaml` overlays | Small overlay next to each primary values file, layered as `-f values-<env>-<cluster>.yaml -f values-<env>-<cluster>-0N.yaml`. Example overlays exist for the dev and test environments. Component repositories and charts: `vault-https`, `certificate-manager`, `dpn-platform`, `dpn-rest-federator`, `dpn-redis`, `dpn-demo-runner-client` |
| Added | Per-LOE identity keys in the overlays | Unique DSM client ID (`oauth2.clientId`, `federatorServer.idp.clientId`, `federatorClient.idp.clientId`, `restFederatorServer.idp.clientId`, `job.idp.clientId`), certificate subject (`cert.subject.cn`, `cert.subject.altNames`) and AppRole `roleId` (Certificate Manager, federator, REST federator, demo runner client). `loadBalancerIP` is left `""` in the overlays so the primary's IP is not inherited |
| Added | New secrets and Key Vault entries per instance | Key Vault `VAULT-TOKEN-0N` and `VAULT-APPROLE-SECRET-ID-0N` (AppRole secret-id expires after 355 days); Secret `certificate-manager-0N-secrets`; ConfigMap `dpn-certificate-manager-0N-config`; Azure DevOps Secure Files `bootstrap-0N.key`, `certificate-0N.pem`, `ca-chain-0N.pem`; run artifacts `shared-vault-init-output` and `shared-dpn-approle-role-ids` |
| Modified | Shared Vault name | Shared Vaults are now named `dpn-vault-https-0N` (release `vault-https-0N`, PVC `dpn-vault-https-0N-data`, Service alias `service.aliasEnabled: false`). Set through the Vault `fullnameOverride`. Certificate Manager, federator, REST federator and demo runner client point at it through `vault.uri` / `vaultConfig.uri` |
| Modified | Per-instance federator ConfigMaps | Each shared federator now gets its own server and client ConfigMaps (for example `dpn-federator-server-2-common-config`), so it no longer overwrites the primary's. Do not set the ConfigMap names in the overlay — `shared-federator-cd` sets them. The demo runner client uses `job.clientProperties.configMapName` (`dpn-rest-federator-client-2-properties`) |
| Modified | DPN Portal `charts/dpn-portal/values-dpn01.yaml` (`dpn-health-monitoring-service`) | For each shared instance, add `https://dpn-federator-client-N-external.ns-dpn-01.svc.cluster.local:8085/` and `https://dpn-vault-https-0N-lb.ns-dpn-01.svc.cluster.local:8200` to `otherUiUrls`, and add the tiles **GRPC Gateway Client N** (Gateway) and **Certification Vault Service N** (Security). Re-run the portal CD pipeline |
| Modified | Keycloak `charts/keycloak/scripts/configure-keycloak.sh` (`dpn-authentication-service`) | Define `KC_UI_HOST_FEDERATOR_CLIENT_N` (default `dpn-federator-client-N-external.ns-dpn-01.svc.cluster.local:8085`) and add `https://<host>/*` to `redirectUris` and `https://<host>` to `webOrigins` of `dpn-service-client`. Re-run the Keycloak CD pipeline |

> **Azure DevOps only:** the `shared-*` pipelines and the `-0N` secure-file and Key Vault naming are documented for Azure DevOps. No equivalent GitHub Actions workflows (AWS or Azure GHA) are described in the guide.

> **Cross-repo dependency:** the Certificate Manager must be deployed before the federator, REST federator and demo runner client pipelines. These read ConfigMap `dpn-certificate-manager-0N-config` and fail if their client ID or `roleId` differ from it. The overlays must use the same client ID and `roleId` in all four files for an instance.

---

## DPN Vault Service and TLS Prerequisite Pipeline

See [Configure DPN Vault Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/01-configure-dpn-vault-service.md) and [Common DPN Configuration](../03-dpn-application-deployment/aws-gha-beta/02-configuration/00-common-dpn-configuration.md) (AWS GHA).

| Change | Item | Details |
|--------|------|---------|
| Modified | `dpn-gha-tls-cd.yaml` → `dpn-gha-tls-cd.yml` (AWS) | Workflow file renamed. Update any scripts, documentation or tooling that reference the old file name |
| Modified | `VAULT_KEY` → `BOOTSTRAP_KEY` (AWS) | The GitHub secret used by `dpn-gha-vault-load-bundle-cd.yaml` now holds the contents of `bootstrap.key` (was `vault.key`). The DSM bootstrap CSR is published as `certs/bootstrap.csr` (was `certs/vault.csr`). Set it with `gh secret set BOOTSTRAP_KEY --env aws-<environment>-<cluster> < bootstrap.key` |
| Modified | `DPN_TLS_CLIENT_P12_PASSWORD` target file (AWS) | Now protects `dpn-client.p12` (was `dsm-client.p12`) |
| Modified | GitHub Environment for `dpn-gha-tls-cd.yml` and `dpn-gha-vault-load-bundle-cd.yaml` (AWS) | With `cloud: aws` these two workflows run in the cloud-prefixed Environment `aws-<environment>-<cluster>`, not `<environment>-<cluster>`. Define `DPN_TLS_*`, `BOOTSTRAP_KEY`, `CERTIFICATE_PEM` and `CA_CHAIN_PEM` under that name (or at repository level) |
| Modified | `targetNamespace` input of the TLS workflow (AWS) | Now also accepts `ns-dpn-dp-01` (data pipeline namespace), in addition to `ns-dpn-01` and `ns-dpn-health-01`. Run once per namespace that needs its own `dpn-tls` copy |
| Modified | `runVaultInit` input of `dpn-gha-vault-https-cd.yaml` (AWS) | Still defaults to `true` and is safe to re-run; it now also waits for Vault, initialises it if needed and waits for auto-unseal before enabling KV v2 and audit logging |

---

## DPN Authentication Service

See [Configure DPN Authentication Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/02-configure-dpn-authentication-service.md) (AWS GHA).

| Change | Item | Details |
|--------|------|---------|
| Modified | `cloudProvider: aws` on `dpn-keycloak-service-lb` (AWS) | The chart now renders `aws-load-balancer-type: "external"`, `aws-load-balancer-nlb-target-type: "ip"` and `aws-load-balancer-scheme: "internal"`, giving an internal NLB. Requires the AWS Load Balancer Controller. The AWS values files must keep `cloudProvider: aws` (the chart default is `azure`) |
| Modified | `service.loadBalancer.loadBalancerIP` (AWS) | Ignored when `cloudProvider: aws` (neither the Azure annotation nor `spec.loadBalancerIP` is rendered). Keep it `""` on EKS |
| Added | `KC_UI_HOST_JAEGER_PROXY`, `KC_UI_HOST_PERSES_PROXY`, `KC_UI_HOST_OPENSEARCH_DASHBOARDS_PROXY` (AWS) | `configure-keycloak.sh` now also registers the `oauth2-proxy` gateway hosts (defaults `dpn-oauth2-proxy-jaeger`, `-perses`, `-osd` in `ns-dpn-health-01`) as redirect URIs and web origins on `dpn-service-client` |

---

## DPN Health Monitoring Service

See [Configure DPN Health Monitoring Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/03-configure-dpn-health-monitoring-service.md) (AWS GHA).

| Change | Item | Details |
|--------|------|---------|
| Added | **Validate Required Secrets** job in `dpn-gha-health-monitoring-cd-install.yaml` (AWS) | Runs before Kafka and fails the run if `tls-auth-secret` (`KEYSTORE_PASSWORD`, `TRUSTSTORE_PASSWORD`) is missing in `ns-dpn-health-01`, or if any of `ADMIN_PASSWORD`, `KIBANASERVER_PASSWORD`, `DATAWRITER_PASSWORD` is missing under `dpn/<environment>-<cluster>/opensearch/` in Secrets Manager |
| Modified | `charts/thanos/objstore-aws.yaml` and `dpn-mon-storage-connection-string` (AWS) | Set the Thanos S3 bucket name (replace the `thanos-bucket name` placeholder) and give Prometheus' ServiceAccount an IRSA role with access to it. The Prometheus workflow now creates the `dpn-mon-storage-connection-string` Secret (key `objstore.yml`) itself, so it no longer needs to be pre-created |
| Modified | `otelImageRepository`, `portalImageRepository` inputs (AWS) | Now resolved relative to the config JSON's `IMAGE_REGISTRY` rather than a fixed `ghcr.io/energy-dsi/`. Kafka/ZooKeeper images still come from the values file (`dev-*` files use the `ghcr.io/energy-dsi/1.0.1/` sub-path, `test-*` files `ghcr.io/energy-dsi/`) |
| Modified | Prometheus and Thanos exposure (AWS) | No gateway: an internal NLB in the `test-*` values and `ClusterIP` only in `dev-*` values |

---

## DPN Federator Certificate Manager

See [Configure DPN Certificate Manager](../03-dpn-application-deployment/aws-gha-beta/02-configuration/04-configure-dpn-certificate-manager.md) (AWS GHA).

| Change | Item | Details |
|--------|------|---------|
| Added | **Check tls-auth-secret Exists** step in `dpn-gha-certificate-manager-cd.yaml` (AWS) | The workflow now fails early (before Helm) if `tls-auth-secret` is missing from the namespace. Run `dpn-gha-tls-cd.yml` first |
| Modified | `cert.subject.altNames` (AWS) | Should also include the load-balancer DNS name when clients reach the node through it (the shipped `dev-dpn01` values file appends its NLB hostname) |

---

## DPN Federator Gateway

See [Configure DPN Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/05-configure-dpn-federator-gateway.md) (AWS GHA).

| Change | Item | Details |
|--------|------|---------|
| Added | `imagePullSecret` (AWS) | Chart value attached to every pod (empty by default; the checked-in AWS values files set `ghcr-pull-secret`). Keep it in step with the `ghcr-pull-secret` created in the namespace |
| Added | `tls-auth-secret` check in `dpn-gha-federator-cd` (AWS) | The workflow fails early if `tls-auth-secret` lacks non-empty `KEYSTORE_PASSWORD` or `TRUSTSTORE_PASSWORD` in `NAMESPACE` |
| Modified | `serverImageRepository`, `clientImageRepository` inputs (AWS) | Image path is now taken relative to the config JSON's `IMAGE_REGISTRY` rather than a fixed `ghcr.io/energy-dsi/`. Leave blank to use the values file |
| Modified | `federatorClient.storage.aws.bucket` and the Server bucket (AWS) | Both buckets must exist before deployment; neither is created by the workflow. The Client bucket is the File Scan inbound bucket. No S3 credential secrets are used on AWS (IRSA only) |

---

## DPN REST Federator Gateway

See [Configure DPN REST Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md) (AWS GHA).

| Change | Item | Details |
|--------|------|---------|
| Removed | `dpn-gha-rest-federator-role-id-creation.yaml`, `scripts/vault/setup-approle.sh`, `scripts/vault/rest-federator-policy.hcl` (AWS) | The **DPN CD - REST Federator Role ID Creation (AWS Vault AppRole Setup)** workflow no longer exists. The `rest-federator` AppRole is now provisioned manually in Vault: enable `approle`, write a policy with read/list on `pki-client/data/node-net/client/*` and `pki-client/metadata/node-net/client/*` plus read on `sys/mounts`, and create role `rest-federator` (reference `token_ttl=1h`, `token_max_ttl=4h`, non-expiring `secret_id`) |
| Modified | `dpn/<environment>-<cluster>/rest-federator/VAULT_APPROLE_ROLE_ID` and `VAULT_APPROLE_SECRET_ID` (AWS) | You now store both values in Secrets Manager yourself before the first deploy. `secretsManager.secretPrefix` must stay `dpn/<environment>-<cluster>/rest-federator`. The CD workflow only reads the `role-id` and syncs the `secret-id` into the pod. To rotate, update the Secrets Manager value, re-run `dpn-gha-rest-federator-cd.yaml` and restart the pod |
| Added | `imagePullSecret` (AWS) | Name of the image pull Secret on the gateway and demo runner pods (`ghcr-pull-secret`). Leave empty to skip `imagePullSecrets` (for example when images come from ECR through the node role). `ghcr-pull-secret` is now a listed prerequisite in `NAMESPACE` |
| Added | `demoRunnerServer.vault.*` (AWS) | New Vault client settings for `dpn-demo-runner-server`: `uri`, `truststorePath`, `authMethod`, `appRole.mountPath`, `appRole.renewalIntervalSeconds`, `appRole.secretIdSecretName` / `secretIdSecretKey` (`dpn-rest-federator-server-secrets` / `VAULT_APPROLE_SECRET_ID`), `tlsEnabled`, `tlsBasePath`, `tlsKeystoreAlias`. The truststore password comes from `dpn/<environment>-<cluster>/demo-runner-server/VAULT_TRUSTSTORE_PASSWORD` |
| Modified | `restFederatorServer.vault.appRole.roleId` fallback (AWS) | The value in the AWS values files (and the demo runner server and client values files) is only a fallback and goes stale when the AppRole is re-provisioned. Always deploy through the CD workflow, which overrides it from Secrets Manager |

> **Cross-repo dependency:** the demo runner server reads its AppRole `secret-id` from the REST Federator's CSI-synced Secret, so the REST Federator release must be deployed first, in the same namespace.

---

## DPN Data Pipelines

See [Configure DPN Data Pipelines](../03-dpn-application-deployment/aws-gha-beta/02-configuration/07-configure-dpn-data-pipelines.md) (AWS GHA).

| Change | Item | Details |
|--------|------|---------|
| Modified | Consumer stage and target S3 buckets (AWS) | Not created by `dpn-gha-self-service-cd.yaml`: create them before the first deploy. Stage: `dpn-<environment>-<cluster-no>-dp-consumer-stage-<account-id>-<region>` (the File Scan outbound bucket). Target: `dp-consumer-target-<environment>-<cluster-no>-<account-id>-<region>`. Set both as `srcContainerName` and `targetContainerName` in `blueprints/consumer/file/extractor/charts/values.yaml`. Producer data product buckets are still created from the Self-Service UI |
| Modified | IRSA role `dpn-data-pipeline` policy (AWS) | Replaced the single `arn:aws:s3:::*` statement. Now: read on the raw and stage buckets; read, write and delete on the target, `dp-consumer-trfm` and `dpn-self-service-dpconfig` buckets; and a `ProducerDataProductBuckets` statement (`s3:CreateBucket`, `s3:DeleteBucket`, `s3:ListBucket`, `s3:GetBucketLocation`, object access) scoped to bucket names ending `-stage` or `-target`. Without it a new producer pod exits with `AccessDenied … s3:CreateBucket` |
| Modified | `dpn-tls` in `ns-dpn-dp-01` (AWS) | Can now be created directly by running `dpn-gha-tls-cd.yaml` with `targetNamespace: ns-dpn-dp-01`, instead of copying from `ns-dpn-01` |

> **Known gap:** S3 bucket names are global across AWS accounts, so a data product name already used in another environment or account (for example the same name in dev-01 and dev-02) fails with `BucketAlreadyExists`. Use a distinct product name per environment.

---

## DPN File Scan Service

See [Configure DPN File Scan Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/08-configure-dpn-file-scan-service.md) (AWS GHA).

| Change | Item | Details |
|--------|------|---------|
| Modified | `FILESCAN_SOURCE_BUCKET`, `FILESCAN_DEST_BUCKET` (AWS) | Neither `dpn-gha-file-scan-prerequisites-cd.yaml` nor `dpn-gha-file-scan-cd.yaml` creates the buckets: create them first. Inbound: `dp-consumer-raw-<environment>-<cluster-no>-<account-id>-<region>`. Outbound: `dpn-<environment>-<cluster-no>-dp-consumer-stage-<account-id>-<region>` (also the data pipeline stage bucket). Use the same names in the Step1 IAM policy placeholders |
| Added | `imagePullSecret` (AWS) | Set to `ghcr-pull-secret`; the Deployment adds it as `imagePullSecrets` when set |
| Added | `IMAGE_REGISTRY` and `EFS_FILESYSTEM_ID` config JSON keys (AWS) | `dpn-gha-file-scan-cd.yaml` now also reads `IMAGE_REGISTRY` (only when its `imageRepository` input is set). `EFS_FILESYSTEM_ID` is shared with other components and not read by this service. The prerequisites workflow also fails if **any** value in the JSON still starts with `<` |
| Modified | `serviceAccount.create`, `serviceAccount.name`, `serviceAccount.irsaRoleArn` (AWS) | `create` defaults to `false` in the chart and must be `true` on AWS. The IRSA trust policy must be scoped to `system:serviceaccount:<namespace>:<name>`. `irsaRoleArn` is set as the `eks.amazonaws.com/role-arn` annotation |
| Modified | `keyvault.otelOauthClientSecretName` (AWS) | `OTEL_OAUTH_CLIENT_SECRET` is now read from the `dpn-keycloak-secrets` Kubernetes secret (key `KC_SERVICE_CLIENT_SECRET`) in the namespace, not from Secrets Manager. The `KC_SERVICE_CLIENT_SECRET` entry under `dpn/<environment>-<cluster>/file-scan-service/` is no longer needed, and the IRSA `secretsmanager` policy no longer needs to cover it |
| Added | `tls-auth-secret` check in `dpn-gha-file-scan-cd.yaml` (AWS) | Fails early if `tls-auth-secret` (key `TRUSTSTORE_PASSWORD`) is missing from the namespace |

---

## Upgrade Checklist

For an organisation moving from Release 2.1.0:

1. **All AWS GHA deployments**: update any references to `dpn-gha-tls-cd.yaml` to `dpn-gha-tls-cd.yml`. Rename the `VAULT_KEY` GitHub secret to `BOOTSTRAP_KEY` (contents of `bootstrap.key`) and define it, together with `DPN_TLS_*`, `CERTIFICATE_PEM` and `CA_CHAIN_PEM`, in the Environment `aws-<environment>-<cluster>` (or at repository level) before the next TLS or Vault bundle run. This is **mandatory** if you re-run either workflow.
2. **Pre-deployment secret checks (AWS)**: the Certificate Manager, Federator Gateway and File Scan CD workflows now fail early if `tls-auth-secret` is missing. No action if the TLS workflow has already run; otherwise run `dpn-gha-tls-cd.yml` first. For Health Monitoring, confirm the three OpenSearch passwords exist in Secrets Manager.
3. **REST Federator Gateway (AWS)**: there is no longer a Role ID Creation workflow. For an existing environment nothing changes if the `rest-federator` AppRole and its Secrets Manager entries already exist. For a new environment, provision the AppRole manually and store `VAULT_APPROLE_ROLE_ID` and `VAULT_APPROLE_SECRET_ID` before the first deploy. Ensure `ghcr-pull-secret` exists in the namespace, or set `imagePullSecret` empty.
4. **Data Pipelines and File Scan (AWS)**: create the inbound, outbound (stage) and consumer target buckets yourself if they do not exist; the workflows do not create them. If you rely on the old broad `arn:aws:s3:::*` policy on `dpn-data-pipeline`, review it against the new scoped policy before replacing it. Optional for existing environments whose buckets and policy already work.
5. **File Scan (AWS)**: if you set `keyvault.otelOauthClientSecretName`, confirm `dpn-keycloak-secrets` (key `KC_SERVICE_CLIENT_SECRET`) exists in the File Scan namespace; the Secrets Manager copy is no longer used.
6. **Keycloak (AWS)**: confirm `cloudProvider: aws` is set in your environment values file. On the next deploy the Keycloak LoadBalancer Service gets the internal-NLB annotations, which may recreate the load balancer, so plan for a brief address change. The AWS Load Balancer Controller must be installed.
7. **Health Monitoring (AWS)**: set the Thanos bucket in `charts/thanos/objstore-aws.yaml` and grant Prometheus' ServiceAccount an IRSA role for it. Optional if you keep a manually created `dpn-mon-storage-connection-string` and do not redeploy Prometheus.
8. **Azure GHA and Azure ADO (non-shared)**: no configuration changes were identified in the 2.1.0 → 2.1.1 documentation diff; no action required.
9. **Shared DPN (Azure DevOps, optional)**: only if you are adding further LOEs to an existing DPN. Create the `-0N` overlays, upload the `-0N` secure files, run the `shared-*` pipelines in the order given in the [guide](../07-shared-dpn-architecture/01-shared-dpn-setup.md) with the same `totalDpnCount` every time, and update the DPN Portal `values-dpn01.yaml` and Keycloak `configure-keycloak.sh`. A single-instance DPN needs no action.

---

## Review Notes

| Review Date | Last Reviewed By | Status | Version |
|-------------|-------------------|--------|---------|
| — | — | Draft — pending DSI Assurance review | V0.1.0 |
