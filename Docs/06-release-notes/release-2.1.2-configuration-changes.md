# Release 2.1.2 — Configuration Changes

This page lists every configuration-level change introduced since **Release 2.1.1**, organised by component. Each table marks an item as **Added**, **Removed**, or **Modified** so a participant already running Release 2.1.1 can see exactly what to review before upgrading.

This page covers **configuration and deployment surface only** (Helm values, pipeline and workflow inputs, secrets, config JSON keys, firewall rules). For narrative descriptions of each change, see the linked configuration guide for that component. Where a change does not apply to every deployment path, the Details column names the paths it applies to: **AWS** (AWS GitHub Actions), **Azure GHA** (Azure GitHub Actions) or **Azure ADO** (Azure DevOps). Authentication Service and REST Federator Gateway are released as `1.1.2`; all other components as `2.1.2`.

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

| Change | Item | Details |
|--------|------|---------|
| Added | `extraVaultSans` | AWS, input of `dpn-gha-tls-cd.yaml`: optional comma-separated DNS SANs for `bootstrap.csr` only, default empty |
| Added | `IMAGE_REGISTRY`<br>`imagePullSecret` | `ghcr.io/energy-dsi` (AWS, Azure GHA, config JSON)<br>Default `ghcr-pull-secret`; `imagePullSecrets` takes precedence (all three, Helm value) |
| Modified | `dpn-gha-tls-cd.yml` → `dpn-gha-tls-cd.yaml` | TLS workflow reverts to `.yaml` (AWS); display name is now **DPN CD - Prerequisite Pipeline (Azure/AWS Universal TLS) #1** |
| Modified | `VAULT_KEY` → `BOOTSTRAP_KEY` | Bundle-load secret holds `bootstrap.key` (Azure GHA; AWS already renamed in 2.1.1) |
| Modified | `vaultImageRepository` | Path after `IMAGE_REGISTRY` + `/` (AWS, Azure GHA) |

---

## DPN Authentication Service

See [Configure DPN Authentication Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/02-configure-dpn-authentication-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/02-configure-dpn-authentication-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/02-configure-dpn-authentication-service.md).

| Change | Item | Details |
|--------|------|---------|
| Added | `KC_UI_HOST_FEDERATOR_CLIENT_3` | `dpn-service-client` redirect URIs and web origins cover Job Runner dashboards `_1`, `_2`, `_3` (AWS, Azure GHA) |
| Added | `dpn-gha-keycloak-rollback.yaml`, `dpn-gha-keycloak-uninstall.yaml` | AWS, Azure GHA; rollback inputs `environment`, `cluster`, `cloud`, `targetRevision` (`0` = previous stable), `confirm: dpn-keycloak` |
| Added | `dpn-keycloak-rollback-cd.yaml` | Azure ADO; inputs `ServiceConnection`, `environment`, `dpnCluster`, `revision` (`0` = previous stable, default) |
| Modified | `keycloakImageRepository`<br>`environment` default | Path after `IMAGE_REGISTRY` (AWS, Azure GHA)<br>`test` → `dev` (AWS, Azure GHA) |
| Modified | AWS values files | Shipped: `dev-dpn01` only; add `<environment>-<cluster>` files for your own environments (AWS) |

---

## DPN Health Monitoring Service

See [Configure DPN Health Monitoring Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/03-configure-dpn-health-monitoring-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/03-configure-dpn-health-monitoring-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/03-configure-dpn-health-monitoring-service.md).

| Change | Item | Details |
|--------|------|---------|
| Added | `provisioning.datasourceUrl` (`charts/perses/values.yaml`) | Default `http://dpn-prometheus-health-ui:9081`; Perses provisioned with **DPN Data Pipeline Metrics** dashboard and `prometheus` datasource (all three) |
| Added | Required-secrets pre-check | `dpn-gha-validate-required-secrets-cd.yaml` (Azure GHA): Key Vault `KC-SERVICE-CLIENT-SECRET`, `KC-OPENSEARCH-ADMIN-PASSWORD`, `KC-OPENSEARCH-KIBANASERVER-PASSWORD`, `KC-OPENSEARCH-DATAWRITER-PASSWORD` and `tls-auth-secret` in `ns-dpn-health-01` must exist |
| Modified | OTel Collector `prometheusremotewrite` exporters | One exporter per Prometheus replica, straight to pod `:9090`: `prometheusRemoteWrite.replicas` (default `2`), keep equal to `prometheusSpec.replicas` (AWS, Azure GHA) |
| Modified | `dpn-gha-uninstall-health-monitoring.yaml` `componentType` | `oauth2-proxy` replaced by `oauth2-portal`, `oauth2-perses`, `oauth2-jaeger`, `oauth2-osd` (AWS, Azure GHA) |
| Modified | `ghcr-pull-secret-new` → `ghcr-pull-secret`<br>`environment` default | Recreate in `ns-dpn-health-01` (Azure GHA)<br>`test` → `dev` (AWS, Azure GHA) |

