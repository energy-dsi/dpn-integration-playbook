# Release 2.1.2 — Configuration Changes

This page lists every configuration-level change introduced since **Release 2.1.1**, organised by component. Each table marks an item as **Added**, **Removed**, or **Modified** so a participant already running Release 2.1.1 can see exactly what to review before upgrading. Details show changes as `old` → `new`.

This page covers **configuration and deployment surface only** (Helm values, pipeline and workflow inputs, secrets, config JSON keys, firewall rules). For narrative descriptions of each change, see the linked configuration guide for that component. Where a change does not apply to every deployment path, the Details column names the paths it applies to: **AWS** (AWS GitHub Actions), **Azure GHA** (Azure GitHub Actions) or **Azure ADO** (Azure DevOps). Authentication Service and REST Federator Gateway are released as `1.1.2`; all other components as `2.1.2`. The Type column is one of `Helm value`, `Chart template`, `Config JSON`, `Workflow` (GitHub Actions), `Pipeline` (Azure DevOps), `Secret`, `IAM / infra` or `Script`.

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
| Added | Workflow | `extraVaultSans`<br>`dpn-gha-prerequisite-pipeline-cd.yaml`<br>`dpn-gha-shared-vault-https-cd.yaml`<br>`dpn-gha-shared-vault-load-bundle-cd.yaml`<br>`dpn-gha-shared-vault-approle-setup-cd.yaml` | New input of `dpn-gha-tls-cd.yml`, default empty (AWS)<br>New workflow<br>New workflow for Vault instances `02`..`N` (AWS, Azure GHA)<br>New workflow for Vault instances `02`..`N` (AWS, Azure GHA)<br>New workflow for Vault instances `02`..`N` (AWS, Azure GHA) |
| Added | Config JSON | `IMAGE_REGISTRY` | `ghcr.io/energy-dsi` (AWS, Azure GHA) |
| Added | Helm value | `imagePullSecret`<br>`seal.awsKms.region`<br>`seal.awsKms.kmsKeyArn`<br>`secretsManager.secretPrefix` | `ghcr-pull-secret`<br>`""`<br>`""`<br>`""` |
| Modified | Workflow | `dpn-gha-tls-cd.yml`<br>`dpn-gha-vault-load-bundle-cd.yaml`<br>`vaultImageRepository` | Display name `DPN CD - Prerequisite Pipeline (AWS Universal TLS) #1` → `DPN CD - Prerequisite Pipeline (Azure/AWS Universal TLS) #1`<br>GitHub Environment `<cloud>-<environment>-<cluster>` → `<environment>-<cluster>` for `cloud: azure`<br>`ghcr.io/energy-dsi/<path>` → `<IMAGE_REGISTRY>/<path>` (AWS, Azure GHA) |
| Modified | Secret | `BOOTSTRAP_KEY` | `VAULT_KEY` → `BOOTSTRAP_KEY` (Azure GHA) |
| Modified | Chart template | `strategy` | `vault-https` Deployment: unset → `Recreate` |

---

## DPN Authentication Service

