# Release 2.1.1 — Configuration Changes

This page lists every configuration-level change introduced since **Release 2.1.0**, organised by component. Each table marks an item as **Added**, **Removed**, or **Modified** so a participant already running Release 2.1.0 can see exactly what to review before upgrading.

This page covers **configuration and deployment surface only** (Helm values, pipeline and workflow inputs, secrets, endpoints, config JSON keys, values overlays). For narrative descriptions of each change, see the linked configuration guide for that component. Where a value changed, Details shows `old` → `new`. The **Type** column is one of `Helm value`, `Chart template`, `Config JSON`, `Workflow` (GitHub Actions), `Pipeline` (Azure DevOps), `Secret`, `IAM / infra` or `Script`.

---

## Table of Contents

- [Shared DPN](#shared-dpn)
- [DPN Vault Service and TLS Prerequisite Pipeline](#dpn-vault-service-and-tls-prerequisite-pipeline)
- [DPN Authentication Service](#dpn-authentication-service)
- [DPN Health Monitoring Service](#dpn-health-monitoring-service)
- [DPN Federator Gateway and Certificate Manager](#dpn-federator-gateway-and-certificate-manager)
- [DPN REST Federator Gateway](#dpn-rest-federator-gateway)
- [DPN Data Pipelines](#dpn-data-pipelines)
- [DPN File Scan Service](#dpn-file-scan-service)
- [Upgrade Checklist](#upgrade-checklist)

---

## Shared DPN

See [Set Up a Shared DPN](../07-shared-dpn-architecture/01-shared-dpn-setup.md). Azure DevOps only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Pipeline | `shared-*` pipelines (`shared-vault-https-cd`, `shared-vault-load-bundle-cd`, `shared-vault-approle-setup-cd`, `shared-certificate-manager-cd`, `shared-federator-cd`, `shared-rest-federator-cd`, `shared-demo-runner-client-cd`, plus `shared-*-rollback` and `shared-*-uninstall-cd`)<br>`totalDpnCount` | Pipelines under `.pipelines/azure-pipelines/cd-pipelines/shared-dpn/`; deploy only `-0N` releases, never the primary.<br>Total DPNs including the primary (`2` deploys `02`; `3` deploys `02` and `03`); same value in every run. |
| Added | Helm value | `values-<env>-<cluster>-0N.yaml` overlays<br>Per-LOE identity keys | Layered as `-f values-<env>-<cluster>.yaml -f values-<env>-<cluster>-0N.yaml`.<br>Unique `oauth2.clientId`, `federatorServer.idp.clientId`, `federatorClient.idp.clientId`, `restFederatorServer.idp.clientId`, `job.idp.clientId`, `cert.subject.cn`, `cert.subject.altNames`, AppRole `roleId`; `loadBalancerIP: ""`. |
| Added | Secret | Per-instance secrets | Key Vault `VAULT-TOKEN-0N`, `VAULT-APPROLE-SECRET-ID-0N` (Certificate Manager `keyvault.tokenSecretName` / `approleSecretName`, defaults `VAULT-TOKEN` / `VAULT-APPROLE-SECRET-ID`); Secret `certificate-manager-0N-secrets` (`existingSecret.name`, default `certificate-manager-secrets`); ConfigMap `dpn-certificate-manager-0N-config`; Secure Files `bootstrap-0N.key`, `certificate-0N.pem`, `ca-chain-0N.pem` |
| Modified | Helm value | Shared Vault name<br>Federator ConfigMaps<br>Demo runner client ConfigMap | `dpn-vault-https` → `dpn-vault-https-0N` via `fullnameOverride` (release `vault-https-0N`); `service.aliasEnabled` → `false`.<br>`federator-server-config`, `federator-client-config` → `dpn-federator-server-N-config`, `dpn-federator-client-N-config` (plus `-common-config`, `-connection-config`), set by `shared-federator-cd`.<br>`dpn-rest-federator-client-properties` → `dpn-rest-federator-client-N-properties` (`job.clientProperties.configMapName`). |
| Modified | Helm value | DPN Portal `charts/dpn-portal/values-dpn01.yaml` | Per instance, add the federator client and Vault URLs to `otherUiUrls` and the tiles: `https://dpn-federator-client-N-external.ns-dpn-01.svc.cluster.local:8085/` (**GRPC Gateway Client N**) and `https://dpn-vault-https-0N-lb.ns-dpn-01.svc.cluster.local:8200` (**Certification Vault Service N**); re-run portal CD. |
| Modified | Script | Keycloak `charts/keycloak/scripts/configure-keycloak.sh` | Per instance, define `KC_UI_HOST_FEDERATOR_CLIENT_N` (default `dpn-federator-client-N-external.ns-dpn-01.svc.cluster.local:8085`) and add it to `redirectUris` and `webOrigins` of `dpn-service-client`; script comment for `_2`/`_3`: `values-<env>-dpn01-02.yaml` client → shared DPN instances 02/03 (release `dpn-platform-0N`); re-run Keycloak CD |

> **Cross-repo dependency:** deploy the Certificate Manager before the federator, REST federator and demo runner client; client ID and `roleId` must match across all four overlays.

---

## DPN Vault Service and TLS Prerequisite Pipeline

See [Configure DPN Vault Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/01-configure-dpn-vault-service.md) and [Common DPN Configuration](../03-dpn-application-deployment/aws-gha-beta/02-configuration/00-common-dpn-configuration.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow | `extraVaultSans` input of `dpn-gha-tls-cd.yml` (also `dpn-gha-prerequisite-pipeline.yaml`) | Default `""`; comma-separated DNS names appended after the fixed wildcard SANs on `bootstrap.csr` only, not on the universal server certificate. |
| Added | Workflow | `dpn-gha-certificate-manager-role-id-creation.yaml` | Now also stores `dpn/<environment>-<cluster>/rest-federator/VAULT_APPROLE_SECRET_ID` and `VAULT_APPROLE_ROLE_ID` in Secrets Manager (create, or update if present). |
| Modified | Workflow | GitHub Environment | `dpn-gha-tls-cd.yml` (with `cloud: aws`): `<environment>-<cluster>` → `aws-<environment>-<cluster>`.<br>`dpn-gha-vault-load-bundle-cd.yaml`: `<environment>-<cluster>` → `<cloud>-<environment>-<cluster>`.<br>Define `DPN_TLS_*`, `BOOTSTRAP_KEY`, `CERTIFICATE_PEM`, `CA_CHAIN_PEM` there (or at repository level). |
| Modified | Secret | `VAULT_KEY` → `BOOTSTRAP_KEY`<br>`DPN_TLS_CLIENT_P12_PASSWORD` | Holds `bootstrap.key` contents (was `vault.key`); bundle files `vault.key`, `vault.pub` → `bootstrap.key`, `bootstrap.pub`; CSR `certs/vault.csr` → `certs/bootstrap.csr`; the load-bundle workflow fails if `BOOTSTRAP_KEY` is unset.<br>Protects `dpn-client.p12` (was `dsm-client.p12`). |
| Modified | Workflow | `targetNamespace`<br>`runVaultInit` | `ns-dpn-01` / `ns-dpn-health-01` → also `ns-dpn-dp-01` (creates `dpn-tls` for Data Pipelines).<br>Default `true` → `true`; behaviour: enable KV v2 + audit logging → also waits for Vault, initialises if needed, waits for auto-unseal (audit device `file/` to stdout). |

---

## DPN Authentication Service

See [Configure DPN Authentication Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/02-configure-dpn-authentication-service.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Script | `KC_UI_HOST_JAEGER_PROXY`, `KC_UI_HOST_PERSES_PROXY`, `KC_UI_HOST_OPENSEARCH_DASHBOARDS_PROXY` | `configure-keycloak.sh` registers the `oauth2-proxy` hosts on `dpn-service-client` (`/oauth2/callback` in `redirectUris`, host in `webOrigins`); defaults `dpn-oauth2-proxy-jaeger.ns-dpn-health-01.svc.cluster.local:16686`, `dpn-oauth2-proxy-perses.ns-dpn-health-01.svc.cluster.local:8083`, `dpn-oauth2-proxy-osd.ns-dpn-health-01.svc.cluster.local:5601` |
| Modified | Helm value<br>Chart template | `cloudProvider: aws` | Keep set in AWS values files (chart default `azure`). `dpn-keycloak-service-lb` annotation `azure-load-balancer-internal: "true"` → `aws-load-balancer-type: "external"`, `aws-load-balancer-nlb-target-type: "ip"`, `aws-load-balancer-scheme: "internal"`; needs AWS Load Balancer Controller. |
| Modified | Helm value | `service.loadBalancer.loadBalancerIP` | Azure annotation and `spec.loadBalancerIP` rendered → ignored when `cloudProvider: aws`; keep `""`. |

---

## DPN Health Monitoring Service

See [Configure DPN Health Monitoring Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/03-configure-dpn-health-monitoring-service.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow | **Validate Required Secrets** job in `dpn-gha-health-monitoring-cd-install.yaml` (reusable `dpn-gha-validate-required-secrets.yaml`) | Runs before Kafka; fails if `tls-auth-secret` (`KEYSTORE_PASSWORD`, `TRUSTSTORE_PASSWORD`) is missing in `ns-dpn-health-01`, or `ADMIN_PASSWORD`, `KIBANASERVER_PASSWORD`, `DATAWRITER_PASSWORD` are missing under `dpn/<environment>-<cluster>/opensearch/` |
| Added | Helm value | `cloudProvider`, `imagePullSecret`, `secretsManager.*`, `serviceAccount.*` | `oauth2-proxy`: `cloudProvider: "azure"`, `imagePullSecret: ""`, `secretsManager.secretPrefix: ""`, `serviceAccount.create: false`, `.name: dpn-oauth2-proxy`, `.irsaRoleArn: ""`. `opensearch`: `cloudProvider: "azure"` (`"aws"` in the AWS values). `jaeger`, `thanos`, `kafka-stack`: `imagePullSecret: ""`. |
| Added | Helm value | `charts/thanos/objstore-aws.yaml` | `type: S3`, `bucket: "thanos-bucket name"`, `endpoint: s3.eu-west-2.amazonaws.com`, `region: eu-west-2`; no access keys (IRSA). Set the bucket; give Prometheus' ServiceAccount an IRSA role for it. |
| Modified | Secret | `dpn-mon-storage-connection-string` | Not created on AWS → created by the Prometheus workflow from `charts/thanos/objstore-aws.yaml` (key `objstore.yml`). |
| Modified | Workflow | `otelImageRepository`, `portalImageRepository` | Prefix `<<your specific value>>/` → `IMAGE_REGISTRY/` (config JSON); `portalImageRepository` default `1.0.1/dpn-portal` → `dpn-portal`; OTel example `1.0.1/opentelemetry-collector-contrib` → `opentelemetry-collector-contrib`. |
| Modified | Workflow<br>Helm value | `externalUrl` of `dpn-oauth2-proxy-jaeger` (AWS)<br>DPN Portal `charts/dpn-portal/values/aws/dev-dpn01.yaml` | Chart default → `https://dpn-oauth2-proxy-jaeger.<namespace>.svc.cluster.local:16686`, set by `dpn-gha-oauth2-proxy-cd.yaml`.<br>Perses URL `https://k8s-...elb.eu-west-2.amazonaws.com:8083` → `https://dpn-observability.ns-dpn-health-01.svc.cluster.local:8083`; federator client probe `dpn-federator-gateway-client.ns-dpn-01...:8085` → `dpn-federator-client-1-external.ns-dpn-01...:8085`. |

---

## DPN Federator Gateway and Certificate Manager

See [Configure DPN Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/05-configure-dpn-federator-gateway.md) and [Configure DPN Certificate Manager](../03-dpn-application-deployment/aws-gha-beta/02-configuration/04-configure-dpn-certificate-manager.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | Gateway `cloudProvider`, `imagePullSecret`, `serviceAccount.*` | Chart defaults `azure`, `""`, `create: false`, `name: dpn-federator-gateway`, `irsaRoleArn: ""`; AWS values files set `cloudProvider: aws` and `imagePullSecret: ghcr-pull-secret`. |
| Added | Workflow | `tls-auth-secret` check in `dpn-gha-federator-gateway-cd.yaml` and `dpn-gha-certificate-manager-cd.yaml` | Fails early if `tls-auth-secret` is missing (gateway: non-empty `KEYSTORE_PASSWORD`, `TRUSTSTORE_PASSWORD`); run `dpn-gha-tls-cd.yml` first. |
| Added | Chart template<br>Helm value | Federator server load-balancer Service<br>`federatorServer.service.lbPort` (AWS values) | With `cloudProvider: aws`: `aws-load-balancer-type: "nlb"`, `aws-load-balancer-internal: "true"` (internal NLB).<br>`50051` → `443`. |
| Modified | Workflow | `serverImageRepository`, `clientImageRepository` | Prefix `<<your specific value>>/` → `IMAGE_REGISTRY/` (config JSON); examples `1.0.1/dpn-federator-server`, `1.0.1/dpn-federator-client` → `dpn-federator-server`, `dpn-federator-client`. |
| Modified | IAM / infra | `federatorClient.storage.aws.bucket` and Server bucket<br>Certificate Manager IRSA | Not a stated prerequisite → must exist before deployment (client bucket = File Scan inbound `dp-consumer-raw-<environment>-<cluster-no>-<account-id>-<region>`); IRSA only, no S3 secrets.<br>Default ServiceAccount, no dedicated role → `dpn-vault-kms-unseal-role`, also trusted for this ServiceAccount. |
| Modified | Helm value | Certificate Manager `cert.subject.altNames`<br>`fileShare` | `<<your specific value>>,<<your specific value>>` → same plus the load-balancer DNS name (`...elb.eu-west-2.amazonaws.com`) when clients use it.<br>`create: true` (`efs-sc`, `1Gi`, `pvc-dpn-certs-fileshare`) → commented out in the AWS values. |

---

## DPN REST Federator Gateway

See [Configure DPN REST Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `imagePullSecret`<br>`job.resilience.retryMaxAttempts` | `ghcr-pull-secret` in `NAMESPACE`; empty skips `imagePullSecrets`; now also attached to the demo runner server and client pods.<br>Demo runner client default `""`; renders `management.node.resilience.retry.maxAttempts` only when set. |
| Added | Helm value | `demoRunnerServer.vault.*` | `uri`, `truststorePath`, `authMethod: approle`, `appRole.mountPath: approle`, `appRole.renewalIntervalSeconds: 3600`, `appRole.secretIdSecretName` / `secretIdSecretKey` (`dpn-rest-federator-server-secrets` / `VAULT_APPROLE_SECRET_ID`), `tlsEnabled: true`, `tlsBasePath: node-net/client`, `tlsKeystoreAlias: federator`; truststore password from `dpn/<environment>-<cluster>/demo-runner-server/VAULT_TRUSTSTORE_PASSWORD`. |
| Added | Chart template | AWS Service, SecretProviderClass and ServiceAccount | REST federator and demo runner server load-balancer Services (`cloudProvider: aws`): `aws-load-balancer-type: "nlb"`, `aws-load-balancer-internal: "true"`. REST federator: Secrets Manager SecretProviderClass (`BACKEND_API_KEY`, `VAULT_APPROLE_SECRET_ID` under `secretsManager.secretPrefix`) and, with `serviceAccount.create`, an IRSA ServiceAccount (`eks.amazonaws.com/role-arn` = `serviceAccount.irsaRoleArn`). |
| Modified | Secret | `dpn/<environment>-<cluster>/rest-federator/VAULT_APPROLE_ROLE_ID`, `VAULT_APPROLE_SECRET_ID` | Published by `dpn-gha-rest-federator-role-id-creation.yaml` → store both in Secrets Manager yourself before first deploy; `secretsManager.secretPrefix` stays `dpn/<environment>-<cluster>/rest-federator`. |
| Modified | Helm value | `restFederatorServer.vault.appRole.roleId` (and demo runner server/client values) | Demo runner AWS values fallback `REPLACE_ME_VAULT_APPROLE_ROLE_ID` → `<<your specific value>>`; fallback only, CD overrides it from Secrets Manager. |
| Modified | Workflow | Image repository inputs of `dpn-gha-rest-federator-cd.yaml` and `dpn-gha-demo-runner-cd.yaml` | Prefix `<<your specific value>>/` (`${IMAGE_REGISTRY:-<<your specific value>>}` for the demo runner) → `${IMAGE_REGISTRY}` from the config JSON; examples `1.0.1/dpn-rest-federator-server`, `1.0.1/dpn-demo-runner-server` → `dpn-rest-federator-server`, `dpn-demo-runner-server`. |
| Removed | Workflow<br>Script | `dpn-gha-rest-federator-role-id-creation.yaml`, `scripts/vault/setup-approle.sh`, `scripts/vault/rest-federator-policy.hcl` | AppRole `rest-federator` created by the workflow → provision manually (the files are no longer used by the guide; they remain unchanged in `release-external/1.1.1`): enable `approle`; policy read/list on `pki-client/data/node-net/client/*` and `pki-client/metadata/node-net/client/*`, read on `sys/mounts`; reference `token_ttl=1h`, `token_max_ttl=4h`, non-expiring `secret_id`. |

> **Cross-repo dependency:** deploy the REST Federator before the demo runner server (same namespace); it reads the CSI-synced `secret-id`.

---

## DPN Data Pipelines

See [Configure DPN Data Pipelines](../03-dpn-application-deployment/aws-gha-beta/02-configuration/07-configure-dpn-data-pipelines.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow<br>Secret | **Check dpn-keycloak-secrets Exists** step in `dpn-gha-data-pipelines-cd.yaml` and `dpn-gha-self-service-cd.yaml` | Fails if `dpn-keycloak-secrets` key `KC_SERVICE_CLIENT_SECRET` is missing or empty in the deployment namespace (for example `ns-dpn-dp-01`).<br>Not created outside the Keycloak namespace; copy it there manually (command in the workflow log). |
| Added | Config JSON | `OAUTH2_PROXY_EXTERNAL_URL` in `.github/config/aws/dev-dpn01.json` | `https://dpn-self-service-external.ns-dpn-dp-01.svc.cluster.local` |
| Added | Helm value | Consumer file extractor `imagePullSecret`, `serviceAccount.*`<br>Self Service `env.DPN_PRODUCER_SERVICE_ACCOUNT`, `env.DPN_REGISTRY_BACKUP_CONTAINER` | `imagePullSecret: ""`, `serviceAccount.create: ""`, `.name: dpn-consumer-file-extractor`, `.irsaRoleArn: ""`; new `values/aws/dev-dpn01.yaml` sets `imagePullSecret: ghcr-pull-secret`, `serviceAccount.create: true`.<br>`dpn-self-service`, `""` (registry backup bucket `dpn-self-service-dpconfig-<environment>-<cluster-no>-<account-id>-<region>`). |
| Modified | IAM / infra | Consumer stage and target S3 buckets | Created automatically by the pipeline → create them first; not created by `dpn-gha-self-service-cd.yaml`. Stage: `dpn-<environment>-<cluster-no>-dp-consumer-stage-<account-id>-<region>`; target: `dp-consumer-target-<environment>-<cluster-no>-<account-id>-<region>`; set as `srcContainerName` / `targetContainerName` in `blueprints/consumer/file/extractor/charts/values.yaml` (defaults `dp-consumer-stage` / `dp-consumer-target`). |
| Modified | IAM / infra | IRSA role `dpn-data-pipeline` policy | `Resource: arn:aws:s3:::*` (incl. `s3:CreateBucket`) → scoped statements; adds `ProducerDataProductBuckets` (`s3:CreateBucket`, `s3:DeleteBucket`, `s3:ListBucket`, `s3:GetBucketLocation`, object access) on `arn:aws:s3:::*-stage`, `*-stage/*`, `*-target`, `*-target/*`. |
| Modified | Helm value<br>Workflow | `imageTag`, `awsEndpointUrl`<br>`dpn-gha-self-service-cd.yaml` inputs | Self Service `imageTag` `latest` → `"1.0.0"` (AWS values `"1.0.1"`); `awsEndpointUrl` `""` → `https://s3.eu-west-2.amazonaws.com`; consumer file extractor `awsEndpointUrl` `<<your specific value>>` → `""`.<br>`environment` default `test` → `dev`; `imageTag` default none → `1.0.1`. |

> **Known gap:** S3 bucket names are global; reusing a data product name across environments or accounts fails with `BucketAlreadyExists`.

---

## DPN File Scan Service

See [Configure DPN File Scan Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/08-configure-dpn-file-scan-service.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `cloudProvider`, `imagePullSecret`, `secretsManager.*`, `serviceAccount.*`, AWS `env.*` | Chart defaults `cloudProvider: "azure"`, `secretsManager.enabled: false`, `.secretPrefix: ""`, `serviceAccount.create: false`, `.name: dpn-file-scan-service`, `.irsaRoleArn: ""`, `env.awsRegion`, `sourceBucket`, `destBucket`, `sqsQueueName: ""`. AWS values: `cloudProvider: aws`, `imagePullSecret: ghcr-pull-secret` (rendered as `imagePullSecrets`), `serviceAccount.create: true` (required on AWS; `irsaRoleArn` sets `eks.amazonaws.com/role-arn`). |
| Added | Workflow | `tls-auth-secret` check in `dpn-gha-file-scan-cd.yaml` | Fails early if `TRUSTSTORE_PASSWORD` is missing or empty in `tls-auth-secret`. |
| Added | Workflow<br>Config JSON | `dpn-gha-file-scan-prerequisites-cd.yaml` inputs and config JSON check | Azure-only inputs (`containerName`, `serviceBusNamespace`, `serviceBusResourceGroup`, `serviceBusTopicName`, `eventGridResourceGroup`, `eventGridTopicResourceGroup`, `eventGridCustomTopicName`) `required: true` → `required: false` (ignored on AWS).<br>Fails if any config JSON value (`IMAGE_REGISTRY`, `EFS_FILESYSTEM_ID`, `FILESCAN_*`, ...) starts with `<`. |
| Modified | Config JSON<br>IAM / infra | `FILESCAN_SOURCE_BUCKET`, `FILESCAN_DEST_BUCKET` | `<<your specific value>>` → real names, created by you (not created by the workflows). Inbound: `dp-consumer-raw-<environment>-<cluster-no>-<account-id>-<region>`; outbound: `dpn-<environment>-<cluster-no>-dp-consumer-stage-<account-id>-<region>`. |
| Modified | Workflow | `imageRepository` input of `dpn-gha-file-scan-cd.yaml` | `<<your specific value>>/<path>` (example `1.0.1/file-scan-service`) → `IMAGE_REGISTRY/<path>` (example `file-scan-service`); `IMAGE_REGISTRY` read only when `imageRepository` is set. |
| Modified | Secret | `keyvault.otelOauthClientSecretName`<br>`TRUSTSTORE_PASSWORD` | AWS: `<app.name>-otel-truststore` key `oauth-client-secret` → `dpn-keycloak-secrets` key `KC_SERVICE_CLIENT_SECRET` (not Secrets Manager).<br>`keyvault.truststorePasswordSecretName` (synced to `<app.name>-otel-truststore`) → `tls-auth-secret` key `TRUSTSTORE_PASSWORD`. |

---

## Upgrade Checklist

Moving from Release 2.1.0:

1. **AWS GHA, mandatory if re-running TLS or Vault bundle workflows:** run `dpn-gha-tls-cd.yml` and `dpn-gha-vault-load-bundle-cd.yaml` in Environment `aws-<environment>-<cluster>`; rename secret `VAULT_KEY` to `BOOTSTRAP_KEY`; define it with `DPN_TLS_*`, `CERTIFICATE_PEM`, `CA_CHAIN_PEM` there.
2. **AWS GHA:** run `dpn-gha-tls-cd.yml` before Certificate Manager, Federator Gateway and File Scan CD; confirm the OpenSearch passwords exist in Secrets Manager before Health Monitoring CD.
3. **AWS GHA, REST Federator (new environments):** provision the `rest-federator` AppRole and store `VAULT_APPROLE_ROLE_ID` / `VAULT_APPROLE_SECRET_ID`; ensure `ghcr-pull-secret` exists or set `imagePullSecret` empty.
4. **AWS GHA, Data Pipelines and File Scan:** create the inbound, stage and target buckets; review the new scoped `dpn-data-pipeline` IRSA policy; ensure `dpn-keycloak-secrets` (`KC_SERVICE_CLIENT_SECRET`) exists in the Data Pipelines namespace.
5. **AWS GHA, File Scan:** if `keyvault.otelOauthClientSecretName` is set, confirm `dpn-keycloak-secrets` exists in the namespace.
6. **AWS GHA, Keycloak:** confirm `cloudProvider: aws`; AWS Load Balancer Controller required.
7. **AWS GHA, Health Monitoring (optional):** set the Thanos bucket in `charts/thanos/objstore-aws.yaml` with an IRSA role for Prometheus.
8. **Azure GHA and Azure ADO (non-shared):** no changes.
9. **Azure DevOps, Shared DPN (optional):** only when adding LOEs; follow the [guide](../07-shared-dpn-architecture/01-shared-dpn-setup.md).

---

## Review Notes

| Review Date | Last Reviewed By | Status | Version |
|-------------|-------------------|--------|---------|
| — | — | Draft — pending DSI Assurance review | V0.1.0 |