---

## DPN Federator Certificate Manager

See [Configure DPN Certificate Manager](../03-dpn-application-deployment/aws-gha-beta/02-configuration/04-configure-dpn-certificate-manager.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/04-configure-dpn-certificate-manager.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/04-configure-dpn-certificate-manager.md).

| Change | Item | Details |
|--------|------|---------|
| Added | `imagePullSecret`<br>`IMAGE_REGISTRY` | Default `ghcr-pull-secret`; `imagePullSecrets` (default `[]`) takes precedence (all three)<br>Config JSON key; `imageRepository` is the path after it (AWS, Azure GHA) |
| Added | `secrets.vaultAppRoleSecretId`, `secrets.vaultToken`<br>`vault.appRole.role`, `vault.appRole.mountPath` | Direct values-file option with `keyvault.enabled: false` and empty `existingSecret.name` (Azure GHA)<br>Defaults `certificate-manager` and `approle` (Azure GHA) |
| Modified | `dpn-gha-tls-cd.yml` → `dpn-gha-tls-cd.yaml` | Workflow file name (AWS) |

---

## DPN Federator Gateway

See [Configure DPN Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/05-configure-dpn-federator-gateway.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/05-configure-dpn-federator-gateway.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/05-configure-dpn-federator-gateway.md).

| Change | Item | Details |
|--------|------|---------|
| Added | `federatorServer.idp.assertionLifetimeSeconds`, `federatorClient.idp.assertionLifetimeSeconds` | Optional, template default `300` seconds |
| Added | `logLevel` | Chart default `INFO`, injected as `LOG_LEVEL` |
| Added | `kafkaSrc.env.KAFKA_LOG_RETENTION_HOURS`, `kafkaTarget.env.KAFKA_LOG_RETENTION_HOURS` | Default `"4320"` (180 days) replaces `KAFKA_LOG_RETENTION_MS: "-1"` (retain forever); set a larger value to keep old behaviour |
| Modified | `kafkaUI.tls.enabled` | `true` in checked-in values files (chart default `false`); Kafka UI at `https://<kafka-ui load balancer ip>:8086` |
| Modified | `serverImageRepository`, `clientImageRepository`<br>`environment` default | Path after `IMAGE_REGISTRY` (AWS, Azure GHA)<br>`test` → `dev` (AWS, Azure GHA) |
| Removed | nginx proxy credentials for Kafka UI | Azure ADO; sign in through Keycloak OIDC (`kafkaUI.oidcRbac.enabled: true`) |

---

## DPN REST Federator Gateway

See [Configure DPN REST Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md).

| Change | Item | Details |
|--------|------|---------|
| Added | `dpn-gha-rest-federator-role-id-creation.yaml` | Restored (removed in 2.1.1) (AWS): run before first `dpn-gha-rest-federator-cd.yaml`; inputs `environment`, `cluster`, `cloud` (default `dev` / `dpn01` / `aws`); creates AppRole `rest-federator` and stores `VAULT_APPROLE_ROLE_ID` / `VAULT_APPROLE_SECRET_ID` under `dpn/<environment>-<cluster>/rest-federator/`; needs `storeRootTokenInSecretsBackend: true` on the Vault deploy |
| Added | `dpn-gha-demo-runner-cd.yaml` | Azure GHA: inputs `environment`, `cluster`, `cloud: azure`, `imageTag` (required), `serverImageRepository`, `clientImageRepository`, `deployServer`, `runClient`, `mpan`, `postcode`, `assetId`, `fspId`, `retryMaxAttempts` |
| Modified | `restFederatorServer.mtls.enabled` | Documented default `false`; set `true` to require client certificates (Azure ADO, Azure GHA) |
| Modified | Role ID workflow display name | **DPN CD - REST Federator Role ID Creation (Vault AppRole Setup)** (Azure GHA) |
| Modified | `imageRepository`<br>`environment` default | Path after container registry (`IMAGE_REGISTRY` on AWS) (AWS, Azure GHA)<br>`test` → `dev` (AWS, Azure GHA) |

---

