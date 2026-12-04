# Release 2.1.1 — Configuration Changes

This page lists every configuration-level change introduced since **Release 2.1.0**, organised by component. Each table marks an item as **Added**, **Removed**, or **Modified** so a participant already running Release 2.1.0 can see exactly what to review before upgrading.

This page covers **configuration and deployment surface only** (Helm values, pipeline and workflow inputs, secrets, endpoints, config JSON keys, values overlays). For narrative descriptions of each change, see the linked configuration guide for that component. Item is the path of the file that is added or modified (prefixed with the repository name); `<environment>-<cluster>` in a path is a placeholder for your environment file name (for example `dev-dpn01`). Where a value changed, Details shows `old` → `new`. The **Type** column is one of `Helm value`, `Chart template`, `Config JSON`, `Workflow` (GitHub Actions), `Pipeline` (Azure DevOps), `Secret`, `IAM / infra` or `Script`.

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
| Added | Pipeline | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-vault-https-cd.yaml` | New pipeline, deploys `-0N` releases only<br>`totalDpnCount`: total DPNs including the primary (`2` deploys `02`; `3` deploys `02` and `03`) |
| Added | Pipeline | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-vault-load-bundle-cd.yaml` | New pipeline, deploys `-0N` releases only<br>`totalDpnCount`: total DPNs including the primary (`2` deploys `02`; `3` deploys `02` and `03`) |
| Added | Pipeline | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-vault-approle-setup-cd.yaml` | New pipeline, deploys `-0N` releases only<br>`totalDpnCount`: total DPNs including the primary (`2` deploys `02`; `3` deploys `02` and `03`) |
| Added | Pipeline | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-certificate-manager-cd.yaml` | New pipeline, deploys `-0N` releases only<br>`totalDpnCount`: total DPNs including the primary (`2` deploys `02`; `3` deploys `02` and `03`) |
| Added | Pipeline | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-certificate-manager-rollback.yaml` | New pipeline<br>`totalDpnCount`: total DPNs including the primary |
| Added | Pipeline | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-certificate-manager-uninstall-cd.yaml` | New pipeline<br>`totalDpnCount`: total DPNs including the primary |
| Added | Pipeline | `dpn-federator-gateway/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-federator-cd.yaml` | New pipeline, deploys `-0N` releases only<br>`totalDpnCount`: total DPNs including the primary (`2` deploys `02`; `3` deploys `02` and `03`) |
| Added | Pipeline | `dpn-federator-gateway/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-federator-rollback.yaml` | New pipeline<br>`totalDpnCount`: total DPNs including the primary |
| Added | Pipeline | `dpn-federator-gateway/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-federator-uninstall-cd.yaml` | New pipeline<br>`totalDpnCount`: total DPNs including the primary |
| Added | Pipeline | `dpn-rest-federator-gateway/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-rest-federator-cd.yml` | New pipeline, deploys `-0N` releases only<br>`totalDpnCount`: total DPNs including the primary (`2` deploys `02`; `3` deploys `02` and `03`) |
| Added | Pipeline | `dpn-rest-federator-gateway/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-rest-federator-rollback.yml` | New pipeline<br>`totalDpnCount`: total DPNs including the primary |
| Added | Pipeline | `dpn-rest-federator-gateway/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-rest-federator-uninstall-cd.yml` | New pipeline<br>`totalDpnCount`: total DPNs including the primary |
| Added | Pipeline | `dpn-rest-federator-gateway/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-demo-runner-client-cd.yml` | New pipeline, deploys `-0N` releases only<br>`totalDpnCount`: total DPNs including the primary (`2` deploys `02`; `3` deploys `02` and `03`) |
| Added | Pipeline | `dpn-rest-federator-gateway/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-demo-runner-client-uninstall-cd.yml` | New pipeline<br>`totalDpnCount`: total DPNs including the primary |
| Added | Script | `dpn-federator-certificate-manager/.pipelines/scripts/shared-dpn-wiring-check.sh` | New script, called by the shared pipelines to check each instance uses only its own Vault and credentials |
| Added | Script | `dpn-federator-gateway/.pipelines/scripts/shared-dpn-wiring-check.sh` | New script, same as in `dpn-federator-certificate-manager` |
| Added | Script | `dpn-rest-federator-gateway/.pipelines/scripts/shared-dpn-wiring-check.sh` | New script, same as in `dpn-federator-certificate-manager` |
| Added | Helm value | `dpn-federator-certificate-manager/charts/vault-https/values-<environment>-<cluster>-0N.yaml` | New per-instance overlay, layered after `values-<environment>-<cluster>.yaml`<br>`fullnameOverride`: `dpn-vault-https-0N`<br>`service.aliasEnabled`: `false` |
| Added | Helm value | `dpn-federator-certificate-manager/charts/certificate-manager/values-<environment>-<cluster>-0N.yaml` | New per-instance overlay<br>`fullnameOverride`: `dpn-certificate-manager-0N`<br>`vault.uri`: `https://dpn-vault-https-0N.ns-dpn-01.svc.cluster.local:8200`<br>`vault.appRole.roleId`: `<role-id>` (AppRole role ID)<br>`oauth2.clientId`: `<client-id>`<br>`cert.subject.cn`: `<cn>`<br>`cert.subject.altNames`: `<sans>`<br>`otel.env.OTEL_SERVICE_NAME`: `dpn-certificate-manager-0N`<br>`keyvault.approleSecretName`: `VAULT-APPROLE-SECRET-ID-0N`<br>`keyvault.tokenSecretName`: `VAULT-TOKEN-0N`<br>`existingSecret.name`: `certificate-manager-0N-secrets` |
| Added | Helm value | `dpn-federator-gateway/charts/dpn-platform/values-<environment>-<cluster>-0N.yaml` | New per-instance overlay<br>`federatorServer.name`: `dpn-federator-server-N`<br>`federatorClient.name`: `dpn-federator-client-N`<br>`federatorServer.service.loadBalancerIP`, `federatorClient.service.loadBalancerIP`: `""`<br>`federatorServer.idp.clientId`, `federatorClient.idp.clientId`: `<client-id>`<br>`vaultConfig.uri`: `https://dpn-vault-https-0N.ns-dpn-01.svc.cluster.local:8200`<br>`vaultConfig.tokenSecretName`, `vaultConfig.appRole.secretIdSecretName`: `certificate-manager-0N-secrets`<br>`vaultConfig.appRole.roleId`: `<role-id>` |
| Added | Helm value | `dpn-rest-federator-gateway/charts/dpn-rest-federator/values-<environment>-<cluster>-0N.yaml` | New per-instance overlay<br>`restFederatorServer.name`: `dpn-rest-federator-server-N`<br>`restFederatorServer.service.loadBalancerIP`: `""`<br>`restFederatorServer.redis.host`: `dpn-rest-federator-redis-N.ns-dpn-01.svc.cluster.local`<br>`restFederatorServer.redis.prefix`: `federator-server-N`<br>`restFederatorServer.idp.clientId`: `<client-id>`<br>`restFederatorServer.vault.uri`: `https://dpn-vault-https-0N.ns-dpn-01.svc.cluster.local:8200`<br>`restFederatorServer.vault.tokenSecretName`, `restFederatorServer.vault.appRole.secretIdSecretName`: `certificate-manager-0N-secrets`<br>`restFederatorServer.vault.appRole.roleId`: `<role-id>`<br>`restFederatorServer.otel.serviceName`: `rest-federator-server-N` |
| Added | Helm value | `dpn-rest-federator-gateway/charts/dpn-redis/values-<environment>-<cluster>-0N.yaml` | New per-instance overlay<br>`redisCache.name`: `dpn-rest-federator-redis-N` |
| Added | Helm value | `dpn-rest-federator-gateway/charts/dpn-demo-runner-client/values-<environment>-<cluster>-0N.yaml` | New per-instance overlay (optional)<br>`job.name`, `job.env.senderFmarId`: `dpn-demo-runner-client-N`<br>`job.redis.host`: `dpn-rest-federator-redis-N.ns-dpn-01.svc.cluster.local`<br>`job.redis.prefix`: `federator-client-N`<br>`job.idp.clientId`: `<client-id>`<br>`job.clientProperties.configMapName`: `dpn-rest-federator-client-properties` → `dpn-rest-federator-client-N-properties`<br>`job.vault.uri`: `https://dpn-vault-https-0N.ns-dpn-01.svc.cluster.local:8200`<br>`job.vault.tokenSecretName`, `job.vault.appRole.secretIdSecretName`: `certificate-manager-0N-secrets`<br>`job.vault.appRole.roleId`: `<role-id>`<br>`job.otel.serviceName`: `demo-runner-client-N` |
| Added | Secret | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-vault-https-cd.yaml` | `VAULT-TOKEN-0N`: Key Vault secret (default `VAULT-TOKEN`), set by Vault Init |
| Added | Secret | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-vault-approle-setup-cd.yaml` | `VAULT-APPROLE-SECRET-ID-0N`: Key Vault secret (default `VAULT-APPROLE-SECRET-ID`) |
| Added | Secret | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-vault-load-bundle-cd.yaml` | Secure Files: `bootstrap-0N.key`, `certificate-0N.pem`, `ca-chain-0N.pem` |
| Added | Secret | `dpn-federator-certificate-manager/charts/certificate-manager/templates/secretproviderclass.yaml` | `certificate-manager-0N-secrets`: Secret (default `certificate-manager-secrets`) |
| Added | Chart template | `dpn-federator-certificate-manager/charts/certificate-manager/templates/configmap.yaml` | `dpn-certificate-manager-0N-config`: ConfigMap, named `<fullnameOverride>-config` |
| Modified | Helm value | `dpn-federator-gateway/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-federator-cd.yaml` | `federatorServer.configName`: `federator-server-config` → `dpn-federator-server-N-config`<br>`federatorClient.configName`: `federator-client-config` → `dpn-federator-client-N-config`<br>`federatorClient.connectionConfigName`: `federator-client-connection-config` → `dpn-federator-client-N-connection-config` |
| Modified | Helm value | `dpn-health-monitoring-service/charts/dpn-portal/values-dpn01.yaml` | `otherUiUrls`: adds `https://dpn-federator-client-N-external.ns-dpn-01.svc.cluster.local:8085/` and `https://dpn-vault-https-0N-lb.ns-dpn-01.svc.cluster.local:8200` per instance |
| Modified | Script | `dpn-authentication-service/charts/keycloak/scripts/configure-keycloak.sh` | `KC_UI_HOST_FEDERATOR_CLIENT_N`: added per instance, default `dpn-federator-client-N-external.ns-dpn-01.svc.cluster.local:8085`<br>`redirectUris`, `webOrigins`: `dpn-service-client` gets the `KC_UI_HOST_FEDERATOR_CLIENT_N` host<br>Script comment for `_2`/`_3`: `values-<env>-dpn01-02.yaml` client → shared DPN instances 02/03 (release `dpn-platform-0N`) |

