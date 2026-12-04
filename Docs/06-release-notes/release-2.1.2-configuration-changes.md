# Release 2.1.2 — Configuration Changes

This page lists every configuration-level change introduced since **Release 2.1.1**, organised by component. Each table marks an item as **Added**, **Removed**, or **Modified** so a participant already running Release 2.1.1 can see exactly what to review before upgrading. Each line in Details describes the Item on the same line, in the same order.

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
| Added | Workflow | `extraVaultSans`<br>`dpn-gha-prerequisite-pipeline-cd.yaml`<br>`dpn-gha-shared-vault-https-cd.yaml`<br>`dpn-gha-shared-vault-load-bundle-cd.yaml`<br>`dpn-gha-shared-vault-approle-setup-cd.yaml` | New input in `dpn-gha-tls-cd.yml`, default empty. (AWS)<br>New workflow.<br>New workflow for extra Vault instances `02` to `N`. (AWS, Azure GHA)<br>New workflow for extra Vault instances `02` to `N`. (AWS, Azure GHA)<br>New workflow for extra Vault instances `02` to `N`. (AWS, Azure GHA) |
| Added | Config JSON | `IMAGE_REGISTRY` | New setting, default `ghcr.io/energy-dsi`. (AWS, Azure GHA) |
| Added | Helm value | `imagePullSecret`<br>`seal.awsKms.region`<br>`seal.awsKms.kmsKeyArn`<br>`secretsManager.secretPrefix` | New setting, default `ghcr-pull-secret`.<br>New setting, default `""`.<br>New setting, default `""`.<br>New setting, default `""`. |
| Modified | Workflow | `dpn-gha-tls-cd.yml`<br>`dpn-gha-vault-load-bundle-cd.yaml`<br>`vaultImageRepository` | Display name changed from `DPN CD - Prerequisite Pipeline (AWS Universal TLS) #1` to `DPN CD - Prerequisite Pipeline (Azure/AWS Universal TLS) #1`.<br>GitHub Environment changed from `<cloud>-<environment>-<cluster>` to `<environment>-<cluster>` for `cloud: azure`.<br>Changed from `ghcr.io/energy-dsi/<path>` to `<IMAGE_REGISTRY>/<path>`. (AWS, Azure GHA) |
| Modified | Secret | `BOOTSTRAP_KEY` | Changed from `VAULT_KEY` to `BOOTSTRAP_KEY`. (Azure GHA) |
| Modified | Chart template | `strategy` | Was not set; now `Recreate` in the `vault-https` Deployment. |

---

## DPN Authentication Service