## DPN Data Pipelines

See [Configure DPN Data Pipelines](../03-dpn-application-deployment/aws-gha-beta/02-configuration/07-configure-dpn-data-pipelines.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/07-configure-dpn-data-pipelines.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/07-configure-dpn-data-pipelines.md).

| Change | Item | Details |
|--------|------|---------|
| Added | `selfServiceImagePath`, `consumerImageTag`, `fileExtractorImagePath`, `topicExtractorImagePath` | Inputs of `dpn-gha-self-service-cd.yaml` and `dpn-gha-self-service-rollback.yaml` (AWS, Azure GHA): defaults `dpn-self-service`, `1.0.1`, `dpn-consumer-file-extractor`, `dpn-consumer-topic-extractor` |
| Added | `oauth2Proxy.keycloak.publicUrl`, `oauth2Proxy.keycloak.internalUrl` | `service/charts/values/aws/<environment>-<cluster>.yaml` (AWS): browser and in-cluster Keycloak URLs; shipped `https://dpn-keycloak.ns-dpn-01.svc.cluster.local:8443`, set to your Keycloak address |
| Added | Pre-deploy checks | Run stops if config JSON contains `TODO` values or `dpn-keycloak-secrets` (`KC_SERVICE_CLIENT_SECRET`) is missing in `ns-dpn-dp-01` (AWS, Azure GHA) |
| Modified | `imageTag`<br>`env.DPN_IMAGE_REGISTRY`, `env.DPN_IMAGE_TAG` | Self-Service release only (default `1.0.1`); no longer passed to UI (AWS, Azure GHA)<br>Set only in `service/charts/values/<cloud>/<environment>-<cluster>.yaml` (shipped tag `latest`); set it to the release you deploy (AWS, Azure GHA) |
| Modified | `IMAGE_REGISTRY`<br>Azure GHA Self-Service values file | AWS: now a key in `.github/config/aws/<environment>-<cluster>.json` (was `env:` of `dpn-gha-data-pipelines-cd.yaml`); Azure GHA: shipped config JSONs already set `ghcr.io/energy-dsi`<br>`service/charts/values/azure/<environment>-<cluster>.yaml` ships only `env.DPN_IMAGE_TAG: latest`; add `imageRegistry`, `imagePullSecretName`, `env.DPN_IMAGE_REGISTRY`, `env.DPN_IMAGE_PULL_SECRET` (Azure GHA) |
| Modified | `dpn-gha-self-service-cd.yaml` on Azure<br>Secrets copied into `ns-dpn-dp-01` | Azure GHA now supported (`cloud: azure`)<br>Only `dpn-keycloak-secrets`, `producer-file-dp-secret`, `consumer-file-dp-secret`; `dpn-tls` and `tls-auth-secret` only if missing; `ghcr-pull-secret` created directly in `ns-dpn-dp-01` (Azure GHA) |

---

## DPN File Scan Service

See [Configure DPN File Scan Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/08-configure-dpn-file-scan-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/08-configure-dpn-file-scan-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/08-configure-dpn-file-scan-service.md).

| Change | Item | Details |
|--------|------|---------|
| Added | `env.quarantineBucket`; IAM `s3:PutObject` on `<quarantine-bucket>/*` | AWS: chart default `""` (e.g. `dpn-dev-01-dp-consumer-quarantine`), passed as `S3_BUCKET_QUARANTINE`; create the bucket yourself and add the IAM statement to the IRSA role |
| Added | `env.quarantineStorageAccount`, `env.quarantineContainer` | Azure GHA, Azure ADO: e.g. `dp-consumer-quarantine`; provision before deploy |
| Added | `IMAGE_REGISTRY`<br>`keyvault.otelOauthClientSecretName`, `KC-SERVICE-CLIENT-SECRET`, `UNIVERSAL-DPN-CERT-PASSWORD` | Config JSON key (Azure GHA)<br>Azure GHA, Azure ADO: list `KC-SERVICE-CLIENT-SECRET` in `keyvault.objects`, alongside `UNIVERSAL-DPN-CERT-PASSWORD`; Azure GHA values files set `env.otelOauthTokenEndpointUrl` and `env.otelOauthEnabled: "true"` |
| Modified | `TRUSTSTORE_PASSWORD` source<br>`env.truststorePath` | Read from Kubernetes secret `tls-auth-secret`, must exist in the namespace; `keyvault.truststorePasswordSecretName` retained but unused (Azure GHA, Azure ADO)<br>Example `/etc/secrets/truststore.jks` (Azure ADO) |
| Modified | `imageRepository`<br>`environment` default | Non-blank value now overrides `image.repository` in the actual deploy, not only the dry run (AWS, Azure GHA)<br>`test` → `dev` (AWS, Azure GHA) |

