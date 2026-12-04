# Release 2.1.1 — Configuration Changes

This page lists every configuration-level change introduced since **Release 2.1.0**, organised by component. Each table marks an item as **Added**, **Removed**, or **Modified** so a participant already running Release 2.1.0 can see exactly what to review before upgrading.

This page covers **configuration and deployment surface only** (Helm values, pipeline and workflow inputs, secrets, endpoints, config JSON keys, values overlays). For narrative descriptions of each change, see the linked configuration guide for that component. Details gives one short line per Item, in the same order. The **Type** column is one of `Helm value`, `Chart template`, `Config JSON`, `Workflow` (GitHub Actions), `Pipeline` (Azure DevOps), `Secret`, `IAM / infra` or `Script`.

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
| Added | Pipeline | `shared-vault-https-cd`, `shared-vault-load-bundle-cd`, `shared-vault-approle-setup-cd`, `shared-certificate-manager-cd`, `shared-federator-cd`, `shared-rest-federator-cd`, `shared-demo-runner-client-cd`, `shared-*-rollback`, `shared-*-uninstall-cd`<br>`totalDpnCount` | New pipelines in `.pipelines/azure-pipelines/cd-pipelines/shared-dpn/` that deploy `-0N` releases only.<br>New input, total DPNs including the primary; `2` deploys `02` and `3` deploys `02` and `03`. |
| Added | Helm value | `values-<env>-<cluster>-0N.yaml`<br>`oauth2.clientId`, `federatorServer.idp.clientId`, `federatorClient.idp.clientId`, `restFederatorServer.idp.clientId`, `job.idp.clientId`, `cert.subject.cn`, `cert.subject.altNames`, `roleId`<br>`loadBalancerIP` | New file, per-instance overlay applied after `values-<env>-<cluster>.yaml`.<br>New settings, unique per instance; `roleId` is the AppRole role ID.<br>New setting, default `""`. |
| Added | Secret | `VAULT-TOKEN-0N`, `VAULT-APPROLE-SECRET-ID-0N`<br>`certificate-manager-0N-secrets`<br>`dpn-certificate-manager-0N-config`<br>`bootstrap-0N.key`, `certificate-0N.pem`, `ca-chain-0N.pem` | New secrets in Key Vault; defaults are `VAULT-TOKEN` and `VAULT-APPROLE-SECRET-ID`.<br>New secret, default `certificate-manager-secrets`.<br>New ConfigMap.<br>New Secure Files. |
| Modified | Helm value | `fullnameOverride`<br>`service.aliasEnabled`<br>`federator-server-config`, `federator-client-config`<br>`job.clientProperties.configMapName`<br>`otherUiUrls` | Changed from `dpn-vault-https` to `dpn-vault-https-0N`; the release is `vault-https-0N`.<br>Now set to `false`.<br>Changed from `federator-server-config` and `federator-client-config` to `dpn-federator-server-N-config` and `dpn-federator-client-N-config`.<br>Changed from `dpn-rest-federator-client-properties` to `dpn-rest-federator-client-N-properties`.<br>New URLs added per instance in DPN Portal `charts/dpn-portal/values-dpn01.yaml`: `https://dpn-federator-client-N-external.ns-dpn-01.svc.cluster.local:8085/` and `https://dpn-vault-https-0N-lb.ns-dpn-01.svc.cluster.local:8200`. |
| Modified | Script | `charts/keycloak/scripts/configure-keycloak.sh`<br>`KC_UI_HOST_FEDERATOR_CLIENT_N`<br>`redirectUris`, `webOrigins` | Comment for `_2` and `_3` changed from `values-<env>-dpn01-02.yaml` client to shared DPN instances 02 and 03, release `dpn-platform-0N`.<br>New setting per instance, default `dpn-federator-client-N-external.ns-dpn-01.svc.cluster.local:8085`.<br>`dpn-service-client` now includes the `KC_UI_HOST_FEDERATOR_CLIENT_N` host. |

> **Cross-repo dependency:** deploy the Certificate Manager before the federator, REST federator and demo runner client; client ID and `roleId` must match across all four overlays.

---

## DPN Vault Service and TLS Prerequisite Pipeline

