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
| Added | Pipeline | `shared-vault-https-cd`, `shared-vault-load-bundle-cd`, `shared-vault-approle-setup-cd`, `shared-certificate-manager-cd`, `shared-federator-cd`, `shared-rest-federator-cd`, `shared-demo-runner-client-cd`, `shared-*-rollback`, `shared-*-uninstall-cd`<br>`totalDpnCount` | New pipelines in `.pipelines/azure-pipelines/cd-pipelines/shared-dpn/`, deploy `-0N` releases only<br>`totalDpnCount`: total DPNs including the primary (`2` deploys `02`; `3` deploys `02` and `03`) |
| Added | Helm value | `values-<env>-<cluster>-0N.yaml`<br>`oauth2.clientId`, `federatorServer.idp.clientId`, `federatorClient.idp.clientId`, `restFederatorServer.idp.clientId`, `job.idp.clientId`, `cert.subject.cn`, `cert.subject.altNames`, `roleId`<br>`loadBalancerIP` | New per-instance overlay, layered after `values-<env>-<cluster>.yaml`<br>Unique per instance (`roleId` is the AppRole role ID)<br>`""` |
| Added | Secret | `VAULT-TOKEN-0N`, `VAULT-APPROLE-SECRET-ID-0N`<br>`certificate-manager-0N-secrets`<br>`dpn-certificate-manager-0N-config`<br>`bootstrap-0N.key`, `certificate-0N.pem`, `ca-chain-0N.pem` | Key Vault secrets (defaults `VAULT-TOKEN`, `VAULT-APPROLE-SECRET-ID`)<br>Secret (default `certificate-manager-secrets`)<br>ConfigMap<br>Secure Files |
| Modified | Helm value | `fullnameOverride`<br>`service.aliasEnabled`<br>`federator-server-config`, `federator-client-config`<br>`job.clientProperties.configMapName`<br>`otherUiUrls` | `dpn-vault-https` → `dpn-vault-https-0N` (release `vault-https-0N`)<br>set to `false`<br>`federator-server-config` → `dpn-federator-server-N-config`<br>`federator-client-config` → `dpn-federator-client-N-config`<br>`dpn-rest-federator-client-properties` → `dpn-rest-federator-client-N-properties`<br>DPN Portal `charts/dpn-portal/values-dpn01.yaml`: adds `https://dpn-federator-client-N-external.ns-dpn-01.svc.cluster.local:8085/` and `https://dpn-vault-https-0N-lb.ns-dpn-01.svc.cluster.local:8200` per instance |
| Modified | Script | `charts/keycloak/scripts/configure-keycloak.sh`<br>`KC_UI_HOST_FEDERATOR_CLIENT_N`<br>`redirectUris`, `webOrigins` | Script comment for `_2`/`_3`: `values-<env>-dpn01-02.yaml` client → shared DPN instances 02/03 (release `dpn-platform-0N`)<br>Added per instance, default `dpn-federator-client-N-external.ns-dpn-01.svc.cluster.local:8085`<br>`dpn-service-client`: `KC_UI_HOST_FEDERATOR_CLIENT_N` host added |

> **Cross-repo dependency:** deploy the Certificate Manager before the federator, REST federator and demo runner client; client ID and `roleId` must match across all four overlays.

---

## DPN Vault Service and TLS Prerequisite Pipeline

