# Release 2.1.2 — Configuration Changes

This page lists every configuration-level change introduced since **Release 2.1.1**, organised by component. Each table marks an item as **Added**, **Removed**, or **Modified** so a participant already running Release 2.1.1 can see exactly what to review before upgrading. Details show changes as `old` → `new`.

This page covers **configuration and deployment surface only** (Helm values, pipeline and workflow inputs, secrets, config JSON keys, firewall rules). For narrative descriptions of each change, see the linked configuration guide for that component. Item is the path of the file that is added or modified (prefixed with the repository name); `<environment>-<cluster>` in a path is a placeholder for your environment file name (for example `dev-dpn01`). Where a change does not apply to every deployment path, the Details column names the paths it applies to: **AWS** (AWS GitHub Actions), **Azure GHA** (Azure GitHub Actions) or **Azure ADO** (Azure DevOps). Authentication Service and REST Federator Gateway are released as `1.1.2`; all other components as `2.1.2`. The Type column is one of `Helm value`, `Chart template`, `Config JSON`, `Workflow` (GitHub Actions), `Pipeline` (Azure DevOps), `Secret`, `IAM / infra` or `Script`.

---

## Table of Contents

- [DPN Vault Service](#dpn-vault-service)
- [DPN Authentication Service](#dpn-authentication-service)
- [DPN Health Monitoring Service](#dpn-health-monitoring-service)
- [DPN Federator Certificate Manager](#dpn-federator-certificate-manager)
- [DPN Federator Gateway](#dpn-federator-gateway)
- [DPN REST Federator Gateway](#dpn-rest-federator-gateway)
- [DPN Data Pipelines](#dpn-data-pipelines)
- [DPN File Scan Service](#dpn-file-scan-service)
- [Common Configuration, Firewall Rules and Shared DPN Workflows](#common-configuration-firewall-rules-and-shared-dpn-workflows)
- [Upgrade Checklist](#upgrade-checklist)

---

## DPN Vault Service

See [Configure DPN Vault Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/01-configure-dpn-vault-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/01-configure-dpn-vault-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/01-configure-dpn-vault-service.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-tls-cd.yml` | `extraVaultSans`: `""` (new input, AWS) |
| Added | Workflow | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-prerequisite-pipeline-cd.yaml` | New workflow |
| Added | Workflow | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-shared-vault-https-cd.yaml` | New workflow for Vault instances `02`..`N` (AWS, Azure GHA) |
| Added | Workflow | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-shared-vault-load-bundle-cd.yaml` | New workflow for Vault instances `02`..`N` (AWS, Azure GHA) |
| Added | Workflow | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-shared-vault-approle-setup-cd.yaml` | New workflow for Vault instances `02`..`N` (AWS, Azure GHA) |
| Added | Config JSON | `dpn-federator-certificate-manager/.github/config/azure/<environment>-<cluster>.json` | `IMAGE_REGISTRY`: `ghcr.io/energy-dsi` (Azure GHA) |
| Added | Helm value | `dpn-federator-certificate-manager/charts/vault-https/values.yaml` | `imagePullSecret`: `ghcr-pull-secret`<br>`seal.awsKms.region`: `""`<br>`seal.awsKms.kmsKeyArn`: `""`<br>`secretsManager.secretPrefix`: `""` |
| Modified | Workflow | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-tls-cd.yml` | Display name: `DPN CD - Prerequisite Pipeline (AWS Universal TLS) #1` → `DPN CD - Prerequisite Pipeline (Azure/AWS Universal TLS) #1` |
| Modified | Workflow | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-vault-load-bundle-cd.yaml` | GitHub Environment: `<cloud>-<environment>-<cluster>` → `<environment>-<cluster>` for `cloud: azure` |
| Modified | Workflow | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-vault-https-cd.yaml` | `vaultImageRepository`: `<<your specific value>>/<path>` → `${IMAGE_REGISTRY}/<path>` (AWS, Azure GHA) |
| Modified | Secret | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-vault-load-bundle-cd.yaml` | `BOOTSTRAP_KEY`: `VAULT_KEY` → `BOOTSTRAP_KEY` (Azure GHA) |
| Modified | Chart template | `dpn-federator-certificate-manager/charts/vault-https/templates/deployment.yaml` | `strategy`: unset → `Recreate`<br>IRSA annotation rendered when `serviceAccount.create` → when `serviceAccount.create` or `serviceAccount.name` is set (AWS) |

---

## DPN Authentication Service

See [Configure DPN Authentication Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/02-configure-dpn-authentication-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/02-configure-dpn-authentication-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/02-configure-dpn-authentication-service.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Script | `dpn-authentication-service/charts/keycloak/scripts/configure-keycloak.sh` | `KC_UI_HOST_FEDERATOR_CLIENT_3`: `dpn-service-client` redirect URIs `_1`, `_2` → `_1`, `_2`, `_3` (AWS, Azure GHA) |
| Added | Config JSON | `dpn-authentication-service/.github/config/aws/<environment>-<cluster>.json` | `OAUTH2_PROXY_EXTERNAL_URL`: `https://dpn-self-service-external.ns-dpn-dp-01.svc.cluster.local` (AWS) |
| Added | Config JSON | `dpn-authentication-service/.github/config/azure/<environment>-<cluster>.json` | `IMAGE_REGISTRY`: `ghcr.io/energy-dsi` (Azure GHA) |
| Added | Workflow | `dpn-authentication-service/.github/workflows/dpn-gha-keycloak-rollback.yaml` | New workflow (AWS, Azure GHA) |
| Added | Workflow | `dpn-authentication-service/.github/workflows/dpn-gha-keycloak-uninstall.yaml` | New workflow (AWS, Azure GHA) |
| Added | Pipeline | `dpn-authentication-service/.pipelines/azure-pipelines/cd-pipelines/dpn-keycloak-rollback-cd.yaml` | New pipeline (Azure ADO) |
| Modified | Workflow | `dpn-authentication-service/.github/workflows/dpn-gha-keycloak-cd.yaml` | `keycloakImageRepository`: `<<your specific value>>/<path>` → `${IMAGE_REGISTRY}/<path>` (AWS, Azure GHA)<br>`postgresImageRepository`: `<<your specific value>>/<path>` → `${IMAGE_REGISTRY}/<path>` (AWS, Azure GHA) |
| Modified | Helm value | `dpn-authentication-service/charts/keycloak/values.yaml` | `image.tag`: `26.3.2` → `26.8.2-3` |
| Modified | Helm value | `dpn-authentication-service/charts/keycloak/values/aws/<environment>-<cluster>.yaml` | AWS values files: `dev-dpn01`, `dev-dpn02`, `test-dpn01`, `test-dpn02` → `dev-dpn01` only |
| Modified | Pipeline | `dpn-authentication-service/.pipelines/azure-pipelines/cd-pipelines/dpn-keycloak-cd.yaml` | `quay.io/keycloak/keycloak:26.3.2` → `26.8.2-3` (Azure ADO) |
| Modified | Chart template | `dpn-authentication-service/charts/keycloak/templates/keycloak-deployment.yaml` | `JAVA_TOOL_OPTIONS`: unset → `-XX:-UseBASE64Intrinsics` (Keycloak container) |

---

## DPN Health Monitoring Service

See [Configure DPN Health Monitoring Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/03-configure-dpn-health-monitoring-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/03-configure-dpn-health-monitoring-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/03-configure-dpn-health-monitoring-service.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `path not found in release-external` | `provisioning.datasourceUrl`: `http://dpn-prometheus-health-ui:9081` |
| Added | Helm value | `dpn-health-monitoring-service/charts/prometheus/prometheus-community-values.yaml` | `prometheusHealthUi.loadBalancerIP`: `<<your specific value>>` |
| Added | Config JSON | `dpn-health-monitoring-service/.github/config/azure/<environment>-<cluster>.json` | `IMAGE_REGISTRY`: `ghcr.io/energy-dsi` (Azure GHA) |
| Added | Workflow | `dpn-health-monitoring-service/.github/workflows/dpn-gha-validate-required-secrets.yaml` | New workflow (Azure GHA) |
| Added | Workflow | `dpn-health-monitoring-service/.github/workflows/dpn-gha-data-prepper-cd.yaml` | `imageRepository`: `""` (new optional input)<br>`imageTag`: `""` (new optional input) |
| Added | Workflow | `dpn-health-monitoring-service/.github/workflows/dpn-gha-perses-cd.yaml` | `imageRepository`: `""` (new optional input)<br>`imageTag`: `""` (new optional input) |
| Added | Workflow | `dpn-health-monitoring-service/.github/workflows/dpn-gha-thanos-cd.yaml` | `imageRepository`: `""` (new optional input)<br>`imageTag`: `""` (new optional input) |
| Added | Secret | `dpn-health-monitoring-service/.github/workflows/dpn-gha-validate-required-secrets.yaml` | `KC-OPENSEARCH-ADMIN-PASSWORD`: new Key Vault secret (Azure GHA)<br>`KC-OPENSEARCH-KIBANASERVER-PASSWORD`: new Key Vault secret (Azure GHA)<br>`KC-OPENSEARCH-DATAWRITER-PASSWORD`: new Key Vault secret (Azure GHA) |
| Modified | Helm value | `path not found in release-external` | `prometheusRemoteWrite.replicas`: OTel `prometheusremotewrite` exporters, one to `dpn-prometheus-health-ui:9081` → one per Prometheus replica to pod `:9090`, default `2` (AWS, Azure GHA) |
| Modified | Helm value | `dpn-health-monitoring-service/charts/kafka-stack/values/azure/<environment>-<cluster>.yaml` | `kafkaUi.oidcRbac.keycloakBaseUrl`: `https://dpn-keycloak.ns-dpn-01.svc.cluster.local:8443` → `https://dpn-keycloak-service-lb.ns-dpn-01.svc.cluster.local:8443` |
| Modified | Helm value | `dpn-health-monitoring-service/charts/thanos/objstore-aws.yaml` | `config.bucket`: `"thanos-bucket name"` → `"<<your specific value>>"` (AWS) |
| Modified | Workflow | `dpn-health-monitoring-service/.github/workflows/dpn-gha-uninstall-health-monitoring.yaml` | `componentType`: `nginx`, `oauth2-proxy` → `oauth2-portal`, `oauth2-perses`, `oauth2-jaeger`, `oauth2-osd` (AWS, Azure GHA) |
| Modified | Workflow | `dpn-health-monitoring-service/.github/workflows/dpn-gha-oauth2-proxy-cd.yaml` | `externalUrl` override: `jaeger` → `jaeger`, `opensearch`, `perses` (AWS) |
| Modified | Workflow | `dpn-health-monitoring-service/.github/workflows/dpn-gha-validate-required-secrets.yaml` | `ACR_NAME` input: `required: true` → `required: false` |
| Modified | Secret | `path not found in release-external` | `ghcr-pull-secret`: `ghcr-pull-secret-new` → `ghcr-pull-secret` (Azure GHA) |
| Modified | Chart template | `dpn-health-monitoring-service/charts/kafka-stack/templates/zookeeper-kafka.yaml` | `strategy`: unset → `Recreate`<br>`JAVA_TOOL_OPTIONS`: unset → `-XX:-UseBASE64Intrinsics` |
| Modified | Chart template | `dpn-health-monitoring-service/charts/kafka-stack/templates/zookeeper-kafka-lb.yaml`<br>`dpn-health-monitoring-service/charts/data-prepper/templates/deployment.yaml`<br>`dpn-health-monitoring-service/charts/opensearch/templates/statefulset.yaml` | `JAVA_TOOL_OPTIONS`: unset → `-XX:-UseBASE64Intrinsics` |

---

## DPN Federator Certificate Manager

See [Configure DPN Certificate Manager](../03-dpn-application-deployment/aws-gha-beta/02-configuration/04-configure-dpn-certificate-manager.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/04-configure-dpn-certificate-manager.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/04-configure-dpn-certificate-manager.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `dpn-federator-certificate-manager/charts/certificate-manager/values.yaml` | `imagePullSecret`: `ghcr-pull-secret`<br>`secrets.vaultAppRoleSecretId`: new values-file option (Azure GHA)<br>`secrets.vaultToken`: new values-file option (Azure GHA)<br>`vault.appRole.role`: `certificate-manager` (Azure GHA)<br>`vault.appRole.mountPath`: `approle` (Azure GHA) |
| Added | Workflow | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-shared-certificate-manager-cd.yaml` | New workflow for instances `02`..`N` (AWS, Azure GHA) |
| Added | Workflow | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-shared-certificate-manager-role-id-creation.yaml` | New workflow for instances `02`..`N` (AWS, Azure GHA) |
| Modified | Workflow | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-certificate-manager-cd.yaml` | `imageRepository`: `<<your specific value>>/<path>` → `${IMAGE_REGISTRY}/<path>` (AWS, Azure GHA) |
| Modified | Chart template | `dpn-federator-certificate-manager/charts/certificate-manager/templates/deployment.yaml` | IRSA annotation rendered when `serviceAccount.create` → when `serviceAccount.create` or `serviceAccount.name` is set (AWS)<br>`JAVA_TOOL_OPTIONS`: unset → `-XX:-UseBASE64Intrinsics` (Certificate Manager container) |
| Modified | Pipeline | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-certificate-manager-cd.yaml` | Approval environment: `certificate-manager-<environment>` → `$(APPROVAL_GROUP)` (Azure ADO) |
| Modified | Pipeline | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-vault-approle-setup-cd.yaml` | Approval environment: `vault-approle-setup-<environment>` → `$(APPROVAL_GROUP)` (Azure ADO) |
| Modified | Pipeline | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-vault-https-cd.yaml` | Approval environment: `vault-https-<environment>` → `$(APPROVAL_GROUP)` (Azure ADO) |
| Modified | Pipeline | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/shared-dpn/shared-vault-load-bundle-cd.yaml` | Approval environment: `vault-load-bundle-<environment>` → `$(APPROVAL_GROUP)` (Azure ADO) |
| Modified | Pipeline | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/vault-load-bundle-cd.yaml` | Approval environment: `vault-load-bundle-<environment>` → `$(APPROVAL_GROUP)` (Azure ADO) |

---

## DPN Federator Gateway

See [Configure DPN Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/05-configure-dpn-federator-gateway.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/05-configure-dpn-federator-gateway.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/05-configure-dpn-federator-gateway.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `path not found in release-external` | `logLevel`: `INFO` |
| Added | Chart template | `dpn-federator-gateway/charts/dpn-platform/templates/federator-common-config-server.yaml` | `federatorServer.idp.assertionLifetimeSeconds`: `300` |
| Added | Chart template | `dpn-federator-gateway/charts/dpn-platform/templates/federator-common-config-client.yaml` | `federatorClient.idp.assertionLifetimeSeconds`: `300` |
| Added | Config JSON | `dpn-federator-gateway/.github/config/azure/<environment>-<cluster>.json` | `IMAGE_REGISTRY`: `ghcr.io/energy-dsi` (Azure GHA) |
| Added | Workflow | `dpn-federator-gateway/.github/workflows/dpn-gha-shared-federator-cd.yaml` | New workflow for instances `02`..`N` (AWS, Azure GHA) |
| Added | Workflow | `dpn-federator-gateway/.github/workflows/dpn-gha-shared-federator-rollback.yaml` | New workflow for instances `02`..`N` (AWS, Azure GHA) |
| Added | Workflow | `dpn-federator-gateway/.github/workflows/dpn-gha-shared-federator-uninstall.yaml` | New workflow for instances `02`..`N` (AWS, Azure GHA) |
| Modified | Helm value | `dpn-federator-gateway/charts/dpn-platform/values.yaml` | `kafkaSrc.env.KAFKA_LOG_RETENTION_MS`: `"-1"` → `kafkaSrc.env.KAFKA_LOG_RETENTION_HOURS`: `"4320"`<br>`kafkaTarget.env.KAFKA_LOG_RETENTION_MS`: `"-1"` → `kafkaTarget.env.KAFKA_LOG_RETENTION_HOURS`: `"4320"` |
| Modified | Helm value | `dpn-federator-gateway/charts/dpn-platform/values/aws/<environment>-<cluster>.yaml` | `kafkaSrc.env.KAFKA_LOG_RETENTION_MS`: `"-1"` → `kafkaSrc.env.KAFKA_LOG_RETENTION_HOURS`: `"4320"`<br>`kafkaTarget.env.KAFKA_LOG_RETENTION_MS`: `"-1"` → `kafkaTarget.env.KAFKA_LOG_RETENTION_HOURS`: `"4320"`<br>`kafkaUI.tls.enabled`: `false` → `true` |
| Modified | Workflow | `dpn-federator-gateway/.github/workflows/dpn-gha-federator-gateway-cd.yaml` | `serverImageRepository`: `ghcr.io/energy-dsi/<path>` → `<IMAGE_REGISTRY>/<path>` (AWS, Azure GHA)<br>`clientImageRepository`: `ghcr.io/energy-dsi/<path>` → `<IMAGE_REGISTRY>/<path>` (AWS, Azure GHA) |
| Modified | Chart template | `dpn-federator-gateway/charts/dpn-platform/templates/federator-client-nginx-config.yaml` | `proxy_buffer_size`: nginx default → `32k`<br>`large_client_header_buffers`: nginx default → `4 32k` |
| Modified | Chart template | `dpn-federator-gateway/charts/dpn-platform/templates/federator-server-deployment.yaml` | IRSA annotation rendered when `serviceAccount.create` → when `serviceAccount.create` or `serviceAccount.name` is set (AWS)<br>`JAVA_TOOL_OPTIONS`: unset → `-XX:-UseBASE64Intrinsics` |
| Modified | Chart template | `dpn-federator-gateway/charts/dpn-platform/templates/federator-client-deployment.yaml` | IRSA annotation rendered when `serviceAccount.create` → when `serviceAccount.create` or `serviceAccount.name` is set (AWS)<br>`JAVA_TOOL_OPTIONS`: unset → `-XX:-UseBASE64Intrinsics` |
| Modified | Chart template | `dpn-federator-gateway/charts/dpn-platform/templates/kafka-src.yaml`<br>`dpn-federator-gateway/charts/dpn-platform/templates/kafka-target.yaml`<br>`dpn-federator-gateway/charts/dpn-platform/templates/kafka-ui.yaml`<br>`dpn-federator-gateway/charts/dpn-platform/templates/zkp-src.yaml`<br>`dpn-federator-gateway/charts/dpn-platform/templates/zkp-target.yaml` | `JAVA_TOOL_OPTIONS`: unset → `-XX:-UseBASE64Intrinsics` |
| Modified | Pipeline | `dpn-federator-gateway/.pipelines/azure-pipelines/cd-pipelines/azure-dpn-cd.yaml` | `pdev` names: `dpn-federator-server-2`, `dpn-federator-client-2` → `dpn-federator-server-1`, `dpn-federator-client-1` (Azure ADO) |
| Removed | Secret | `path not found in release-external` | `nginx proxy credentials`: Kafka UI nginx basic-auth → removed, replaced by Keycloak OIDC (Azure ADO) |

---

## DPN REST Federator Gateway

See [Configure DPN REST Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Config JSON | `dpn-rest-federator-gateway/.github/config/azure/<environment>-<cluster>.json` | `IMAGE_REGISTRY`: `ghcr.io/energy-dsi` (Azure GHA) |
| Added | Helm value | `dpn-rest-federator-gateway/charts/dpn-demo-runner-client/values.yaml` | `job.otel.logExportBatchSize`: `1` |
| Added | Workflow | `dpn-rest-federator-gateway/.github/workflows/dpn-gha-rest-federator-role-id-creation.yaml` | Restored, removed in 2.1.1 (AWS) |
| Added | Workflow | `dpn-rest-federator-gateway/.github/workflows/dpn-gha-shared-rest-federator-cd.yaml` | New workflow for instances `02`..`N` (AWS, Azure GHA) |
| Added | Workflow | `dpn-rest-federator-gateway/.github/workflows/dpn-gha-shared-rest-federator-rollback.yaml` | New workflow for instances `02`..`N` (AWS, Azure GHA) |
| Added | Workflow | `dpn-rest-federator-gateway/.github/workflows/dpn-gha-shared-rest-federator-uninstall.yaml` | New workflow for instances `02`..`N` (AWS, Azure GHA) |
| Added | Workflow | `dpn-rest-federator-gateway/.github/workflows/dpn-gha-shared-demo-runner-client-cd.yaml` | New workflow for instances `02`..`N` (AWS, Azure GHA) |
| Added | Workflow | `dpn-rest-federator-gateway/.github/workflows/dpn-gha-shared-demo-runner-client-uninstall.yaml` | New workflow for instances `02`..`N` (AWS, Azure GHA) |
| Modified | Helm value | `dpn-rest-federator-gateway/charts/dpn-rest-federator/values/azure/<environment>-<cluster>.yaml` | `restFederatorServer.mtls.enabled`: `true` → `false` (Azure GHA) |
| Modified | Helm value | `dpn-rest-federator-gateway/charts/dpn-rest-federator/values-<environment>-<cluster>.yaml` | `restFederatorServer.mtls.enabled`: `true` → `false` (Azure ADO) |
| Modified | Workflow | `dpn-rest-federator-gateway/.github/workflows/dpn-gha-rest-federator-cd.yaml` | `imageRepository`: `ghcr.io/energy-dsi/<path>` → `<IMAGE_REGISTRY>/<path>` (AWS, Azure GHA) |
| Modified | Workflow | `dpn-rest-federator-gateway/.github/workflows/dpn-gha-demo-runner-cd.yaml` | Vault AppRole branch: `cloud = aws` → `VAULT_APPROLE_ROLE_ID` is set (AWS, Azure GHA) |
| Modified | Chart template | `dpn-rest-federator-gateway/charts/dpn-demo-runner-client/templates/demo-runner-client-job.yaml` | `JAVA_TOOL_OPTIONS`: `-Dredis.idp.client.secret=…` always → only when `job.redisIdp.clientSecretEnabled`; adds `-XX:-UseBASE64Intrinsics` |
| Modified | Chart template | `dpn-rest-federator-gateway/charts/dpn-demo-runner-server/templates/demo-runner-server-deployment.yaml` | `JAVA_TOOL_OPTIONS`: `-Dredis.idp.client.secret=…` always → only when `demoRunnerServer.redisIdp.clientSecretEnabled`; adds `-XX:-UseBASE64Intrinsics` |
| Modified | Chart template | `dpn-rest-federator-gateway/charts/dpn-rest-federator/templates/rest-federator-server-deployment.yaml` | `JAVA_TOOL_OPTIONS`: `-Dredis.idp.client.secret=…` always → only when `restFederatorServer.redisIdp.clientSecretEnabled`; adds `-XX:-UseBASE64Intrinsics`<br>IRSA annotation rendered when `serviceAccount.create` → when `serviceAccount.create` or `serviceAccount.name` is set (AWS) |
| Modified | Pipeline | `dpn-rest-federator-gateway/.pipelines/azure-pipelines/cd-pipelines/rest-federator-cd.yml` | `pdev` `CLUSTER_NUM`: `2` → `1` (Azure ADO) |

---

## DPN Data Pipelines

See [Configure DPN Data Pipelines](../03-dpn-application-deployment/aws-gha-beta/02-configuration/07-configure-dpn-data-pipelines.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/07-configure-dpn-data-pipelines.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/07-configure-dpn-data-pipelines.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Config JSON | `dpn-data-pipelines/.github/config/azure/<environment>-<cluster>.json` | `IMAGE_REGISTRY`: `ghcr.io/energy-dsi` (Azure GHA) |
| Added | Workflow | `dpn-data-pipelines/.github/workflows/dpn-gha-self-service-cd.yaml` | `selfServiceImagePath`: `dpn-self-service` (new input, AWS, Azure GHA)<br>`consumerImageTag`: `1.0.1` (new input, AWS, Azure GHA)<br>`fileExtractorImagePath`: `dpn-consumer-file-extractor` (new input, AWS, Azure GHA)<br>`topicExtractorImagePath`: `dpn-consumer-topic-extractor` (new input, AWS, Azure GHA)<br>New pre-deploy check: stops on `TODO` in config JSON or missing `dpn-keycloak-secrets` (AWS, Azure GHA) |
| Added | Helm value | `dpn-data-pipelines/service/charts/values.yaml` | `imageRegistry`: `""` (Azure GHA)<br>`imagePullSecretName`: `""` (Azure GHA)<br>`env.DPN_IMAGE_PULL_SECRET`: `""` (Azure GHA)<br>`oauth2Proxy.keycloak.publicUrl`: `https://dpn-keycloak.ns-dpn-01.svc.cluster.local:8443` (AWS)<br>`oauth2Proxy.keycloak.internalUrl`: `https://dpn-keycloak.ns-dpn-01.svc.cluster.local:8443` (AWS) |
| Modified | Config JSON | `dpn-data-pipelines/.github/config/aws/<environment>-<cluster>.json` | `IMAGE_REGISTRY`: `env:` of `dpn-gha-data-pipelines-cd.yaml` → key in this file (AWS) |
| Modified | Workflow | `dpn-data-pipelines/.github/workflows/dpn-gha-self-service-cd.yaml` | `imageTag`: Self-Service, consumers and UI → Self-Service only, default `1.0.1` (AWS, Azure GHA)<br>`cloud: azure`: not supported → supported (Azure GHA) |
| Modified | Helm value | `dpn-data-pipelines/service/charts/values/aws/<environment>-<cluster>.yaml` | `env.DPN_IMAGE_REGISTRY`: passed by workflow → set in this file (AWS)<br>`env.DPN_IMAGE_TAG`: passed by workflow → set in this file, shipped `latest` (AWS) |
| Modified | Helm value | `dpn-data-pipelines/service/charts/values/azure/<environment>-<cluster>.yaml` | `env.DPN_IMAGE_TAG`: passed by workflow → set in this file, shipped `latest` (Azure GHA) |
| Modified | Helm value | `dpn-data-pipelines/blueprints/consumer/file/extractor/charts/values.yaml`<br>`dpn-data-pipelines/blueprints/producer/file/adaptor/charts/values.yaml`<br>`dpn-data-pipelines/blueprints/producer/topic/adaptor/charts/values.yaml` | `SERVICE_NAME`: `dpn data pipeline` → `""` |
| Modified | Secret | `path not found in release-external` | `dpn-tls`: always copied to `ns-dpn-dp-01` → only if missing (Azure GHA)<br>`tls-auth-secret`: always copied to `ns-dpn-dp-01` → only if missing (Azure GHA)<br>`dpn-keycloak-secrets`: always copied to `ns-dpn-dp-01` → still copied (Azure GHA)<br>`producer-file-dp-secret`: always copied to `ns-dpn-dp-01` → still copied (Azure GHA)<br>`consumer-file-dp-secret`: always copied to `ns-dpn-dp-01` → still copied (Azure GHA)<br>`ghcr-pull-secret`: created directly in `ns-dpn-dp-01` (Azure GHA) |

---

## DPN File Scan Service

See [Configure DPN File Scan Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/08-configure-dpn-file-scan-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/08-configure-dpn-file-scan-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/08-configure-dpn-file-scan-service.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `path not found in release-external` | `env.quarantineBucket`: `""`, passed as `S3_BUCKET_QUARANTINE` (AWS)<br>`env.quarantineStorageAccount`: new value (Azure GHA, Azure ADO)<br>`env.quarantineContainer`: new value (Azure GHA, Azure ADO) |
| Added | Helm value | `dpn-file-scan-service/charts/file-scan-service/values/azure/<environment>-<cluster>.yaml` | `keyvault.otelOauthClientSecretName`: `KC-SERVICE-CLIENT-SECRET` (Azure GHA)<br>`keyvault.objects`: `KC-SERVICE-CLIENT-SECRET` added next to `UNIVERSAL-DPN-CERT-PASSWORD` (Azure GHA)<br>`env.otelOauthEnabled`: `"true"` (Azure GHA)<br>`env.otelOauthClientId`: `dpn-service-client` (Azure GHA)<br>`env.otelOauthTokenEndpointUrl`: `https://dpn-keycloak.ns-dpn-01.svc.cluster.local:8443/realms/dpn-realm/protocol/openid-connect/token` (Azure GHA) |
| Added | Helm value | `dpn-file-scan-service/charts/file-scan-service/values-<environment>-<cluster>.yaml` | `keyvault.otelOauthClientSecretName`: `KC-SERVICE-CLIENT-SECRET` (Azure ADO)<br>`keyvault.objects`: `KC-SERVICE-CLIENT-SECRET` added next to `UNIVERSAL-DPN-CERT-PASSWORD` (Azure ADO) |
| Added | IAM / infra | `AWS IAM (no repo file)` | `s3:PutObject`: statement on `<quarantine-bucket>/*` in the IRSA role (AWS) |
| Added | Config JSON | `dpn-file-scan-service/.github/config/azure/<environment>-<cluster>.json` | `IMAGE_REGISTRY`: `ghcr.io/energy-dsi` (Azure GHA) |
| Modified | Secret | `dpn-file-scan-service/charts/file-scan-service/values/azure/<environment>-<cluster>.yaml` | `TRUSTSTORE_PASSWORD`: Key Vault object `TRUSTSTORE-PASSWORD` → Kubernetes secret `tls-auth-secret` (Azure GHA) |
| Modified | Secret | `dpn-file-scan-service/charts/file-scan-service/values-<environment>-<cluster>.yaml` | `TRUSTSTORE_PASSWORD`: Key Vault object `TRUSTSTORE-PASSWORD` → Kubernetes secret `tls-auth-secret` (Azure ADO) |
| Modified | Helm value | `dpn-file-scan-service/charts/file-scan-service/values/azure/<environment>-<cluster>.yaml` | `keyvault.truststorePasswordSecretName`: `"TRUSTSTORE-PASSWORD"` → `"UNIVERSAL-DPN-CERT-PASSWORD"` (Azure GHA) |
| Modified | Helm value | `dpn-file-scan-service/charts/file-scan-service/values-<environment>-<cluster>.yaml` | `keyvault.truststorePasswordSecretName`: `"TRUSTSTORE-PASSWORD"` → `"UNIVERSAL-DPN-CERT-PASSWORD"` (Azure ADO)<br>`env.truststorePath`: `/etc/kafka/secrets/truststore.jks` → `/etc/secrets/truststore.jks` (Azure ADO) |
| Modified | Workflow | `dpn-file-scan-service/.github/workflows/dpn-gha-file-scan-cd.yaml` | `imageRepository`: non-blank value applied to dry run only → also overrides `image.repository` in the deploy (AWS, Azure GHA) |

---

## Common Configuration, Firewall Rules and Shared DPN Workflows

See [Common DPN Configuration](../03-dpn-application-deployment/aws-gha-beta/02-configuration/00-common-dpn-configuration.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/00-common-dpn-configuration.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/00-common-dpn-configuration.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | IAM / infra | `Firewall rules (no repo file)` | `dsm01.dsi(xxx).neso.energy`: new outbound TLS 443 rule from DPN Kubernetes subnet<br>`auth.dsm01.dsi(xxx).neso.energy`: new outbound TLS 443 rule from DPN Kubernetes subnet<br>`producer.dpn01.dsi(xxx).neso.energy`: new outbound TLS 443 rule from DPN Kubernetes subnet<br>`producer-rest01.dpn01.dsi(xxx).neso.energy`: new outbound TLS 443 rule from DPN Kubernetes subnet<br>`signin.neso.energy`: new outbound TLS 443 rule from DPN Kubernetes subnet<br>`ghcr.io/energy-dsi/*`: new outbound TLS 443 rule from node subnet<br>`github.com/energy-dsi/*`: new outbound TLS 443 rule from node subnet<br>`index.docker.io/*`: new outbound TLS 443 rule (Azure GHA) |
| Added | Workflow | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-shared-certificate-manager-rollback.yaml` | New workflow, `component`: `certificate-manager` or `vault-https`; input `totalDpnCount` (AWS, Azure GHA) |
| Added | Workflow | `dpn-federator-certificate-manager/.github/workflows/dpn-gha-shared-certificate-manager-uninstall.yaml` | New workflow, `component`: `certificate-manager`, `vault-https` or `both`; input `totalDpnCount` (AWS, Azure GHA) |
| Added | Pipeline | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/dpn-gha-certificate-manager-shared-cd.yaml` | New pipeline (Azure ADO) |
| Added | Pipeline | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/dpn-gha-dpn-tls-shared-cd.yaml` | New pipeline (Azure ADO) |
| Added | Pipeline | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/dpn-gha-vault-approle-setup-shared-cd.yaml` | New pipeline (Azure ADO) |
| Added | Pipeline | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/dpn-gha-vault-https-shared-cd.yaml` | New pipeline (Azure ADO) |
| Added | Pipeline | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/dpn-gha-vault-load-bundle-shared-cd.yaml` | New pipeline (Azure ADO) |
| Added | Pipeline | `dpn-federator-certificate-manager/.pipelines/azure-pipelines/cd-pipelines/dpn-gha-vault-tls-bootstrap-shared-cd.yaml` | New pipeline (Azure ADO) |
| Added | Script | `dpn-federator-certificate-manager/.github/config/scripts/shared-dpn-wiring-check.sh` | New script |
| Added | Script | `dpn-federator-gateway/.github/config/scripts/shared-dpn-wiring-check.sh` | New script |
| Added | Script | `dpn-rest-federator-gateway/.github/config/scripts/shared-dpn-wiring-check.sh` | New script |
| Removed | IAM / infra | `path not found in release-external` | `federator-server`: `kubectl create serviceaccount federator-server -n ns-dpn-01` → removed (Azure GHA) |

---

## Upgrade Checklist

For an organisation moving from Release 2.1.1:

1. **Firewall rules (mandatory)**: open the new outbound hosts before the first deployment.
2. **GHA deployments**: add `"IMAGE_REGISTRY": "ghcr.io/energy-dsi"` to each `.github/config/<cloud>/<environment>-<cluster>.json` (Azure GHA: replace `BASE_REGISTRY` / `ACR_NAME`). Mandatory if you use any `*ImageRepository` input.
3. **Azure GHA Vault**: set `BOOTSTRAP_KEY` if you still hold `VAULT_KEY`.
4. **Federator Gateway**: set `KAFKA_LOG_RETENTION_HOURS` if you need more than 180 days; update Kafka UI URL to `https://…:8086`.
5. **Health Monitoring**: keep `prometheusRemoteWrite.replicas` equal to `prometheusSpec.replicas` (AWS, Azure GHA); recreate `ghcr-pull-secret` in `ns-dpn-health-01` (Azure GHA); update uninstall automation using `oauth2-proxy`; create the three `KC-OPENSEARCH-*-PASSWORD` Key Vault secrets (Azure GHA).
6. **REST Federator Gateway (AWS)**: for a new environment, run `dpn-gha-rest-federator-role-id-creation.yaml` before the first deploy.
7. **Data Pipelines**: add `consumerImageTag` (and the `*ImagePath` inputs if non-default) to explicit dispatches; set `env.DPN_IMAGE_TAG` in the Self-Service values file; set `oauth2Proxy.keycloak.*` on AWS if your Keycloak address differs; remove `TODO` values from the config JSON.
8. **File Scan (optional, mandatory for quarantine)**: create the quarantine bucket (AWS) or storage account and container (Azure), set the matching `env.quarantine*` values, and add `s3:PutObject` to the IRSA role (AWS); on Azure ensure `tls-auth-secret` exists and `KC-SERVICE-CLIENT-SECRET` is in `keyvault.objects`.

---

## Review Notes

| Review Date | Last Reviewed By | Status | Version |
|-------------|-------------------|--------|---------|
| — | — | Draft — pending DSI Assurance review | V0.1.0 |