---

## Common Configuration, Firewall Rules and Shared DPN Workflows

See [Common DPN Configuration](../03-dpn-application-deployment/aws-gha-beta/02-configuration/00-common-dpn-configuration.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/00-common-dpn-configuration.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/00-common-dpn-configuration.md).

| Change | Item | Details |
|--------|------|---------|
| Added | Outbound firewall hosts (TLS 443) | `dsm01.dsi(xxx).neso.energy`, `auth.dsm01.dsi(xxx).neso.energy`, `producer.dpn01.dsi(xxx).neso.energy`, `producer-rest01.dpn01.dsi(xxx).neso.energy`, `signin.neso.energy` from the DPN Kubernetes subnet; `ghcr.io/energy-dsi/*`, `github.com/energy-dsi/*` from the node subnet (EKS nodes on AWS, node pool agent VM on Azure ADO, AKS nodes on Azure GHA, `github.com` only); `index.docker.io/*` (Azure GHA) (all three unless stated) |
| Added | `dpn-gha-shared-*` workflows | AWS, Azure GHA: instances `02`..`N`, input `totalDpnCount` (includes primary); `dpn-gha-shared-certificate-manager-rollback.yaml` (`component`: `certificate-manager` or `vault-https`, `totalDpnCount` minimum `2`); `dpn-gha-shared-certificate-manager-uninstall.yaml` (`component`: `certificate-manager`, `vault-https` or `both`; `confirm: uninstall`) |
| Modified | Config JSON key `BASE_REGISTRY` / `ACR_NAME` → `IMAGE_REGISTRY` | `ghcr.io/energy-dsi` (was `ghcr.io`) (Azure GHA) |
| Modified | `environment` input default | `test` → `dev` on CD, rollback and uninstall workflows (AWS, Azure GHA) |
| Removed | `federator-server` ServiceAccount creation step | `kubectl create serviceaccount federator-server -n ns-dpn-01` (Azure GHA) |

---

## Upgrade Checklist

For an organisation moving from Release 2.1.1:

1. **Firewall rules (mandatory)**: open the new outbound hosts before the first deployment.
2. **GHA deployments**: add `"IMAGE_REGISTRY": "ghcr.io/energy-dsi"` to each `.github/config/<cloud>/<environment>-<cluster>.json` (Azure GHA: replace `BASE_REGISTRY` / `ACR_NAME`). Mandatory if you use any `*ImageRepository` input.
3. **All GHA workflows**: pass `environment` explicitly if you relied on the old `test` default.
4. **AWS**: dispatch `dpn-gha-tls-cd.yaml` (not `.yml`).
5. **Azure GHA Vault**: set `BOOTSTRAP_KEY` if you still hold `VAULT_KEY`.
6. **Federator Gateway**: set `KAFKA_LOG_RETENTION_HOURS` if you need more than 180 days; update Kafka UI URL to `https://…:8086`.
7. **Health Monitoring**: keep `prometheusRemoteWrite.replicas` equal to `prometheusSpec.replicas` (AWS, Azure GHA); recreate `ghcr-pull-secret` in `ns-dpn-health-01` (Azure GHA); update uninstall automation using `oauth2-proxy`; create the three `KC-OPENSEARCH-*-PASSWORD` Key Vault secrets (Azure GHA).
8. **REST Federator Gateway (AWS)**: for a new environment, run `dpn-gha-rest-federator-role-id-creation.yaml` before the first deploy.
9. **Data Pipelines**: add `consumerImageTag` (and the `*ImagePath` inputs if non-default) to explicit dispatches; set `env.DPN_IMAGE_TAG` in the Self-Service values file; set `oauth2Proxy.keycloak.*` on AWS if your Keycloak address differs; remove `TODO` values from the config JSON.
10. **File Scan (optional, mandatory for quarantine)**: create the quarantine bucket (AWS) or storage account and container (Azure), set the matching `env.quarantine*` values, and add `s3:PutObject` to the IRSA role (AWS); on Azure ensure `tls-auth-secret` exists and `KC-SERVICE-CLIENT-SECRET` is in `keyvault.objects`.

---

## Review Notes

| Review Date | Last Reviewed By | Status | Version |
|-------------|-------------------|--------|---------|
| — | — | Draft — pending DSI Assurance review | V0.1.0 |