See [Configure DPN Vault Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/01-configure-dpn-vault-service.md) and [Common DPN Configuration](../03-dpn-application-deployment/aws-gha-beta/02-configuration/00-common-dpn-configuration.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow | `extraVaultSans`<br>`dpn-gha-certificate-manager-role-id-creation.yaml` | New input of `dpn-gha-tls-cd.yml` and `dpn-gha-prerequisite-pipeline.yaml`, default `""`; DNS names added to `bootstrap.csr` only<br>Also stores `dpn/<environment>-<cluster>/rest-federator/VAULT_APPROLE_SECRET_ID` and `VAULT_APPROLE_ROLE_ID` in Secrets Manager |
| Modified | Workflow | `dpn-gha-tls-cd.yml`<br>`dpn-gha-vault-load-bundle-cd.yaml`<br>`bootstrap.key`, `bootstrap.pub`<br>`certs/bootstrap.csr`<br>`targetNamespace`<br>`runVaultInit` | GitHub Environment: `<environment>-<cluster>` → `aws-<environment>-<cluster>`<br>GitHub Environment: `<environment>-<cluster>` → `<cloud>-<environment>-<cluster>`<br>`vault.key`, `vault.pub` → `bootstrap.key`, `bootstrap.pub`<br>`certs/vault.csr` → `certs/bootstrap.csr`<br>`ns-dpn-01` / `ns-dpn-health-01` → also `ns-dpn-dp-01`<br>enable KV v2 + audit logging → also waits for Vault, initialises if needed, waits for auto-unseal |
| Modified | Secret | `BOOTSTRAP_KEY`<br>`DPN_TLS_CLIENT_P12_PASSWORD` | `VAULT_KEY` → `BOOTSTRAP_KEY`<br>`dsm-client.p12` → `dpn-client.p12` |

---

## DPN Authentication Service

See [Configure DPN Authentication Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/02-configure-dpn-authentication-service.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Script | `KC_UI_HOST_JAEGER_PROXY`<br>`KC_UI_HOST_PERSES_PROXY`<br>`KC_UI_HOST_OPENSEARCH_DASHBOARDS_PROXY` | `configure-keycloak.sh`, default `dpn-oauth2-proxy-jaeger.ns-dpn-health-01.svc.cluster.local:16686`<br>`configure-keycloak.sh`, default `dpn-oauth2-proxy-perses.ns-dpn-health-01.svc.cluster.local:8083`<br>`configure-keycloak.sh`, default `dpn-oauth2-proxy-osd.ns-dpn-health-01.svc.cluster.local:5601` |
| Modified | Helm value | `cloudProvider`<br>`service.loadBalancer.loadBalancerIP` | chart default `azure` → `aws` in AWS values files<br>Azure annotation and `spec.loadBalancerIP` rendered → ignored when `cloudProvider: aws` |
| Modified | Chart template | `dpn-keycloak-service-lb` | `azure-load-balancer-internal: "true"` → `aws-load-balancer-type: "external"`, `aws-load-balancer-nlb-target-type: "ip"`, `aws-load-balancer-scheme: "internal"` |

---

## DPN Health Monitoring Service

See [Configure DPN Health Monitoring Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/03-configure-dpn-health-monitoring-service.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow | `dpn-gha-health-monitoring-cd-install.yaml`<br>`dpn-gha-validate-required-secrets.yaml` | New **Validate Required Secrets** job, runs before Kafka<br>New reusable workflow; fails if `tls-auth-secret` keys `KEYSTORE_PASSWORD`, `TRUSTSTORE_PASSWORD` (in `ns-dpn-health-01`) or `ADMIN_PASSWORD`, `KIBANASERVER_PASSWORD`, `DATAWRITER_PASSWORD` (under `dpn/<environment>-<cluster>/opensearch/`) are missing |
| Added | Helm value | `cloudProvider`<br>`imagePullSecret`<br>`secretsManager.secretPrefix`<br>`serviceAccount.create`<br>`serviceAccount.name`<br>`serviceAccount.irsaRoleArn`<br>`charts/thanos/objstore-aws.yaml` | `"azure"` for `oauth2-proxy` and `opensearch` (`"aws"` in AWS values)<br>`""` for `oauth2-proxy`, `jaeger`, `thanos`, `kafka-stack`<br>`""` for `oauth2-proxy`<br>`false` for `oauth2-proxy`<br>`dpn-oauth2-proxy`<br>`""`<br>New file: `type: S3`, `bucket: "thanos-bucket name"`, `endpoint: s3.eu-west-2.amazonaws.com`, `region: eu-west-2` |
| Modified | Secret | `dpn-mon-storage-connection-string` | Not created on AWS → created by the Prometheus workflow from `charts/thanos/objstore-aws.yaml` (key `objstore.yml`) |
| Modified | Workflow | `otelImageRepository`<br>`portalImageRepository`<br>`externalUrl` | Prefix `<<your specific value>>/` → `IMAGE_REGISTRY/`; example `1.0.1/opentelemetry-collector-contrib` → `opentelemetry-collector-contrib`<br>Prefix `<<your specific value>>/` → `IMAGE_REGISTRY/`; default `1.0.1/dpn-portal` → `dpn-portal`<br>`dpn-oauth2-proxy-jaeger` (AWS): chart default → `https://dpn-oauth2-proxy-jaeger.<namespace>.svc.cluster.local:16686`, set by `dpn-gha-oauth2-proxy-cd.yaml` |
| Modified | Helm value | `charts/dpn-portal/values/aws/dev-dpn01.yaml` | Perses URL `https://k8s-...elb.eu-west-2.amazonaws.com:8083` → `https://dpn-observability.ns-dpn-health-01.svc.cluster.local:8083`<br>Federator client probe `dpn-federator-gateway-client.ns-dpn-01...:8085` → `dpn-federator-client-1-external.ns-dpn-01...:8085` |

---

## DPN Federator Gateway and Certificate Manager

See [Configure DPN Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/05-configure-dpn-federator-gateway.md) and [Configure DPN Certificate Manager](../03-dpn-application-deployment/aws-gha-beta/02-configuration/04-configure-dpn-certificate-manager.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `cloudProvider`<br>`imagePullSecret`<br>`serviceAccount.create`<br>`serviceAccount.name`<br>`serviceAccount.irsaRoleArn`<br>`federatorServer.service.lbPort` | Gateway default `azure`; `aws` in AWS values<br>Gateway default `""`; `ghcr-pull-secret` in AWS values<br>`false`<br>`dpn-federator-gateway`<br>`""`<br>`50051` → `443` (AWS values) |
| Added | Workflow | `dpn-gha-federator-gateway-cd.yaml`<br>`dpn-gha-certificate-manager-cd.yaml` | `tls-auth-secret` check: fails early if missing, or if `KEYSTORE_PASSWORD`, `TRUSTSTORE_PASSWORD` are empty<br>`tls-auth-secret` check: fails early if missing |
| Added | Chart template | `aws-load-balancer-type`<br>`aws-load-balancer-internal` | `"nlb"` on the federator server load-balancer Service (`cloudProvider: aws`)<br>`"true"` (internal NLB) |
| Modified | Workflow | `serverImageRepository`<br>`clientImageRepository` | Prefix `<<your specific value>>/` → `IMAGE_REGISTRY/`; example `1.0.1/dpn-federator-server` → `dpn-federator-server`<br>Prefix `<<your specific value>>/` → `IMAGE_REGISTRY/`; example `1.0.1/dpn-federator-client` → `dpn-federator-client` |
| Modified | IAM / infra | `federatorClient.storage.aws.bucket`<br>`dpn-vault-kms-unseal-role` | Client and server buckets: not a stated prerequisite → must exist before deployment (IRSA only, no S3 secrets)<br>Certificate Manager ServiceAccount: default, no dedicated role → role also trusted for this ServiceAccount |
| Modified | Helm value | `cert.subject.altNames`<br>`fileShare` | Certificate Manager: `<<your specific value>>,<<your specific value>>` → same plus the load-balancer DNS name `...elb.eu-west-2.amazonaws.com`<br>`create: true` (`efs-sc`, `1Gi`, `pvc-dpn-certs-fileshare`) → commented out in AWS values |

---

## DPN REST Federator Gateway

See [Configure DPN REST Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `imagePullSecret`<br>`job.resilience.retryMaxAttempts`<br>`demoRunnerServer.vault.*` | `ghcr-pull-secret`; empty skips `imagePullSecrets`; also attached to demo runner server and client pods<br>Demo runner client default `""`; renders `management.node.resilience.retry.maxAttempts` only when set<br>New keys `uri`, `truststorePath`, `authMethod: approle`, `appRole.mountPath: approle`, `appRole.renewalIntervalSeconds: 3600`, `appRole.secretIdSecretName: dpn-rest-federator-server-secrets`, `appRole.secretIdSecretKey: VAULT_APPROLE_SECRET_ID`, `tlsEnabled: true`, `tlsBasePath: node-net/client`, `tlsKeystoreAlias: federator` |
| Added | Chart template | `aws-load-balancer-type`<br>`aws-load-balancer-internal`<br>`SecretProviderClass`<br>`eks.amazonaws.com/role-arn` | `"nlb"` on REST federator and demo runner server load-balancer Services (`cloudProvider: aws`)<br>`"true"`<br>REST federator Secrets Manager provider for `BACKEND_API_KEY`, `VAULT_APPROLE_SECRET_ID` under `secretsManager.secretPrefix`<br>IRSA ServiceAccount annotation, set to `serviceAccount.irsaRoleArn` when `serviceAccount.create` |
| Modified | Secret | `VAULT_APPROLE_ROLE_ID`, `VAULT_APPROLE_SECRET_ID` | `dpn/<environment>-<cluster>/rest-federator/`: published by `dpn-gha-rest-federator-role-id-creation.yaml` → stored by you in Secrets Manager before first deploy |
| Modified | Helm value | `restFederatorServer.vault.appRole.roleId` | Demo runner AWS values fallback `REPLACE_ME_VAULT_APPROLE_ROLE_ID` → `<<your specific value>>` |
| Modified | Workflow | `dpn-gha-rest-federator-cd.yaml`<br>`dpn-gha-demo-runner-cd.yaml` | Image repository prefix `<<your specific value>>/` → `${IMAGE_REGISTRY}`; example `1.0.1/dpn-rest-federator-server` → `dpn-rest-federator-server`<br>Image repository prefix `${IMAGE_REGISTRY:-<<your specific value>>}` → `${IMAGE_REGISTRY}`; example `1.0.1/dpn-demo-runner-server` → `dpn-demo-runner-server` |
| Removed | Workflow | `dpn-gha-rest-federator-role-id-creation.yaml` | Removed; AppRole `rest-federator` created by the workflow → provisioned manually |
| Removed | Script | `scripts/vault/setup-approle.sh`<br>`scripts/vault/rest-federator-policy.hcl` | No longer used by the guide; unchanged in `release-external/1.1.1`<br>No longer used by the guide; unchanged in `release-external/1.1.1` |

> **Cross-repo dependency:** deploy the REST Federator before the demo runner server (same namespace); it reads the CSI-synced `secret-id`.

---

## DPN Data Pipelines

See [Configure DPN Data Pipelines](../03-dpn-application-deployment/aws-gha-beta/02-configuration/07-configure-dpn-data-pipelines.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow | `dpn-gha-data-pipelines-cd.yaml`<br>`dpn-gha-self-service-cd.yaml` | New **Check dpn-keycloak-secrets Exists** step: fails if `KC_SERVICE_CLIENT_SECRET` is missing or empty<br>New **Check dpn-keycloak-secrets Exists** step: fails if `KC_SERVICE_CLIENT_SECRET` is missing or empty |
| Added | Secret | `dpn-keycloak-secrets` | Now required in the deployment namespace (for example `ns-dpn-dp-01`), key `KC_SERVICE_CLIENT_SECRET`; not created outside the Keycloak namespace |
| Added | Config JSON | `OAUTH2_PROXY_EXTERNAL_URL` | `https://dpn-self-service-external.ns-dpn-dp-01.svc.cluster.local` in `.github/config/aws/dev-dpn01.json` |
| Added | Helm value | `imagePullSecret`<br>`serviceAccount.create`<br>`serviceAccount.name`<br>`serviceAccount.irsaRoleArn`<br>`env.DPN_PRODUCER_SERVICE_ACCOUNT`<br>`env.DPN_REGISTRY_BACKUP_CONTAINER` | Consumer file extractor `""`; `ghcr-pull-secret` in new `values/aws/dev-dpn01.yaml`<br>`""`; `true` in new `values/aws/dev-dpn01.yaml`<br>`dpn-consumer-file-extractor`<br>`""`<br>Self Service `dpn-self-service`<br>Self Service `""` (registry backup bucket `dpn-self-service-dpconfig-<environment>-<cluster-no>-<account-id>-<region>`) |
| Modified | IAM / infra | `srcContainerName`, `targetContainerName`<br>`dpn-data-pipeline`<br>`ProducerDataProductBuckets` | Stage and target S3 buckets: created by the pipeline → created by you first; defaults `dp-consumer-stage` / `dp-consumer-target` in `blueprints/consumer/file/extractor/charts/values.yaml`; names `dpn-<environment>-<cluster-no>-dp-consumer-stage-<account-id>-<region>` and `dp-consumer-target-<environment>-<cluster-no>-<account-id>-<region>`<br>IRSA policy: `Resource: arn:aws:s3:::*` (incl. `s3:CreateBucket`) → scoped statements<br>Added statement on `arn:aws:s3:::*-stage`, `*-stage/*`, `*-target`, `*-target/*`: `s3:CreateBucket`, `s3:DeleteBucket`, `s3:ListBucket`, `s3:GetBucketLocation`, object access |
| Modified | Helm value | `imageTag`<br>`awsEndpointUrl` | Self Service: `latest` → `"1.0.0"` (AWS values `"1.0.1"`)<br>Self Service: `""` → `https://s3.eu-west-2.amazonaws.com`; consumer file extractor: `<<your specific value>>` → `""` |
| Modified | Workflow | `environment`<br>`imageTag` | `dpn-gha-self-service-cd.yaml` default: `test` → `dev`<br>`dpn-gha-self-service-cd.yaml` default: none → `1.0.1` |

> **Known gap:** S3 bucket names are global; reusing a data product name across environments or accounts fails with `BucketAlreadyExists`.

---

## DPN File Scan Service

See [Configure DPN File Scan Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/08-configure-dpn-file-scan-service.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `cloudProvider`<br>`imagePullSecret`<br>`secretsManager.enabled`<br>`secretsManager.secretPrefix`<br>`serviceAccount.create`<br>`serviceAccount.name`<br>`serviceAccount.irsaRoleArn`<br>`env.awsRegion`, `env.sourceBucket`, `env.destBucket`, `env.sqsQueueName` | Chart default `"azure"`; `aws` in AWS values<br>`ghcr-pull-secret` in AWS values<br>`false`<br>`""`<br>`false`; `true` in AWS values (required on AWS)<br>`dpn-file-scan-service`<br>`""` (sets `eks.amazonaws.com/role-arn`)<br>`""` |
| Added | Workflow | `dpn-gha-file-scan-cd.yaml`<br>`containerName`, `serviceBusNamespace`, `serviceBusResourceGroup`, `serviceBusTopicName`, `eventGridResourceGroup`, `eventGridTopicResourceGroup`, `eventGridCustomTopicName` | `tls-auth-secret` check: fails early if `TRUSTSTORE_PASSWORD` is missing or empty<br>Inputs of `dpn-gha-file-scan-prerequisites-cd.yaml` (Azure only): `required: true` → `required: false` (ignored on AWS) |
| Added | Config JSON | `IMAGE_REGISTRY`, `EFS_FILESYSTEM_ID`, `FILESCAN_*` | New check: fails if any value starts with `<` |
| Modified | Config JSON | `FILESCAN_SOURCE_BUCKET`<br>`FILESCAN_DEST_BUCKET` | `<<your specific value>>` → `dp-consumer-raw-<environment>-<cluster-no>-<account-id>-<region>`<br>`<<your specific value>>` → `dpn-<environment>-<cluster-no>-dp-consumer-stage-<account-id>-<region>` |
| Modified | IAM / infra | `FILESCAN_SOURCE_BUCKET`, `FILESCAN_DEST_BUCKET` | S3 buckets: not specified → created by you (not created by the workflows) |
| Modified | Workflow | `imageRepository` | `<<your specific value>>/<path>` → `IMAGE_REGISTRY/<path>`; example `1.0.1/file-scan-service` → `file-scan-service` |
| Modified | Secret | `keyvault.otelOauthClientSecretName`<br>`keyvault.truststorePasswordSecretName` | AWS: `<app.name>-otel-truststore` key `oauth-client-secret` → `dpn-keycloak-secrets` key `KC_SERVICE_CLIENT_SECRET`<br>synced to `<app.name>-otel-truststore` → `tls-auth-secret` key `TRUSTSTORE_PASSWORD` |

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