See [Configure DPN Authentication Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/02-configure-dpn-authentication-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/02-configure-dpn-authentication-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/02-configure-dpn-authentication-service.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Script | `KC_UI_HOST_FEDERATOR_CLIENT_3` | `dpn-service-client` redirect URIs: `_1`, `_2` → `_1`, `_2`, `_3` (AWS, Azure GHA) |
| Added | Config JSON | `OAUTH2_PROXY_EXTERNAL_URL` | `https://dpn-self-service-external.ns-dpn-dp-01.svc.cluster.local` (AWS) |
| Added | Workflow | `dpn-gha-keycloak-rollback.yaml`<br>`dpn-gha-keycloak-uninstall.yaml` | New workflow (AWS, Azure GHA)<br>New workflow (AWS, Azure GHA) |
| Added | Pipeline | `dpn-keycloak-rollback-cd.yaml` | New pipeline (Azure ADO) |
| Modified | Workflow | `keycloakImageRepository`<br>`postgresImageRepository` | `ghcr.io/energy-dsi/<path>` → `<IMAGE_REGISTRY>/<path>` (AWS, Azure GHA)<br>`ghcr.io/energy-dsi/<path>` → `<IMAGE_REGISTRY>/<path>` (AWS, Azure GHA) |
| Modified | Helm value | `image.tag`<br>`dev-dpn02`, `test-dpn01`, `test-dpn02` | `26.3.2` → `26.8.2-3`<br>AWS values files: `dev-dpn01`, `dev-dpn02`, `test-dpn01`, `test-dpn02` → `dev-dpn01` only |
| Modified | Pipeline | `dpn-keycloak-cd.yaml` | `quay.io/keycloak/keycloak:26.3.2` → `26.8.2-3` (Azure ADO) |
| Modified | Chart template | `JAVA_TOOL_OPTIONS` | unset → `-XX:-UseBASE64Intrinsics` (Keycloak container) |

---

## DPN Health Monitoring Service

See [Configure DPN Health Monitoring Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/03-configure-dpn-health-monitoring-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/03-configure-dpn-health-monitoring-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/03-configure-dpn-health-monitoring-service.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `provisioning.datasourceUrl`<br>`prometheusHealthUi.loadBalancerIP` | `http://dpn-prometheus-health-ui:9081`<br>`<<your specific value>>` |
| Added | Workflow | `dpn-gha-validate-required-secrets.yaml`<br>`imageRepository`, `imageTag` | New workflow (Azure GHA)<br>New optional inputs, default empty, in `dpn-gha-data-prepper-cd.yaml`, `dpn-gha-perses-cd.yaml`, `dpn-gha-thanos-cd.yaml` |
| Added | Secret | `KC-OPENSEARCH-ADMIN-PASSWORD`<br>`KC-OPENSEARCH-KIBANASERVER-PASSWORD`<br>`KC-OPENSEARCH-DATAWRITER-PASSWORD` | New Key Vault secret (Azure GHA)<br>New Key Vault secret (Azure GHA)<br>New Key Vault secret (Azure GHA) |
| Modified | Helm value | `prometheusRemoteWrite.replicas`<br>`keycloakBaseUrl` | OTel `prometheusremotewrite` exporters: one to `dpn-prometheus-health-ui:9081` → one per Prometheus replica to pod `:9090`, default `2` (AWS, Azure GHA)<br>`https://dpn-keycloak.ns-dpn-01.svc.cluster.local:8443` → `https://dpn-keycloak-service-lb.ns-dpn-01.svc.cluster.local:8443` |
| Modified | Workflow | `dpn-gha-uninstall-health-monitoring.yaml`<br>`dpn-gha-oauth2-proxy-cd.yaml`<br>`dpn-gha-validate-required-secrets.yaml` | `componentType`: `nginx`, `oauth2-proxy` → `oauth2-portal`, `oauth2-perses`, `oauth2-jaeger`, `oauth2-osd` (AWS, Azure GHA)<br>`externalUrl` override: `jaeger` → `jaeger`, `opensearch`, `perses` (AWS)<br>`ACR_NAME` input: `required: true` → `required: false` |
| Modified | Secret | `ghcr-pull-secret` | `ghcr-pull-secret-new` → `ghcr-pull-secret` (Azure GHA) |

---

## DPN Federator Certificate Manager

See [Configure DPN Certificate Manager](../03-dpn-application-deployment/aws-gha-beta/02-configuration/04-configure-dpn-certificate-manager.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/04-configure-dpn-certificate-manager.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/04-configure-dpn-certificate-manager.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `imagePullSecret`<br>`secrets.vaultAppRoleSecretId`<br>`secrets.vaultToken`<br>`vault.appRole.role`<br>`vault.appRole.mountPath` | `ghcr-pull-secret`<br>New values-file option (Azure GHA)<br>New values-file option (Azure GHA)<br>`certificate-manager` (Azure GHA)<br>`approle` (Azure GHA) |
| Added | Config JSON | `IMAGE_REGISTRY` | New key (AWS, Azure GHA) |
| Added | Workflow | `dpn-gha-shared-certificate-manager-cd.yaml`<br>`dpn-gha-shared-certificate-manager-role-id-creation.yaml` | New workflow for instances `02`..`N` (AWS, Azure GHA)<br>New workflow for instances `02`..`N` (AWS, Azure GHA) |
| Modified | Workflow | `imageRepository` | `<<your specific value>>/<path>` → `${IMAGE_REGISTRY}/<path>` (AWS, Azure GHA) |
| Modified | Chart template | `serviceAccount.create`<br>`JAVA_TOOL_OPTIONS` | IRSA annotation rendered when `serviceAccount.create` → when `serviceAccount.create` or `serviceAccount.name` is set (AWS)<br>unset → `-XX:-UseBASE64Intrinsics` (Certificate Manager container) |
| Modified | Pipeline | `shared-certificate-manager-cd.yaml` | Approval environment `certificate-manager-<environment>` → `$(APPROVAL_GROUP)` (Azure ADO) |

---

## DPN Federator Gateway

See [Configure DPN Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/05-configure-dpn-federator-gateway.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/05-configure-dpn-federator-gateway.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/05-configure-dpn-federator-gateway.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `federatorServer.idp.assertionLifetimeSeconds`<br>`federatorClient.idp.assertionLifetimeSeconds`<br>`logLevel`<br>`kafkaSrc.env.KAFKA_LOG_RETENTION_HOURS`<br>`kafkaTarget.env.KAFKA_LOG_RETENTION_HOURS` | `300`<br>`300`<br>`INFO`<br>`"4320"` (was `KAFKA_LOG_RETENTION_MS: "-1"`)<br>`"4320"` (was `KAFKA_LOG_RETENTION_MS: "-1"`) |
| Added | Workflow | `dpn-gha-shared-federator-cd.yaml`<br>`dpn-gha-shared-federator-rollback.yaml`<br>`dpn-gha-shared-federator-uninstall.yaml` | New workflow for instances `02`..`N` (AWS, Azure GHA)<br>New workflow for instances `02`..`N` (AWS, Azure GHA)<br>New workflow for instances `02`..`N` (AWS, Azure GHA) |
| Modified | Helm value | `kafkaUI.tls.enabled` | `false` → `true` in checked-in values files |
| Modified | Workflow | `serverImageRepository`<br>`clientImageRepository` | `ghcr.io/energy-dsi/<path>` → `<IMAGE_REGISTRY>/<path>` (AWS, Azure GHA)<br>`ghcr.io/energy-dsi/<path>` → `<IMAGE_REGISTRY>/<path>` (AWS, Azure GHA) |
| Modified | Chart template | `proxy_buffer_size`<br>`large_client_header_buffers`<br>`serviceAccount.create`<br>`JAVA_TOOL_OPTIONS` | nginx default → `32k`<br>nginx default → `4 32k`<br>IRSA annotation rendered when `serviceAccount.create` → when `serviceAccount.create` or `serviceAccount.name` is set (AWS)<br>unset → `-XX:-UseBASE64Intrinsics` |
| Removed | Secret | `nginx proxy credentials` | Kafka UI nginx basic-auth → removed, replaced by Keycloak OIDC (Azure ADO) |

---

## DPN REST Federator Gateway

See [Configure DPN REST Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow | `dpn-gha-rest-federator-role-id-creation.yaml`<br>`dpn-gha-demo-runner-cd.yaml`<br>`dpn-gha-shared-rest-federator-cd.yaml`<br>`dpn-gha-shared-rest-federator-rollback.yaml`<br>`dpn-gha-shared-rest-federator-uninstall.yaml`<br>`dpn-gha-shared-demo-runner-client-cd.yaml`<br>`dpn-gha-shared-demo-runner-client-uninstall.yaml` | Restored, removed in 2.1.1 (AWS)<br>New workflow (Azure GHA)<br>New workflow for instances `02`..`N` (AWS, Azure GHA)<br>New workflow for instances `02`..`N` (AWS, Azure GHA)<br>New workflow for instances `02`..`N` (AWS, Azure GHA)<br>New workflow for instances `02`..`N` (AWS, Azure GHA)<br>New workflow for instances `02`..`N` (AWS, Azure GHA) |
| Modified | Helm value | `restFederatorServer.mtls.enabled`<br>`job.otel.logExportBatchSize` | `true` → `false` (Azure ADO, Azure GHA)<br>New key, default `1` |
| Modified | Chart template | `JAVA_TOOL_OPTIONS` | Demo runner client: `-Dredis.idp.client.secret=…` always → only when `job.redisIdp.clientSecretEnabled`; adds `-XX:-UseBASE64Intrinsics` |
| Modified | Workflow | `imageRepository` | `ghcr.io/energy-dsi/<path>` → `<IMAGE_REGISTRY>/<path>` (AWS, Azure GHA) |
| Modified | Pipeline | `rest-federator-cd.yml` | `pdev` `CLUSTER_NUM`: `2` → `1` (Azure ADO) |

---

## DPN Data Pipelines

See [Configure DPN Data Pipelines](../03-dpn-application-deployment/aws-gha-beta/02-configuration/07-configure-dpn-data-pipelines.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/07-configure-dpn-data-pipelines.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/07-configure-dpn-data-pipelines.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow | `selfServiceImagePath`<br>`consumerImageTag`<br>`fileExtractorImagePath`<br>`topicExtractorImagePath`<br>`dpn-gha-self-service-cd.yaml` | Input default `dpn-self-service` (AWS, Azure GHA)<br>Input default `1.0.1` (AWS, Azure GHA)<br>Input default `dpn-consumer-file-extractor` (AWS, Azure GHA)<br>Input default `dpn-consumer-topic-extractor` (AWS, Azure GHA)<br>New pre-deploy check: stops on `TODO` in config JSON or missing `dpn-keycloak-secrets` (AWS, Azure GHA) |
| Added | Helm value | `oauth2Proxy.keycloak.publicUrl`<br>`oauth2Proxy.keycloak.internalUrl`<br>`imageRegistry`<br>`imagePullSecretName`<br>`env.DPN_IMAGE_PULL_SECRET` | `https://dpn-keycloak.ns-dpn-01.svc.cluster.local:8443` (AWS)<br>`https://dpn-keycloak.ns-dpn-01.svc.cluster.local:8443` (AWS)<br>`""` (Azure GHA)<br>`""` (Azure GHA)<br>`""` (Azure GHA) |
| Modified | Workflow | `imageTag`<br>`dpn-gha-self-service-cd.yaml` | Self-Service, consumers and UI → Self-Service only, default `1.0.1` (AWS, Azure GHA)<br>Azure not supported → supported with `cloud: azure` (Azure GHA) |
| Modified | Config JSON | `IMAGE_REGISTRY` | `env:` of `dpn-gha-data-pipelines-cd.yaml` → key in `.github/config/aws/<environment>-<cluster>.json` (AWS) |
| Modified | Helm value | `env.DPN_IMAGE_REGISTRY`<br>`env.DPN_IMAGE_TAG`<br>`SERVICE_NAME` | Passed by workflow → set in `service/charts/values/<cloud>/<environment>-<cluster>.yaml` (AWS, Azure GHA)<br>Passed by workflow → set in the values file, shipped `latest` (AWS, Azure GHA)<br>`dpn data pipeline` → `""` (producer and consumer adaptor charts) |
| Modified | Secret | `dpn-tls`<br>`tls-auth-secret`<br>`dpn-keycloak-secrets`<br>`producer-file-dp-secret`<br>`consumer-file-dp-secret`<br>`ghcr-pull-secret` | Always copied to `ns-dpn-dp-01` → only if missing (Azure GHA)<br>Always copied to `ns-dpn-dp-01` → only if missing (Azure GHA)<br>Always copied to `ns-dpn-dp-01` → still copied (Azure GHA)<br>Always copied to `ns-dpn-dp-01` → still copied (Azure GHA)<br>Always copied to `ns-dpn-dp-01` → still copied (Azure GHA)<br>Created directly in `ns-dpn-dp-01` (Azure GHA) |

---

## DPN File Scan Service

See [Configure DPN File Scan Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/08-configure-dpn-file-scan-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/08-configure-dpn-file-scan-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/08-configure-dpn-file-scan-service.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `env.quarantineBucket`<br>`env.quarantineStorageAccount`<br>`env.quarantineContainer`<br>`keyvault.otelOauthClientSecretName`<br>`keyvault.objects`<br>`env.otelOauthEnabled`<br>`env.otelOauthClientId`<br>`env.otelOauthTokenEndpointUrl` | `""`, passed as `S3_BUCKET_QUARANTINE` (AWS)<br>New value (Azure GHA, Azure ADO)<br>New value (Azure GHA, Azure ADO)<br>`KC-SERVICE-CLIENT-SECRET` (Azure GHA, Azure ADO)<br>`KC-SERVICE-CLIENT-SECRET` added next to `UNIVERSAL-DPN-CERT-PASSWORD` (Azure GHA, Azure ADO)<br>`"true"` (Azure GHA)<br>`dpn-service-client` (Azure GHA)<br>`https://dpn-keycloak.ns-dpn-01.svc.cluster.local:8443/realms/dpn-realm/protocol/openid-connect/token` (Azure GHA) |
| Added | IAM / infra | `s3:PutObject` | Statement on `<quarantine-bucket>/*` in the IRSA role (AWS) |
| Added | Config JSON | `IMAGE_REGISTRY` | `ghcr.io/energy-dsi` (Azure GHA) |
| Modified | Secret | `TRUSTSTORE_PASSWORD` | Key Vault object `TRUSTSTORE-PASSWORD` → Kubernetes secret `tls-auth-secret` (Azure GHA, Azure ADO) |
| Modified | Helm value | `keyvault.truststorePasswordSecretName`<br>`env.truststorePath` | `"TRUSTSTORE-PASSWORD"` → `"UNIVERSAL-DPN-CERT-PASSWORD"` (Azure GHA, Azure ADO)<br>`/etc/kafka/secrets/truststore.jks` → `/etc/secrets/truststore.jks` (Azure ADO) |
| Modified | Workflow | `imageRepository` | Non-blank value applied to dry run only → also overrides `image.repository` in the deploy (AWS, Azure GHA) |

---

## Common Configuration, Firewall Rules and Shared DPN Workflows

See [Common DPN Configuration](../03-dpn-application-deployment/aws-gha-beta/02-configuration/00-common-dpn-configuration.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/00-common-dpn-configuration.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/00-common-dpn-configuration.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | IAM / infra | `dsm01.dsi(xxx).neso.energy`<br>`auth.dsm01.dsi(xxx).neso.energy`<br>`producer.dpn01.dsi(xxx).neso.energy`<br>`producer-rest01.dpn01.dsi(xxx).neso.energy`<br>`signin.neso.energy`<br>`ghcr.io/energy-dsi/*`<br>`github.com/energy-dsi/*`<br>`index.docker.io/*` | New outbound TLS 443 rule from DPN Kubernetes subnet<br>New outbound TLS 443 rule from DPN Kubernetes subnet<br>New outbound TLS 443 rule from DPN Kubernetes subnet<br>New outbound TLS 443 rule from DPN Kubernetes subnet<br>New outbound TLS 443 rule from DPN Kubernetes subnet<br>New outbound TLS 443 rule from node subnet<br>New outbound TLS 443 rule from node subnet<br>New outbound TLS 443 rule (Azure GHA) |
| Added | Workflow | `dpn-gha-shared-*`<br>`dpn-gha-shared-certificate-manager-rollback.yaml`<br>`dpn-gha-shared-certificate-manager-uninstall.yaml` | New workflows for instances `02`..`N`, input `totalDpnCount` (AWS, Azure GHA)<br>New workflow, `component`: `certificate-manager` or `vault-https` (AWS, Azure GHA)<br>New workflow, `component`: `certificate-manager`, `vault-https` or `both` (AWS, Azure GHA) |
| Added | Pipeline | `dpn-gha-certificate-manager-shared-cd.yaml`<br>`dpn-gha-dpn-tls-shared-cd.yaml`<br>`dpn-gha-vault-approle-setup-shared-cd.yaml`<br>`dpn-gha-vault-https-shared-cd.yaml`<br>`dpn-gha-vault-load-bundle-shared-cd.yaml`<br>`dpn-gha-vault-tls-bootstrap-shared-cd.yaml` | New pipeline (Azure ADO)<br>New pipeline (Azure ADO)<br>New pipeline (Azure ADO)<br>New pipeline (Azure ADO)<br>New pipeline (Azure ADO)<br>New pipeline (Azure ADO) |
| Added | Script | `shared-dpn-wiring-check.sh` | New script in `.github/config/scripts/` of the Certificate Manager, Federator Gateway and REST Federator Gateway repositories |
| Modified | Config JSON | `IMAGE_REGISTRY` | `BASE_REGISTRY` / `ACR_NAME` → `IMAGE_REGISTRY`, value `ghcr.io` → `ghcr.io/energy-dsi` (Azure GHA) |
| Removed | IAM / infra | `federator-server` | `kubectl create serviceaccount federator-server -n ns-dpn-01` → removed (Azure GHA) |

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