> **Cross-repo dependency:** deploy the Certificate Manager before the federator, REST federator and demo runner client; client ID and `roleId` must match across all four overlays.

---

## DPN Vault Service and TLS Prerequisite Pipeline

See [Configure DPN Vault Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/01-configure-dpn-vault-service.md) and [Common DPN Configuration](../03-dpn-application-deployment/aws-gha-beta/02-configuration/00-common-dpn-configuration.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-tls-cd.yml` | `extraVaultSans`: `""` (new input; DNS names added to `bootstrap.csr` only) |
| Added | Workflow | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-prerequisite-pipeline.yaml` | `extraVaultSans`: `""` (new input; DNS names added to `bootstrap.csr` only) |
| Added | Secret | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-certificate-manager-role-id-creation.yaml` | `dpn/<environment>-<cluster>/rest-federator/VAULT_APPROLE_SECRET_ID`: stored in Secrets Manager<br>`dpn/<environment>-<cluster>/rest-federator/VAULT_APPROLE_ROLE_ID`: stored in Secrets Manager |
| Modified | Workflow | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-tls-cd.yml` | GitHub Environment: `<environment>-<cluster>` → `aws-<environment>-<cluster>`<br>`targetNamespace`: `ns-dpn-01` / `ns-dpn-health-01` → also `ns-dpn-dp-01` |
| Modified | Workflow | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-vault-load-bundle-cd.yaml` | GitHub Environment: `<environment>-<cluster>` → `<cloud>-<environment>-<cluster>`<br>`vault.key`, `vault.pub` → `bootstrap.key`, `bootstrap.pub` |
| Modified | Script | `dpn-federator-certificate-manager/.github/config/scripts/create-dpn-tls.sh` | `certs/vault.key`, `certs/vault.csr` → `certs/bootstrap.key`, `certs/bootstrap.csr` |
| Modified | Script | `dpn-federator-certificate-manager/.github/config/scripts/load-bootstrap-bundle.sh` | `KEY_FILE`: `/tmp/vault.key` → `/tmp/bootstrap.key`<br>`PUB_FILE`: `/tmp/vault.pub` → `/tmp/bootstrap.pub` |
| Modified | Script | `dpn-federator-certificate-manager/.github/config/scripts/vault-init.sh` | `runVaultInit`: enable KV v2 + audit logging → also waits for Vault, initialises if needed, waits for auto-unseal |
| Modified | Secret | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-vault-load-bundle-cd.yaml` | `BOOTSTRAP_KEY`: `VAULT_KEY` → `BOOTSTRAP_KEY` |
| Modified | Secret | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-tls-cd.yml` | `DPN_TLS_CLIENT_P12_PASSWORD`: `dsm-client.p12` → `dpn-client.p12` |

---

## DPN Authentication Service

See [Configure DPN Authentication Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/02-configure-dpn-authentication-service.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Script | `dpn-authentication-service/charts/keycloak/scripts/configure-keycloak.sh` | `KC_UI_HOST_JAEGER_PROXY`: `dpn-oauth2-proxy-jaeger.ns-dpn-health-01.svc.cluster.local:16686`<br>`KC_UI_HOST_PERSES_PROXY`: `dpn-oauth2-proxy-perses.ns-dpn-health-01.svc.cluster.local:8083`<br>`KC_UI_HOST_OPENSEARCH_DASHBOARDS_PROXY`: `dpn-oauth2-proxy-osd.ns-dpn-health-01.svc.cluster.local:5601` |
| Modified | Helm value | `dpn-authentication-service/charts/keycloak/values/aws/<environment>-<cluster>.yaml` | `cloudProvider`: `azure` → `aws` (chart default `azure`)<br>`service.loadBalancer.loadBalancerIP`: `<<your specific value>>` (ignored when `cloudProvider: aws`) |
| Modified | Chart template | `dpn-authentication-service/charts/keycloak/templates/keycloak-service.yaml` | `azure-load-balancer-internal: "true"` → `aws-load-balancer-type: "external"`, `aws-load-balancer-nlb-target-type: "ip"`, `aws-load-balancer-scheme: "internal"` when `cloudProvider: aws`<br>`spec.loadBalancerIP`: rendered → ignored when `cloudProvider: aws` |

---

## DPN Health Monitoring Service

See [Configure DPN Health Monitoring Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/03-configure-dpn-health-monitoring-service.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow | `dpn-health-monitoring-service/.github/workflows/dpn-gha-health-monitoring-cd-install.yaml` | New **Validate Required Secrets** job, runs before Kafka |
| Added | Workflow | `dpn-health-monitoring-service/.github/workflows/dpn-gha-validate-required-secrets.yaml` | New reusable workflow; fails if `tls-auth-secret` keys `KEYSTORE_PASSWORD`, `TRUSTSTORE_PASSWORD` (in `ns-dpn-health-01`) or `ADMIN_PASSWORD`, `KIBANASERVER_PASSWORD`, `DATAWRITER_PASSWORD` (under `dpn/<environment>-<cluster>/opensearch/`) are missing |
| Added | Helm value | `dpn-health-monitoring-service/charts/oauth2-proxy/values.yaml` | `cloudProvider`: `"azure"` (`"aws"` in AWS values)<br>`imagePullSecret`: `""`<br>`secretsManager.secretPrefix`: `""`<br>`serviceAccount.create`: `false`<br>`serviceAccount.name`: `dpn-oauth2-proxy`<br>`serviceAccount.irsaRoleArn`: `""` |
| Added | Helm value | `dpn-health-monitoring-service/charts/opensearch/values.yaml` | `cloudProvider`: `"azure"` |
| Added | Helm value | `dpn-health-monitoring-service/charts/opensearch/values/aws/<environment>-<cluster>.yaml` | `cloudProvider`: `"aws"` |
| Added | Helm value | `dpn-health-monitoring-service/charts/jaeger/values.yaml` | `imagePullSecret`: `""` |
| Added | Helm value | `dpn-health-monitoring-service/charts/thanos/values.yaml` | `imagePullSecret`: `""` |
| Added | Chart template | `dpn-health-monitoring-service/charts/kafka-stack/templates/zookeeper-kafka.yaml` | `imagePullSecret`: `imagePullSecrets` rendered when set (empty skips) |
| Added | Chart template | `dpn-health-monitoring-service/charts/kafka-stack/templates/zookeeper-kafka-lb.yaml` | `imagePullSecret`: `imagePullSecrets` rendered when set (empty skips) |
| Added | Helm value | `dpn-health-monitoring-service/charts/thanos/objstore-aws.yaml` | New file<br>`type`: `S3`<br>`config.bucket`: `"thanos-bucket name"`<br>`config.endpoint`: `s3.eu-west-2.amazonaws.com`<br>`config.region`: `eu-west-2` |
| Modified | Secret | `dpn-health-monitoring-service/.github/workflows/dpn-gha-prometheus-cd.yaml` | `dpn-mon-storage-connection-string`: not created on AWS → created from `charts/thanos/objstore-aws.yaml` (key `objstore.yml`) |
| Modified | Workflow | `dpn-health-monitoring-service/.github/workflows/dpn-gha-health-monitoring-cd-install.yaml` | `otelImageRepository`: prefix `<<your specific value>>/` → `IMAGE_REGISTRY/`; example `1.0.1/opentelemetry-collector-contrib` → `opentelemetry-collector-contrib`<br>`portalImageRepository`: prefix `<<your specific value>>/` → `IMAGE_REGISTRY/`; default `1.0.1/dpn-portal` → `dpn-portal` |
| Modified | Workflow | `dpn-health-monitoring-service/.github/workflows/dpn-gha-portal-cd.yaml` | `imageRepository`: prefix `<<your specific value>>/` → `IMAGE_REGISTRY/`; default `1.0.1/dpn-portal` → `dpn-portal` |
| Modified | Workflow | `dpn-health-monitoring-service/.github/workflows/dpn-gha-oauth2-proxy-cd.yaml` | `externalUrl` (Jaeger proxy, AWS): chart default → `https://dpn-oauth2-proxy-jaeger.<namespace>.svc.cluster.local:16686` |
| Modified | Helm value | `dpn-health-monitoring-service/charts/dpn-portal/values/aws/<environment>-<cluster>.yaml` | `otherUiUrls` (Perses): `https://k8s-...elb.eu-west-2.amazonaws.com:8083` → `https://dpn-observability.ns-dpn-health-01.svc.cluster.local:8083`<br>Federator client `url` and `probe_url`: `dpn-federator-gateway-client.ns-dpn-01...:8085` → `dpn-federator-client-1-external.ns-dpn-01...:8085` |

---

## DPN Federator Gateway and Certificate Manager

See [Configure DPN Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/05-configure-dpn-federator-gateway.md) and [Configure DPN Certificate Manager](../03-dpn-application-deployment/aws-gha-beta/02-configuration/04-configure-dpn-certificate-manager.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `dpn-federator-gateway/charts/dpn-platform/values.yaml` | `cloudProvider`: `azure` (`aws` in AWS values)<br>`imagePullSecret`: `""` (`ghcr-pull-secret` in AWS values)<br>`serviceAccount.create`: `false`<br>`serviceAccount.name`: `dpn-federator-gateway`<br>`serviceAccount.irsaRoleArn`: `""` |
| Modified | Helm value | `dpn-federator-gateway/charts/dpn-platform/values/aws/<environment>-<cluster>.yaml` | `federatorServer.service.lbPort`: `50051` → `443` |
| Modified | IAM / infra | `dpn-federator-gateway/charts/dpn-platform/values/aws/<environment>-<cluster>.yaml` | `federatorClient.storage.aws.bucket`: client and server buckets not a stated prerequisite → must exist before deployment (IRSA only, no S3 secrets) |
| Added | Workflow | `dpn-federator-gateway/.github/workflows/dpn-gha-federator-gateway-cd.yaml` | `tls-auth-secret` check: fails early if missing, or if `KEYSTORE_PASSWORD`, `TRUSTSTORE_PASSWORD` are empty |
| Modified | Workflow | `dpn-federator-gateway/.github/workflows/dpn-gha-federator-gateway-cd.yaml` | `serverImageRepository`: prefix `<<your specific value>>/` → `IMAGE_REGISTRY/`; example `1.0.1/dpn-federator-server` → `dpn-federator-server`<br>`clientImageRepository`: prefix `<<your specific value>>/` → `IMAGE_REGISTRY/`; example `1.0.1/dpn-federator-client` → `dpn-federator-client` |
| Added | Chart template | `dpn-federator-gateway/charts/dpn-platform/templates/federator-server-lb-service.yaml` | `aws-load-balancer-type`: `"nlb"` (`cloudProvider: aws`)<br>`aws-load-balancer-internal`: `"true"` (internal NLB) |
| Added | Chart template | `dpn-federator-gateway/charts/dpn-platform/templates/serviceaccount.yaml` | New file; `eks.amazonaws.com/role-arn`: `serviceAccount.irsaRoleArn` (`cloudProvider: aws`, `serviceAccount.create`) |
| Added | Workflow | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-certificate-manager-cd.yaml` | `tls-auth-secret` check: fails early if missing |
| Modified | Helm value | `dpn-federator-certificate-manager/charts/certificate-manager/values/aws/<environment>-<cluster>.yaml` | `cert.subject.altNames`: `<<your specific value>>,<<your specific value>>` → same plus the load-balancer DNS name `...elb.eu-west-2.amazonaws.com`<br>`fileShare`: `create: true` (`efs-sc`, `1Gi`, `pvc-dpn-certs-fileshare`) → commented out |
| Modified | IAM / infra | `dpn-federator-certificate-manager/charts/certificate-manager/values/aws/<environment>-<cluster>.yaml` | `dpn-vault-kms-unseal-role`: default ServiceAccount, no dedicated role → role also trusted for the Certificate Manager ServiceAccount |

---

## DPN REST Federator Gateway

See [Configure DPN REST Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Chart template | `dpn-rest-federator-gateway/charts/dpn-rest-federator/templates/rest-federator-server-deployment.yaml` | `imagePullSecret`: `imagePullSecrets` rendered when set (`ghcr-pull-secret` in AWS values; empty skips)<br>`serviceAccount.name`: `serviceAccountName` set when `cloudProvider: aws` and `serviceAccount.create` |
| Added | Chart template | `dpn-rest-federator-gateway/charts/dpn-demo-runner-server/templates/demo-runner-server-deployment.yaml` | `imagePullSecret`: `imagePullSecrets` rendered when set (`ghcr-pull-secret` in AWS values; empty skips) |
| Added | Chart template | `dpn-rest-federator-gateway/charts/dpn-demo-runner-client/templates/demo-runner-client-job.yaml` | `imagePullSecret`: `imagePullSecrets` rendered when set (`ghcr-pull-secret` in AWS values; empty skips) |
| Added | Helm value | `dpn-rest-federator-gateway/charts/dpn-demo-runner-client/values.yaml` | `job.resilience.retryMaxAttempts`: `""` |
| Added | Chart template | `dpn-rest-federator-gateway/charts/dpn-demo-runner-client/templates/demo-runner-client-config.yaml` | `job.resilience.retryMaxAttempts`: renders `management.node.resilience.retry.maxAttempts` only when set |
| Added | Chart template | `dpn-rest-federator-gateway/charts/dpn-demo-runner-server/templates/demo-runner-server-config.yaml` | `demoRunnerServer.vault.uri`, `truststorePath`, `authMethod`, `tlsEnabled`, `tlsBasePath`, `tlsKeystoreAlias`: rendered into the server config<br>`demoRunnerServer.vault.appRole.mountPath`, `appRole.renewalIntervalSeconds`: rendered into the server config |
| Added | Chart template | `dpn-rest-federator-gateway/charts/dpn-rest-federator/templates/rest-federator-server-lb-service.yaml` | `aws-load-balancer-type`: `"nlb"` (`cloudProvider: aws`)<br>`aws-load-balancer-internal`: `"true"` |
| Added | Chart template | `dpn-rest-federator-gateway/charts/dpn-demo-runner-server/templates/demo-runner-server-lb-service.yaml` | `aws-load-balancer-type`: `"nlb"` (`cloudProvider: aws`)<br>`aws-load-balancer-internal`: `"true"` |
| Added | Chart template | `dpn-rest-federator-gateway/charts/dpn-rest-federator/templates/rest-federator-server-secretproviderclass.yaml` | New `SecretProviderClass`: `BACKEND_API_KEY`, `VAULT_APPROLE_SECRET_ID` read from Secrets Manager under `secretsManager.secretPrefix` |
| Added | Chart template | `dpn-rest-federator-gateway/charts/dpn-rest-federator/templates/serviceaccount.yaml` | New file; `eks.amazonaws.com/role-arn`: `serviceAccount.irsaRoleArn` (`serviceAccount.create`) |
| Modified | Secret | `dpn-rest-federator-gateway/.github/workflows/dpn-gha-rest-federator-cd.yaml` | `VAULT_APPROLE_ROLE_ID`, `VAULT_APPROLE_SECRET_ID` in `dpn/<environment>-<cluster>/rest-federator/`: published by `dpn-gha-rest-federator-role-id-creation.yaml` → stored by you in Secrets Manager before first deploy |
| Modified | Helm value | `dpn-rest-federator-gateway/charts/dpn-demo-runner-server/values/aws/<environment>-<cluster>.yaml` | `demoRunnerServer.vault.appRole.roleId`: `REPLACE_ME_VAULT_APPROLE_ROLE_ID` → `<<your specific value>>` |
| Modified | Helm value | `dpn-rest-federator-gateway/charts/dpn-demo-runner-client/values/aws/<environment>-<cluster>.yaml` | `job.vault.appRole.roleId`: `REPLACE_ME_VAULT_APPROLE_ROLE_ID` → `<<your specific value>>` |
| Modified | Workflow | `dpn-rest-federator-gateway/.github/workflows/dpn-gha-rest-federator-cd.yaml` | Image repository prefix `<<your specific value>>/` → `${IMAGE_REGISTRY}`; example `1.0.1/dpn-rest-federator-server` → `dpn-rest-federator-server` |
| Modified | Workflow | `dpn-rest-federator-gateway/.github/workflows/dpn-gha-demo-runner-cd.yaml` | Image repository prefix `${IMAGE_REGISTRY:-<<your specific value>>}` → `${IMAGE_REGISTRY}`; example `1.0.1/dpn-demo-runner-server` → `dpn-demo-runner-server` |
| Removed | Workflow | `dpn-rest-federator-gateway/.github/workflows/dpn-gha-rest-federator-role-id-creation.yaml` | Removed from the guide; AppRole `rest-federator` created by the workflow → provisioned manually; file unchanged in `release-external/1.1.1` |
| Removed | Script | `dpn-rest-federator-gateway/scripts/vault/setup-approle.sh` | No longer used by the guide; unchanged in `release-external/1.1.1` |
| Removed | Script | `dpn-rest-federator-gateway/scripts/vault/rest-federator-policy.hcl` | No longer used by the guide; unchanged in `release-external/1.1.1` |

> **Cross-repo dependency:** deploy the REST Federator before the demo runner server (same namespace); it reads the CSI-synced `secret-id`.

---

## DPN Data Pipelines

See [Configure DPN Data Pipelines](../03-dpn-application-deployment/aws-gha-beta/02-configuration/07-configure-dpn-data-pipelines.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow | `dpn-data-pipelines/.github/workflows/dpn-gha-data-pipelines-cd.yaml` | New **Check dpn-keycloak-secrets Exists** step: fails if `KC_SERVICE_CLIENT_SECRET` is missing or empty |
| Added | Workflow | `dpn-data-pipelines/.github/workflows/dpn-gha-self-service-cd.yaml` | New **Check dpn-keycloak-secrets Exists** step: fails if `KC_SERVICE_CLIENT_SECRET` is missing or empty |
| Added | Secret | `dpn-data-pipelines/.github/workflows/dpn-gha-data-pipelines-cd.yaml` | `dpn-keycloak-secrets`: key `KC_SERVICE_CLIENT_SECRET` now required in the deployment namespace (for example `ns-dpn-dp-01`); not created outside the Keycloak namespace |
| Added | Secret | `dpn-data-pipelines/.github/workflows/dpn-gha-self-service-cd.yaml` | `dpn-keycloak-secrets`: key `KC_SERVICE_CLIENT_SECRET` now required in the deployment namespace (for example `ns-dpn-dp-01`); not created outside the Keycloak namespace |
| Added | Config JSON | `dpn-data-pipelines/.github/config/aws/<environment>-<cluster>.json` | `OAUTH2_PROXY_EXTERNAL_URL`: `https://dpn-self-service-external.ns-dpn-dp-01.svc.cluster.local` |
| Added | Helm value | `dpn-data-pipelines/blueprints/consumer/file/extractor/charts/values.yaml` | `imagePullSecret`: `""`<br>`serviceAccount.create`: `""`<br>`serviceAccount.name`: `dpn-consumer-file-extractor`<br>`serviceAccount.irsaRoleArn`: `""` |
| Added | Helm value | `dpn-data-pipelines/blueprints/consumer/file/extractor/charts/values/aws/<environment>-<cluster>.yaml` | New file<br>`imagePullSecret`: `ghcr-pull-secret`<br>`serviceAccount.create`: `true`<br>`serviceAccount.name`: `dpn-consumer-file-extractor`<br>`serviceAccount.irsaRoleArn`: `<<your specific value>>` |
| Added | Helm value | `dpn-data-pipelines/blueprints/consumer/topic/extractor/charts/values.yaml` | `imagePullSecret`: `""`<br>`serviceAccount.create`: `""`<br>`serviceAccount.name`: `dpn-consumer-topic-extractor`<br>`serviceAccount.irsaRoleArn`: `""` |
| Added | Helm value | `dpn-data-pipelines/blueprints/consumer/topic/extractor/charts/values/aws/<environment>-<cluster>.yaml` | New file<br>`imagePullSecret`: `ghcr-pull-secret`<br>`serviceAccount.create`: `true`<br>`serviceAccount.name`: `dpn-consumer-topic-extractor`<br>`serviceAccount.irsaRoleArn`: `<<your specific value>>` |
| Added | Helm value | `dpn-data-pipelines/blueprints/producer/file/adaptor/charts/values.yaml` | `imagePullSecret`: `""`<br>`serviceAccount.create`: `""`<br>`serviceAccount.name`: `dpn-producer-file-adaptor`<br>`serviceAccount.irsaRoleArn`: `""` |
| Added | Helm value | `dpn-data-pipelines/blueprints/producer/file/adaptor/charts/values/aws/<environment>-<cluster>.yaml` | New file<br>`imagePullSecret`: `ghcr-pull-secret`<br>`serviceAccount.create`: `true`<br>`serviceAccount.name`: `dpn-producer-file-adaptor`<br>`serviceAccount.irsaRoleArn`: `<<your specific value>>` |
| Added | Helm value | `dpn-data-pipelines/blueprints/producer/topic/adaptor/charts/values.yaml` | `imagePullSecret`: `""`<br>`serviceAccount.create`: `""`<br>`serviceAccount.name`: `dpn-producer-topic-adaptor`<br>`serviceAccount.irsaRoleArn`: `""` |
| Added | Helm value | `dpn-data-pipelines/blueprints/producer/topic/adaptor/charts/values/aws/dev-dpn02.yaml` | New file (named `dev-dpn02.yaml` in the release)<br>`imagePullSecret`: `ghcr-pull-secret` |
| Added | Helm value | `dpn-data-pipelines/service/charts/values.yaml` | `env.DPN_PRODUCER_SERVICE_ACCOUNT`: `dpn-self-service`<br>`env.DPN_REGISTRY_BACKUP_CONTAINER`: `""` (registry backup bucket `dpn-self-service-dpconfig-<environment>-<cluster-no>-<account-id>-<region>`)<br>`serviceAccount.irsaRoleArn`: `""` |
| Modified | Helm value | `dpn-data-pipelines/service/charts/values.yaml` | `imageTag`: `latest` → `"1.0.0"`<br>`awsEndpointUrl`: `""` → `https://s3.eu-west-2.amazonaws.com` |
| Modified | Helm value | `dpn-data-pipelines/service/charts/values/aws/<environment>-<cluster>.yaml` | `imageTag`: `"1.0.0"` → `"1.0.1"` |
| Modified | Helm value | `dpn-data-pipelines/blueprints/consumer/file/extractor/charts/values.yaml` | `awsEndpointUrl`: `<<your specific value>>` → `""` |
| Modified | IAM / infra | `dpn-data-pipelines/blueprints/consumer/file/extractor/charts/values/aws/<environment>-<cluster>.yaml` | `srcContainerName`, `targetContainerName`: stage and target S3 buckets created by the pipeline → created by you first; defaults `dp-consumer-stage` / `dp-consumer-target` in `charts/values.yaml`; names `dpn-<environment>-<cluster-no>-dp-consumer-stage-<account-id>-<region>` and `dp-consumer-target-<environment>-<cluster-no>-<account-id>-<region>` |
| Modified | IAM / infra | `AWS IAM (no repo file)` | `dpn-data-pipeline` IRSA policy: `Resource: arn:aws:s3:::*` (incl. `s3:CreateBucket`) → scoped statements<br>`ProducerDataProductBuckets`: added statement on `arn:aws:s3:::*-stage`, `*-stage/*`, `*-target`, `*-target/*`: `s3:CreateBucket`, `s3:DeleteBucket`, `s3:ListBucket`, `s3:GetBucketLocation`, object access |
| Modified | Workflow | `dpn-data-pipelines/.github/workflows/dpn-gha-self-service-cd.yaml` | `environment`: default `test` → `dev`<br>`imageTag`: default none → `1.0.1` |

> **Known gap:** S3 bucket names are global; reusing a data product name across environments or accounts fails with `BucketAlreadyExists`.

---

## DPN File Scan Service

See [Configure DPN File Scan Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/08-configure-dpn-file-scan-service.md). AWS GHA only.

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `dpn-file-scan-service/charts/file-scan-service/values.yaml` | `cloudProvider`: `"azure"` (`aws` in AWS values)<br>`secretsManager.enabled`: `false` (`true` in AWS values, required on AWS)<br>`secretsManager.secretPrefix`: `""`<br>`serviceAccount.create`: `false`<br>`serviceAccount.name`: `dpn-file-scan-service`<br>`serviceAccount.irsaRoleArn`: `""` (sets `eks.amazonaws.com/role-arn`)<br>`env.awsRegion`, `env.sourceBucket`, `env.destBucket`, `env.sqsQueueName`: `""` |
| Added | Chart template | `dpn-file-scan-service/charts/file-scan-service/templates/deployment.yaml` | `imagePullSecret`: `imagePullSecrets` rendered when set (`ghcr-pull-secret` in AWS values) |
| Added | Workflow | `dpn-file-scan-service/.github/workflows/dpn-gha-file-scan-cd.yaml` | `tls-auth-secret` check: fails early if `TRUSTSTORE_PASSWORD` is missing or empty |
| Modified | Workflow | `dpn-file-scan-service/.github/workflows/dpn-gha-file-scan-prerequisites-cd.yaml` | `containerName`, `serviceBusNamespace`, `serviceBusResourceGroup`, `serviceBusTopicName`, `eventGridResourceGroup`, `eventGridTopicResourceGroup`, `eventGridCustomTopicName`: `required: true` → `required: false` (Azure only, ignored on AWS) |
| Added | Config JSON | `dpn-file-scan-service/.github/config/aws/<environment>-<cluster>.json` | `IMAGE_REGISTRY`, `EFS_FILESYSTEM_ID`, `FILESCAN_*`: new check fails if any value starts with `<` |
| Modified | Config JSON | `dpn-file-scan-service/.github/config/aws/<environment>-<cluster>.json` | `FILESCAN_SOURCE_BUCKET`: `<<your specific value>>` → `dp-consumer-raw-<environment>-<cluster-no>-<account-id>-<region>`<br>`FILESCAN_DEST_BUCKET`: `<<your specific value>>` → `dpn-<environment>-<cluster-no>-dp-consumer-stage-<account-id>-<region>` |
| Modified | IAM / infra | `dpn-file-scan-service/.github/config/aws/<environment>-<cluster>.json` | `FILESCAN_SOURCE_BUCKET`, `FILESCAN_DEST_BUCKET`: S3 buckets not specified → created by you (not created by the workflows) |
| Modified | Workflow | `dpn-file-scan-service/.github/workflows/dpn-gha-file-scan-cd.yaml` | `imageRepository`: `<<your specific value>>/<path>` → `IMAGE_REGISTRY/<path>`; example `1.0.1/file-scan-service` → `file-scan-service` |
| Modified | Secret | `dpn-file-scan-service/charts/file-scan-service/templates/deployment.yaml` | `keyvault.otelOauthClientSecretName` (AWS): `<app.name>-otel-truststore` key `oauth-client-secret` → `dpn-keycloak-secrets` key `KC_SERVICE_CLIENT_SECRET`<br>`keyvault.truststorePasswordSecretName`: synced to `<app.name>-otel-truststore` → `tls-auth-secret` key `TRUSTSTORE_PASSWORD` |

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