See [Configure DPN Vault Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/01-configure-dpn-vault-service.md) and [Common DPN Configuration](../03-dpn-application-deployment/aws-gha-beta/02-configuration/00-common-dpn-configuration.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow | `extraVaultSans`<br>`dpn-gha-certificate-manager-role-id-creation.yaml` | New input, default `""`, for `dpn-gha-tls-cd.yml` and `dpn-gha-prerequisite-pipeline.yaml`; adds DNS names to `bootstrap.csr` only.<br>New workflow that also stores `dpn/<environment>-<cluster>/rest-federator/VAULT_APPROLE_SECRET_ID` and `VAULT_APPROLE_ROLE_ID` in Secrets Manager. |
| Modified | Workflow | `dpn-gha-tls-cd.yml`<br>`dpn-gha-vault-load-bundle-cd.yaml`<br>`bootstrap.key`, `bootstrap.pub`<br>`certs/bootstrap.csr`<br>`targetNamespace`<br>`runVaultInit` | GitHub Environment changed from `<environment>-<cluster>` to `aws-<environment>-<cluster>`.<br>GitHub Environment changed from `<environment>-<cluster>` to `<cloud>-<environment>-<cluster>`.<br>Changed from `vault.key` and `vault.pub` to `bootstrap.key` and `bootstrap.pub`.<br>Changed from `certs/vault.csr` to `certs/bootstrap.csr`.<br>Changed from `ns-dpn-01` and `ns-dpn-health-01` to also include `ns-dpn-dp-01`.<br>Changed from enabling KV v2 and audit logging to also waiting for Vault, initialising if needed and waiting for auto-unseal. |
| Modified | Secret | `BOOTSTRAP_KEY`<br>`DPN_TLS_CLIENT_P12_PASSWORD` | Changed from `VAULT_KEY` to `BOOTSTRAP_KEY`.<br>Changed from `dsm-client.p12` to `dpn-client.p12`. |

---

## DPN Authentication Service

See [Configure DPN Authentication Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/02-configure-dpn-authentication-service.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Script | `KC_UI_HOST_JAEGER_PROXY`<br>`KC_UI_HOST_PERSES_PROXY`<br>`KC_UI_HOST_OPENSEARCH_DASHBOARDS_PROXY` | New setting in `configure-keycloak.sh`, default `dpn-oauth2-proxy-jaeger.ns-dpn-health-01.svc.cluster.local:16686`.<br>New setting in `configure-keycloak.sh`, default `dpn-oauth2-proxy-perses.ns-dpn-health-01.svc.cluster.local:8083`.<br>New setting in `configure-keycloak.sh`, default `dpn-oauth2-proxy-osd.ns-dpn-health-01.svc.cluster.local:5601`. |
| Modified | Helm value | `cloudProvider`<br>`service.loadBalancer.loadBalancerIP` | Changed from chart default `azure` to `aws` in AWS values files.<br>Azure annotation and `spec.loadBalancerIP` changed from rendered to ignored when `cloudProvider: aws`. |
| Modified | Chart template | `dpn-keycloak-service-lb` | Changed from `azure-load-balancer-internal: "true"` to `aws-load-balancer-type: "external"`, `aws-load-balancer-nlb-target-type: "ip"` and `aws-load-balancer-scheme: "internal"`. |

---

## DPN Health Monitoring Service

See [Configure DPN Health Monitoring Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/03-configure-dpn-health-monitoring-service.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow | `dpn-gha-health-monitoring-cd-install.yaml`<br>`dpn-gha-validate-required-secrets.yaml` | New job **Validate Required Secrets**, runs before Kafka.<br>New reusable workflow. Fails if `KEYSTORE_PASSWORD` or `TRUSTSTORE_PASSWORD` is missing from `tls-auth-secret` in `ns-dpn-health-01`, or if `ADMIN_PASSWORD`, `KIBANASERVER_PASSWORD` or `DATAWRITER_PASSWORD` is missing under `dpn/<environment>-<cluster>/opensearch/`. |
| Added | Helm value | `cloudProvider`<br>`imagePullSecret`<br>`secretsManager.secretPrefix`<br>`serviceAccount.create`<br>`serviceAccount.name`<br>`serviceAccount.irsaRoleArn`<br>`charts/thanos/objstore-aws.yaml` | New setting, default `"azure"` for `oauth2-proxy` and `opensearch`; `"aws"` in AWS values.<br>New setting, default `""` for `oauth2-proxy`, `jaeger`, `thanos` and `kafka-stack`.<br>New setting, default `""` for `oauth2-proxy`.<br>New setting, default `false` for `oauth2-proxy`.<br>New setting, default `dpn-oauth2-proxy`.<br>New setting, default `""`.<br>New file with `type: S3`, `bucket: "thanos-bucket name"`, `endpoint: s3.eu-west-2.amazonaws.com` and `region: eu-west-2`. |
| Modified | Secret | `dpn-mon-storage-connection-string` | Changed from not created on AWS to created by the Prometheus workflow from `charts/thanos/objstore-aws.yaml`, key `objstore.yml`. |
| Modified | Workflow | `otelImageRepository`<br>`portalImageRepository`<br>`externalUrl` | Prefix changed from `<<your specific value>>/` to `IMAGE_REGISTRY/`; example `1.0.1/opentelemetry-collector-contrib` is now `opentelemetry-collector-contrib`.<br>Prefix changed from `<<your specific value>>/` to `IMAGE_REGISTRY/`; default `1.0.1/dpn-portal` is now `dpn-portal`.<br>For `dpn-oauth2-proxy-jaeger`, changed from chart default to `https://dpn-oauth2-proxy-jaeger.<namespace>.svc.cluster.local:16686`, set by `dpn-gha-oauth2-proxy-cd.yaml`. |
| Modified | Helm value | `charts/dpn-portal/values/aws/dev-dpn01.yaml` | Perses URL changed from `https://k8s-...elb.eu-west-2.amazonaws.com:8083` to `https://dpn-observability.ns-dpn-health-01.svc.cluster.local:8083`. Federator client probe changed from `dpn-federator-gateway-client.ns-dpn-01...:8085` to `dpn-federator-client-1-external.ns-dpn-01...:8085`. |

---

## DPN Federator Gateway and Certificate Manager

See [Configure DPN Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/05-configure-dpn-federator-gateway.md) and [Configure DPN Certificate Manager](../03-dpn-application-deployment/aws-gha-beta/02-configuration/04-configure-dpn-certificate-manager.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `cloudProvider`<br>`imagePullSecret`<br>`serviceAccount.create`<br>`serviceAccount.name`<br>`serviceAccount.irsaRoleArn`<br>`federatorServer.service.lbPort` | New setting, gateway default `azure`; `aws` in AWS values.<br>New setting, gateway default `""`; `ghcr-pull-secret` in AWS values.<br>New setting, default `false`.<br>New setting, default `dpn-federator-gateway`.<br>New setting, default `""`.<br>New setting, default `50051`; `443` in AWS values. |
| Added | Workflow | `dpn-gha-federator-gateway-cd.yaml`<br>`dpn-gha-certificate-manager-cd.yaml` | New check on `tls-auth-secret`: fails early if it is missing, or if `KEYSTORE_PASSWORD` or `TRUSTSTORE_PASSWORD` is empty.<br>New check on `tls-auth-secret`: fails early if it is missing. |
| Added | Chart template | `aws-load-balancer-type`<br>`aws-load-balancer-internal` | New setting, `"nlb"` on the federator server load-balancer Service when `cloudProvider: aws`.<br>New setting, `"true"` for an internal NLB. |
| Modified | Workflow | `serverImageRepository`<br>`clientImageRepository` | Prefix changed from `<<your specific value>>/` to `IMAGE_REGISTRY/`; example `1.0.1/dpn-federator-server` is now `dpn-federator-server`.<br>Prefix changed from `<<your specific value>>/` to `IMAGE_REGISTRY/`; example `1.0.1/dpn-federator-client` is now `dpn-federator-client`. |
| Modified | IAM / infra | `federatorClient.storage.aws.bucket`<br>`dpn-vault-kms-unseal-role` | Client and server buckets changed from not a stated prerequisite to must exist before deployment; IRSA only, no S3 secrets.<br>Certificate Manager ServiceAccount changed from default with no dedicated role to this role also trusted for it. |
| Modified | Helm value | `cert.subject.altNames`<br>`fileShare` | Certificate Manager changed from `<<your specific value>>,<<your specific value>>` to the same plus the load-balancer DNS name `...elb.eu-west-2.amazonaws.com`.<br>Changed from `create: true` with `efs-sc`, `1Gi` and `pvc-dpn-certs-fileshare` to commented out in AWS values. |

---

## DPN REST Federator Gateway

See [Configure DPN REST Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `imagePullSecret`<br>`job.resilience.retryMaxAttempts`<br>`demoRunnerServer.vault.*` | New setting, default `ghcr-pull-secret`; empty skips `imagePullSecrets`; also attached to demo runner server and client pods.<br>New setting, demo runner client default `""`; renders `management.node.resilience.retry.maxAttempts` only when set.<br>New keys `uri`, `truststorePath`, `authMethod: approle`, `appRole.mountPath: approle`, `appRole.renewalIntervalSeconds: 3600`, `appRole.secretIdSecretName: dpn-rest-federator-server-secrets`, `appRole.secretIdSecretKey: VAULT_APPROLE_SECRET_ID`, `tlsEnabled: true`, `tlsBasePath: node-net/client` and `tlsKeystoreAlias: federator`. |
| Added | Chart template | `aws-load-balancer-type`<br>`aws-load-balancer-internal`<br>`SecretProviderClass`<br>`eks.amazonaws.com/role-arn` | New setting, `"nlb"` on REST federator and demo runner server load-balancer Services when `cloudProvider: aws`.<br>New setting, `"true"`.<br>New REST federator Secrets Manager provider for `BACKEND_API_KEY` and `VAULT_APPROLE_SECRET_ID` under `secretsManager.secretPrefix`.<br>New IRSA ServiceAccount annotation, set to `serviceAccount.irsaRoleArn` when `serviceAccount.create` is set. |
| Modified | Secret | `VAULT_APPROLE_ROLE_ID`, `VAULT_APPROLE_SECRET_ID` | In `dpn/<environment>-<cluster>/rest-federator/`, changed from published by `dpn-gha-rest-federator-role-id-creation.yaml` to stored by you in Secrets Manager before first deploy. |
| Modified | Helm value | `restFederatorServer.vault.appRole.roleId` | Demo runner AWS values fallback changed from `REPLACE_ME_VAULT_APPROLE_ROLE_ID` to `<<your specific value>>`. |
| Modified | Workflow | `dpn-gha-rest-federator-cd.yaml`<br>`dpn-gha-demo-runner-cd.yaml` | Image repository prefix changed from `<<your specific value>>/` to `${IMAGE_REGISTRY}`; example `1.0.1/dpn-rest-federator-server` is now `dpn-rest-federator-server`.<br>Image repository prefix changed from `${IMAGE_REGISTRY:-<<your specific value>>}` to `${IMAGE_REGISTRY}`; example `1.0.1/dpn-demo-runner-server` is now `dpn-demo-runner-server`. |
| Removed | Workflow | `dpn-gha-rest-federator-role-id-creation.yaml` | Removed. AppRole `rest-federator` was created by the workflow; it is now provisioned manually. |
| Removed | Script | `scripts/vault/setup-approle.sh`<br>`scripts/vault/rest-federator-policy.hcl` | Removed. No longer used by the guide; unchanged in `release-external/1.1.1`.<br>Removed. No longer used by the guide; unchanged in `release-external/1.1.1`. |

> **Cross-repo dependency:** deploy the REST Federator before the demo runner server (same namespace); it reads the CSI-synced `secret-id`.

---

## DPN Data Pipelines

See [Configure DPN Data Pipelines](../03-dpn-application-deployment/aws-gha-beta/02-configuration/07-configure-dpn-data-pipelines.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow | `dpn-gha-data-pipelines-cd.yaml`<br>`dpn-gha-self-service-cd.yaml` | New step **Check dpn-keycloak-secrets Exists**; fails if `KC_SERVICE_CLIENT_SECRET` is missing or empty.<br>New step **Check dpn-keycloak-secrets Exists**; fails if `KC_SERVICE_CLIENT_SECRET` is missing or empty. |
| Added | Secret | `dpn-keycloak-secrets` | New secret, now required in the deployment namespace, for example `ns-dpn-dp-01`, key `KC_SERVICE_CLIENT_SECRET`; not created outside the Keycloak namespace. |
| Added | Config JSON | `OAUTH2_PROXY_EXTERNAL_URL` | New key, `https://dpn-self-service-external.ns-dpn-dp-01.svc.cluster.local` in `.github/config/aws/dev-dpn01.json`. |
| Added | Helm value | `imagePullSecret`<br>`serviceAccount.create`<br>`serviceAccount.name`<br>`serviceAccount.irsaRoleArn`<br>`env.DPN_PRODUCER_SERVICE_ACCOUNT`<br>`env.DPN_REGISTRY_BACKUP_CONTAINER` | New setting, default `""` for consumer file extractor; `ghcr-pull-secret` in new `values/aws/dev-dpn01.yaml`.<br>New setting, default `""`; `true` in new `values/aws/dev-dpn01.yaml`.<br>New setting, default `dpn-consumer-file-extractor`.<br>New setting, default `""`.<br>New setting for Self Service, default `dpn-self-service`.<br>New setting for Self Service, default `""`; registry backup bucket is `dpn-self-service-dpconfig-<environment>-<cluster-no>-<account-id>-<region>`. |
| Modified | IAM / infra | `srcContainerName`, `targetContainerName`<br>`dpn-data-pipeline`<br>`ProducerDataProductBuckets` | Stage and target S3 buckets changed from created by the pipeline to created by you first; defaults `dp-consumer-stage` and `dp-consumer-target` in `blueprints/consumer/file/extractor/charts/values.yaml`; names `dpn-<environment>-<cluster-no>-dp-consumer-stage-<account-id>-<region>` and `dp-consumer-target-<environment>-<cluster-no>-<account-id>-<region>`.<br>IRSA policy changed from `Resource: arn:aws:s3:::*`, including `s3:CreateBucket`, to scoped statements.<br>New statement on `arn:aws:s3:::*-stage`, `*-stage/*`, `*-target` and `*-target/*`: `s3:CreateBucket`, `s3:DeleteBucket`, `s3:ListBucket`, `s3:GetBucketLocation` and object access. |
| Modified | Helm value | `imageTag`<br>`awsEndpointUrl` | Self Service changed from `latest` to `"1.0.0"`; AWS values use `"1.0.1"`.<br>Self Service changed from `""` to `https://s3.eu-west-2.amazonaws.com`; consumer file extractor changed from `<<your specific value>>` to `""`. |
| Modified | Workflow | `environment`<br>`imageTag` | `dpn-gha-self-service-cd.yaml` default changed from `test` to `dev`.<br>`dpn-gha-self-service-cd.yaml` default was not set; now `1.0.1`. |

> **Known gap:** S3 bucket names are global; reusing a data product name across environments or accounts fails with `BucketAlreadyExists`.

---

## DPN File Scan Service

See [Configure DPN File Scan Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/08-configure-dpn-file-scan-service.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `cloudProvider`<br>`imagePullSecret`<br>`secretsManager.enabled`<br>`secretsManager.secretPrefix`<br>`serviceAccount.create`<br>`serviceAccount.name`<br>`serviceAccount.irsaRoleArn`<br>`env.awsRegion`, `env.sourceBucket`, `env.destBucket`, `env.sqsQueueName` | New setting, chart default `"azure"`; `aws` in AWS values.<br>New setting, set to `ghcr-pull-secret` in AWS values.<br>New setting, default `false`.<br>New setting, default `""`.<br>New setting, default `false`; `true` in AWS values, required on AWS.<br>New setting, default `dpn-file-scan-service`.<br>New setting, default `""`; sets `eks.amazonaws.com/role-arn`.<br>New settings, default `""`. |
| Added | Workflow | `dpn-gha-file-scan-cd.yaml`<br>`containerName`, `serviceBusNamespace`, `serviceBusResourceGroup`, `serviceBusTopicName`, `eventGridResourceGroup`, `eventGridTopicResourceGroup`, `eventGridCustomTopicName` | New check on `tls-auth-secret`: fails early if `TRUSTSTORE_PASSWORD` is missing or empty.<br>Inputs of `dpn-gha-file-scan-prerequisites-cd.yaml` changed from `required: true` to `required: false`; ignored on AWS. (Azure) |
| Added | Config JSON | `IMAGE_REGISTRY`, `EFS_FILESYSTEM_ID`, `FILESCAN_*` | New check: fails if any value starts with `<`. |
| Modified | Config JSON | `FILESCAN_SOURCE_BUCKET`<br>`FILESCAN_DEST_BUCKET` | Changed from `<<your specific value>>` to `dp-consumer-raw-<environment>-<cluster-no>-<account-id>-<region>`.<br>Changed from `<<your specific value>>` to `dpn-<environment>-<cluster-no>-dp-consumer-stage-<account-id>-<region>`. |
| Modified | IAM / infra | `FILESCAN_SOURCE_BUCKET`, `FILESCAN_DEST_BUCKET` | Changed from not specified to created by you; the workflows do not create these S3 buckets. |
| Modified | Workflow | `imageRepository` | Changed from `<<your specific value>>/<path>` to `IMAGE_REGISTRY/<path>`; example `1.0.1/file-scan-service` is now `file-scan-service`. |
| Modified | Secret | `keyvault.otelOauthClientSecretName`<br>`keyvault.truststorePasswordSecretName` | On AWS, changed from `<app.name>-otel-truststore` key `oauth-client-secret` to `dpn-keycloak-secrets` key `KC_SERVICE_CLIENT_SECRET`.<br>Changed from synced to `<app.name>-otel-truststore` to `tls-auth-secret` key `TRUSTSTORE_PASSWORD`. |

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