See [Configure DPN Authentication Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/02-configure-dpn-authentication-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/02-configure-dpn-authentication-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/02-configure-dpn-authentication-service.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Script | `KC_UI_HOST_FEDERATOR_CLIENT_3` | New redirect URI `_3` for `dpn-service-client`, after `_1` and `_2`. (AWS, Azure GHA) |
| Added | Config JSON | `OAUTH2_PROXY_EXTERNAL_URL` | New setting, default `https://dpn-self-service-external.ns-dpn-dp-01.svc.cluster.local`. (AWS) |
| Added | Workflow | `dpn-gha-keycloak-rollback.yaml`<br>`dpn-gha-keycloak-uninstall.yaml` | New workflow. (AWS, Azure GHA)<br>New workflow. (AWS, Azure GHA) |
| Added | Pipeline | `dpn-keycloak-rollback-cd.yaml` | New pipeline. (Azure ADO) |
| Modified | Workflow | `keycloakImageRepository`<br>`postgresImageRepository` | Changed from `ghcr.io/energy-dsi/<path>` to `<IMAGE_REGISTRY>/<path>`. (AWS, Azure GHA)<br>Changed from `ghcr.io/energy-dsi/<path>` to `<IMAGE_REGISTRY>/<path>`. (AWS, Azure GHA) |
| Modified | Pipeline | `dpn-keycloak-cd.yaml` | Changed from `quay.io/keycloak/keycloak:26.3.2` to `26.8.2-3`. (Azure ADO) |
| Modified | Chart template | `JAVA_TOOL_OPTIONS` | Was not set; now `-XX:-UseBASE64Intrinsics` in the Keycloak container. |

---

## DPN Health Monitoring Service

See [Configure DPN Health Monitoring Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/03-configure-dpn-health-monitoring-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/03-configure-dpn-health-monitoring-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/03-configure-dpn-health-monitoring-service.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `provisioning.datasourceUrl`<br>`prometheusHealthUi.loadBalancerIP` | New setting, default `http://dpn-prometheus-health-ui:9081`.<br>New setting, default `<<your specific value>>`. |
| Added | Workflow | `dpn-gha-validate-required-secrets.yaml`<br>`imageRepository`, `imageTag` | New workflow. (Azure GHA)<br>New optional inputs, default empty, in `dpn-gha-data-prepper-cd.yaml`, `dpn-gha-perses-cd.yaml` and `dpn-gha-thanos-cd.yaml`. |
| Added | Secret | `KC-OPENSEARCH-ADMIN-PASSWORD`<br>`KC-OPENSEARCH-KIBANASERVER-PASSWORD`<br>`KC-OPENSEARCH-DATAWRITER-PASSWORD` | New Key Vault secret. (Azure GHA)<br>New Key Vault secret. (Azure GHA)<br>New Key Vault secret. (Azure GHA) |
| Modified | Helm value | `prometheusRemoteWrite.replicas`<br>`keycloakBaseUrl` | Changed from one OTel `prometheusremotewrite` exporter to `dpn-prometheus-health-ui:9081` to one per Prometheus replica at pod `:9090`. Default `2`. (AWS, Azure GHA)<br>Changed from `https://dpn-keycloak.ns-dpn-01.svc.cluster.local:8443` to `https://dpn-keycloak-service-lb.ns-dpn-01.svc.cluster.local:8443`. |
| Modified | Workflow | `dpn-gha-uninstall-health-monitoring.yaml`<br>`dpn-gha-oauth2-proxy-cd.yaml`<br>`dpn-gha-validate-required-secrets.yaml` | `componentType` values changed from `nginx` and `oauth2-proxy` to `oauth2-portal`, `oauth2-perses`, `oauth2-jaeger` and `oauth2-osd`. (AWS, Azure GHA)<br>`externalUrl` override changed from `jaeger` to `jaeger`, `opensearch` and `perses`. (AWS)<br>`ACR_NAME` input changed from `required: true` to `required: false`. |
| Modified | Secret | `ghcr-pull-secret` | Changed from `ghcr-pull-secret-new` to `ghcr-pull-secret`. (Azure GHA) |

---

## DPN Federator Certificate Manager

See [Configure DPN Certificate Manager](../03-dpn-application-deployment/aws-gha-beta/02-configuration/04-configure-dpn-certificate-manager.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/04-configure-dpn-certificate-manager.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/04-configure-dpn-certificate-manager.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `imagePullSecret`<br>`secrets.vaultAppRoleSecretId`<br>`secrets.vaultToken`<br>`vault.appRole.role`<br>`vault.appRole.mountPath` | New setting, default `ghcr-pull-secret`.<br>New values-file setting. (Azure GHA)<br>New values-file setting. (Azure GHA)<br>New setting, default `certificate-manager`. (Azure GHA)<br>New setting, default `approle`. (Azure GHA) |
| Added | Config JSON | `IMAGE_REGISTRY` | New setting. (AWS, Azure GHA) |
| Added | Workflow | `dpn-gha-shared-certificate-manager-cd.yaml`<br>`dpn-gha-shared-certificate-manager-role-id-creation.yaml` | New workflow for extra instances `02` to `N`. (AWS, Azure GHA)<br>New workflow for extra instances `02` to `N`. (AWS, Azure GHA) |
| Modified | Workflow | `imageRepository` | Changed from `<<your specific value>>/<path>` to `${IMAGE_REGISTRY}/<path>`. (AWS, Azure GHA) |
| Modified | Chart template | `serviceAccount.create`<br>`JAVA_TOOL_OPTIONS` | IRSA annotation is now added when `serviceAccount.create` or `serviceAccount.name` is set; before, only when `serviceAccount.create` was set. (AWS)<br>Was not set; now `-XX:-UseBASE64Intrinsics` in the Certificate Manager container. |
| Modified | Pipeline | `shared-certificate-manager-cd.yaml` | Approval environment changed from `certificate-manager-<environment>` to `$(APPROVAL_GROUP)`. (Azure ADO) |

---

## DPN Federator Gateway

See [Configure DPN Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/05-configure-dpn-federator-gateway.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/05-configure-dpn-federator-gateway.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/05-configure-dpn-federator-gateway.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `federatorServer.idp.assertionLifetimeSeconds`<br>`federatorClient.idp.assertionLifetimeSeconds`<br>`logLevel`<br>`kafkaSrc.env.KAFKA_LOG_RETENTION_HOURS`<br>`kafkaTarget.env.KAFKA_LOG_RETENTION_HOURS` | New setting, default `300`.<br>New setting, default `300`.<br>New setting, default `INFO`.<br>New setting, default `"4320"`. Replaces `KAFKA_LOG_RETENTION_MS: "-1"`.<br>New setting, default `"4320"`. Replaces `KAFKA_LOG_RETENTION_MS: "-1"`. |
| Added | Workflow | `dpn-gha-shared-federator-cd.yaml`<br>`dpn-gha-shared-federator-rollback.yaml`<br>`dpn-gha-shared-federator-uninstall.yaml` | New workflow for extra instances `02` to `N`. (AWS, Azure GHA)<br>New workflow for extra instances `02` to `N`. (AWS, Azure GHA)<br>New workflow for extra instances `02` to `N`. (AWS, Azure GHA) |
| Modified | Helm value | `kafkaUI.tls.enabled` | Changed from `false` to `true` in checked-in values files. |
| Modified | Workflow | `serverImageRepository`<br>`clientImageRepository` | Changed from `ghcr.io/energy-dsi/<path>` to `<IMAGE_REGISTRY>/<path>`. (AWS, Azure GHA)<br>Changed from `ghcr.io/energy-dsi/<path>` to `<IMAGE_REGISTRY>/<path>`. (AWS, Azure GHA) |
| Modified | Chart template | `proxy_buffer_size`<br>`large_client_header_buffers`<br>`serviceAccount.create`<br>`JAVA_TOOL_OPTIONS` | Changed from nginx default to `32k`.<br>Changed from nginx default to `4 32k`.<br>IRSA annotation is now added when `serviceAccount.create` or `serviceAccount.name` is set; before, only when `serviceAccount.create` was set. (AWS)<br>Was not set; now `-XX:-UseBASE64Intrinsics`. |
| Removed | Secret | `nginx proxy credentials` | Removed. Kafka UI nginx basic-auth, replaced by Keycloak OIDC. (Azure ADO) |

---

## DPN REST Federator Gateway

See [Configure DPN REST Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow | `dpn-gha-rest-federator-role-id-creation.yaml`<br>`dpn-gha-demo-runner-cd.yaml`<br>`dpn-gha-shared-rest-federator-cd.yaml`<br>`dpn-gha-shared-rest-federator-rollback.yaml`<br>`dpn-gha-shared-rest-federator-uninstall.yaml`<br>`dpn-gha-shared-demo-runner-client-cd.yaml`<br>`dpn-gha-shared-demo-runner-client-uninstall.yaml` | New workflow, restored after removal in 2.1.1. (AWS)<br>New workflow. (Azure GHA)<br>New workflow for extra instances `02` to `N`. (AWS, Azure GHA)<br>New workflow for extra instances `02` to `N`. (AWS, Azure GHA)<br>New workflow for extra instances `02` to `N`. (AWS, Azure GHA)<br>New workflow for extra instances `02` to `N`. (AWS, Azure GHA)<br>New workflow for extra instances `02` to `N`. (AWS, Azure GHA) |
| Modified | Helm value | `restFederatorServer.mtls.enabled`<br>`job.otel.logExportBatchSize` | Changed from `true` to `false`. (Azure ADO, Azure GHA)<br>New setting, default `1`. |
| Modified | Chart template | `JAVA_TOOL_OPTIONS` | Demo runner client `-Dredis.idp.client.secret=…` changed from always set to only when `job.redisIdp.clientSecretEnabled`. Also adds `-XX:-UseBASE64Intrinsics`. |
| Modified | Workflow | `imageRepository` | Changed from `ghcr.io/energy-dsi/<path>` to `<IMAGE_REGISTRY>/<path>`. (AWS, Azure GHA) |
| Modified | Pipeline | `rest-federator-cd.yml` | `pdev` `CLUSTER_NUM` changed from `2` to `1`. (Azure ADO) |

---

## DPN Data Pipelines

See [Configure DPN Data Pipelines](../03-dpn-application-deployment/aws-gha-beta/02-configuration/07-configure-dpn-data-pipelines.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/07-configure-dpn-data-pipelines.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/07-configure-dpn-data-pipelines.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow | `selfServiceImagePath`<br>`consumerImageTag`<br>`fileExtractorImagePath`<br>`topicExtractorImagePath`<br>`dpn-gha-self-service-cd.yaml` | New input, default `dpn-self-service`. (AWS, Azure GHA)<br>New input, default `1.0.1`. (AWS, Azure GHA)<br>New input, default `dpn-consumer-file-extractor`. (AWS, Azure GHA)<br>New input, default `dpn-consumer-topic-extractor`. (AWS, Azure GHA)<br>New pre-deploy check. Stops on `TODO` in config JSON or missing `dpn-keycloak-secrets`. (AWS, Azure GHA) |
| Added | Helm value | `oauth2Proxy.keycloak.publicUrl`<br>`oauth2Proxy.keycloak.internalUrl`<br>`imageRegistry`<br>`imagePullSecretName`<br>`env.DPN_IMAGE_PULL_SECRET` | New setting, default `https://dpn-keycloak.ns-dpn-01.svc.cluster.local:8443`. (AWS)<br>New setting, default `https://dpn-keycloak.ns-dpn-01.svc.cluster.local:8443`. (AWS)<br>New setting, default `""`. (Azure GHA)<br>New setting, default `""`. (Azure GHA)<br>New setting, default `""`. (Azure GHA) |
| Modified | Workflow | `imageTag`<br>`dpn-gha-self-service-cd.yaml` | Changed from Self-Service, consumers and UI to Self-Service only. Default `1.0.1`. (AWS, Azure GHA)<br>Azure is now supported with `cloud: azure`. It was not supported before. (Azure GHA) |
| Modified | Config JSON | `IMAGE_REGISTRY` | Changed from `env:` of `dpn-gha-data-pipelines-cd.yaml` to a key in `.github/config/aws/<environment>-<cluster>.json`. (AWS) |
| Modified | Helm value | `env.DPN_IMAGE_REGISTRY`<br>`env.DPN_IMAGE_TAG`<br>`SERVICE_NAME` | Changed from passed by workflow to set in `service/charts/values/<cloud>/<environment>-<cluster>.yaml`. (AWS, Azure GHA)<br>Changed from passed by workflow to set in the values file, shipped as `latest`. (AWS, Azure GHA)<br>Changed from `dpn data pipeline` to `""` in producer and consumer adaptor charts. |
| Modified | Secret | `dpn-tls`<br>`tls-auth-secret`<br>`dpn-keycloak-secrets`<br>`producer-file-dp-secret`<br>`consumer-file-dp-secret`<br>`ghcr-pull-secret` | Changed from always copied to `ns-dpn-dp-01` to only copied if missing. (Azure GHA)<br>Changed from always copied to `ns-dpn-dp-01` to only copied if missing. (Azure GHA)<br>Still copied to `ns-dpn-dp-01`; was always copied. (Azure GHA)<br>Still copied to `ns-dpn-dp-01`; was always copied. (Azure GHA)<br>Still copied to `ns-dpn-dp-01`; was always copied. (Azure GHA)<br>Now created directly in `ns-dpn-dp-01`. (Azure GHA) |

---

## DPN File Scan Service

See [Configure DPN File Scan Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/08-configure-dpn-file-scan-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/08-configure-dpn-file-scan-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/08-configure-dpn-file-scan-service.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value | `env.quarantineBucket`<br>`env.quarantineStorageAccount`<br>`env.quarantineContainer`<br>`keyvault.otelOauthClientSecretName`<br>`keyvault.objects`<br>`env.otelOauthEnabled`<br>`env.otelOauthClientId`<br>`env.otelOauthTokenEndpointUrl` | New setting, default `""`, passed as `S3_BUCKET_QUARANTINE`. (AWS)<br>New setting. (Azure GHA, Azure ADO)<br>New setting. (Azure GHA, Azure ADO)<br>New setting, default `KC-SERVICE-CLIENT-SECRET`. (Azure GHA, Azure ADO)<br>New entry `KC-SERVICE-CLIENT-SECRET`, added next to `UNIVERSAL-DPN-CERT-PASSWORD`. (Azure GHA, Azure ADO)<br>New setting, default `"true"`. (Azure GHA)<br>New setting, default `dpn-service-client`. (Azure GHA)<br>New setting, default `https://dpn-keycloak.ns-dpn-01.svc.cluster.local:8443/realms/dpn-realm/protocol/openid-connect/token`. (Azure GHA) |
| Added | IAM / infra | `s3:PutObject` | New statement on `<quarantine-bucket>/*` in the IRSA role. (AWS) |
| Added | Config JSON | `IMAGE_REGISTRY` | New setting, default `ghcr.io/energy-dsi`. (Azure GHA) |
| Modified | Secret | `TRUSTSTORE_PASSWORD` | Changed from Key Vault object `TRUSTSTORE-PASSWORD` to Kubernetes secret `tls-auth-secret`. (Azure GHA, Azure ADO) |
| Modified | Helm value | `keyvault.truststorePasswordSecretName`<br>`env.truststorePath` | Changed from `"TRUSTSTORE-PASSWORD"` to `"UNIVERSAL-DPN-CERT-PASSWORD"`. (Azure GHA, Azure ADO)<br>Changed from `/etc/kafka/secrets/truststore.jks` to `/etc/secrets/truststore.jks`. (Azure ADO) |
| Modified | Workflow | `imageRepository` | Changed from applying a non-blank value to dry run only to also overriding `image.repository` in the deploy. (AWS, Azure GHA) |

---

## Common Configuration, Firewall Rules and Shared DPN Workflows

See [Common DPN Configuration](../03-dpn-application-deployment/aws-gha-beta/02-configuration/00-common-dpn-configuration.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/00-common-dpn-configuration.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/00-common-dpn-configuration.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | IAM / infra | `dsm01.dsi(xxx).neso.energy`<br>`auth.dsm01.dsi(xxx).neso.energy`<br>`producer.dpn01.dsi(xxx).neso.energy`<br>`producer-rest01.dpn01.dsi(xxx).neso.energy`<br>`signin.neso.energy`<br>`ghcr.io/energy-dsi/*`<br>`github.com/energy-dsi/*`<br>`index.docker.io/*` | New outbound TLS 443 rule from DPN Kubernetes subnet.<br>New outbound TLS 443 rule from DPN Kubernetes subnet.<br>New outbound TLS 443 rule from DPN Kubernetes subnet.<br>New outbound TLS 443 rule from DPN Kubernetes subnet.<br>New outbound TLS 443 rule from DPN Kubernetes subnet.<br>New outbound TLS 443 rule from node subnet.<br>New outbound TLS 443 rule from node subnet.<br>New outbound TLS 443 rule. (Azure GHA) |
| Added | Workflow | `dpn-gha-shared-*`<br>`dpn-gha-shared-certificate-manager-rollback.yaml`<br>`dpn-gha-shared-certificate-manager-uninstall.yaml` | New workflows for extra instances `02` to `N`, with input `totalDpnCount`. (AWS, Azure GHA)<br>New workflow, `component` is `certificate-manager` or `vault-https`. (AWS, Azure GHA)<br>New workflow, `component` is `certificate-manager`, `vault-https` or `both`. (AWS, Azure GHA) |
| Added | Pipeline | `dpn-gha-certificate-manager-shared-cd.yaml`<br>`dpn-gha-dpn-tls-shared-cd.yaml`<br>`dpn-gha-vault-approle-setup-shared-cd.yaml`<br>`dpn-gha-vault-https-shared-cd.yaml`<br>`dpn-gha-vault-load-bundle-shared-cd.yaml`<br>`dpn-gha-vault-tls-bootstrap-shared-cd.yaml` | New pipeline. (Azure ADO)<br>New pipeline. (Azure ADO)<br>New pipeline. (Azure ADO)<br>New pipeline. (Azure ADO)<br>New pipeline. (Azure ADO)<br>New pipeline. (Azure ADO) |
| Added | Script | `shared-dpn-wiring-check.sh` | New script in `.github/config/scripts/` of the Certificate Manager, Federator Gateway and REST Federator Gateway repositories. |
| Modified | Config JSON | `IMAGE_REGISTRY` | Changed from `BASE_REGISTRY` and `ACR_NAME` to `IMAGE_REGISTRY`. Value changed from `ghcr.io` to `ghcr.io/energy-dsi`. (Azure GHA) |
| Removed | IAM / infra | `federator-server` | Removed. Was `kubectl create serviceaccount federator-server -n ns-dpn-01`. (Azure GHA) |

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
