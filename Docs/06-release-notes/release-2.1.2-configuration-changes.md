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
| Added | Workflow<br>Workflow | `extraVaultSans`<br>`dpn-gha-prerequisite-pipeline-cd.yaml` | AWS, input of `dpn-gha-tls-cd.yml`: optional comma-separated DNS SANs for `bootstrap.csr` only, default empty<br>New workflow **DPN CD - Prerequisite Pipeline (Universal TLS)**; inputs `environment`, `cluster`, `cloud`, `targetNamespace`, `country`, `org`, `extraVaultSans`, `keystorePassword`, `truststorePassword` |
| Added | Config JSON<br>Helm value<br>Helm value | `IMAGE_REGISTRY`<br>`imagePullSecret`<br>`seal.awsKms.region`, `seal.awsKms.kmsKeyArn`, `secretsManager.secretPrefix` | `ghcr.io/energy-dsi` (AWS, Azure GHA)<br>Default `ghcr-pull-secret`; `imagePullSecrets` (default `[]`) takes precedence (all three, `vault-https` chart)<br>Default `""` each (`vault-https` chart) |
| Added | Workflow | `dpn-gha-shared-vault-https-cd.yaml`, `dpn-gha-shared-vault-load-bundle-cd.yaml`, `dpn-gha-shared-vault-approle-setup-cd.yaml` | AWS, Azure GHA: Vault instances `02`..`N`; inputs `environment`, `cluster`, `cloud`, `totalDpnCount`; HTTPS workflow also `vaultImageTag`, `vaultImageRepository`, `runVaultInit` |
| Modified | Workflow<br>Workflow | `dpn-gha-tls-cd.yml` display name<br>`dpn-gha-vault-load-bundle-cd.yaml` GitHub Environment | **DPN CD - Prerequisite Pipeline (AWS Universal TLS) #1** → **DPN CD - Prerequisite Pipeline (Azure/AWS Universal TLS) #1**<br>`<cloud>-<environment>-<cluster>` → `<environment>-<cluster>` when `cloud: azure` (unchanged for `aws`) |
| Modified | Secret | `VAULT_KEY` → `BOOTSTRAP_KEY` | `vault.key` → `bootstrap.key` contents (Azure GHA; AWS already renamed in 2.1.1) |
| Modified | Workflow<br>Chart template | `vaultImageRepository`<br>`vault-https` Deployment `strategy` | `ghcr.io/energy-dsi/<path>` → `<IMAGE_REGISTRY>/<path>` (AWS, Azure GHA)<br>unset → `Recreate` (single `ReadWriteOnce` volume) |

---

## DPN Authentication Service

See [Configure DPN Authentication Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/02-configure-dpn-authentication-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/02-configure-dpn-authentication-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/02-configure-dpn-authentication-service.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Script<br>Config JSON | `KC_UI_HOST_FEDERATOR_CLIENT_3`<br>`OAUTH2_PROXY_EXTERNAL_URL` | `dpn-service-client` redirect URIs and web origins: Job Runner dashboards `_1`, `_2` → `_1`, `_2`, `_3` (AWS, Azure GHA)<br>Key in `.github/config/aws/<environment>-<cluster>.json`, shipped `https://dpn-self-service-external.ns-dpn-dp-01.svc.cluster.local` (AWS) |
| Added | Workflow | `dpn-gha-keycloak-rollback.yaml`, `dpn-gha-keycloak-uninstall.yaml` | AWS, Azure GHA; rollback inputs `environment`, `cluster`, `cloud`, `targetRevision` (`0` = previous stable), `confirm: dpn-keycloak` |
| Added | Pipeline | `dpn-keycloak-rollback-cd.yaml` | Azure ADO; inputs `ServiceConnection`, `environment`, `dpnCluster`, `revision` (`0` = previous stable, default) |
| Modified | Workflow | `keycloakImageRepository`, `postgresImageRepository` | `ghcr.io/energy-dsi/<path>` → `<IMAGE_REGISTRY>/<path>` (AWS, Azure GHA) |
| Modified | Helm value | AWS values files | `dev-dpn01`, `dev-dpn02`, `test-dpn01`, `test-dpn02` → `dev-dpn01` only; add `<environment>-<cluster>` files for your own environments (AWS) |
| Modified | Helm value<br>Pipeline<br>Chart template | `image.tag`<br>`dpn-keycloak-cd.yaml` image import<br>`JAVA_TOOL_OPTIONS` | `26.3.2` → `26.8.2-3`<br>`quay.io/keycloak/keycloak:26.3.2` → `26.8.2-3` (Azure ADO)<br>unset → `-XX:-UseBASE64Intrinsics` on the Keycloak container |

---

## DPN Health Monitoring Service

See [Configure DPN Health Monitoring Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/03-configure-dpn-health-monitoring-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/03-configure-dpn-health-monitoring-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/03-configure-dpn-health-monitoring-service.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value<br>Helm value | `provisioning.datasourceUrl` (`charts/perses/values.yaml`)<br>`prometheusHealthUi.loadBalancerIP` | Default `http://dpn-prometheus-health-ui:9081`; Perses provisioned with **DPN Data Pipeline Metrics** dashboard and `prometheus` datasource (all three)<br>Placeholder `<<your specific value>>` in `charts/prometheus/prometheus-community-values.yaml`; set your load balancer IP |
| Added | Workflow<br>Secret | `dpn-gha-validate-required-secrets.yaml`<br>`KC-OPENSEARCH-ADMIN-PASSWORD`, `KC-OPENSEARCH-KIBANASERVER-PASSWORD`, `KC-OPENSEARCH-DATAWRITER-PASSWORD` | Azure GHA pre-check: Key Vault `KC-SERVICE-CLIENT-SECRET` and `tls-auth-secret` in `ns-dpn-health-01` must exist; input `ACR_NAME` `required: true` → `required: false`<br>Key Vault secrets must exist before the Kafka deploy (Azure GHA) |
| Added | Workflow | `imageRepository`, `imageTag` | Optional inputs of `dpn-gha-data-prepper-cd.yaml`, `dpn-gha-perses-cd.yaml`, `dpn-gha-thanos-cd.yaml`, default empty; non-blank sets `image.repository=${IMAGE_REGISTRY}/<imageRepository>` and `image.tag` |
| Modified | Helm value<br>Helm value | OTel Collector `prometheusremotewrite` exporters<br>`keycloakBaseUrl` | One exporter to `dpn-prometheus-health-ui` port `9081` → one exporter per Prometheus replica, straight to pod `:9090`: `prometheusRemoteWrite.replicas` (default `2`), keep equal to `prometheusSpec.replicas` (AWS, Azure GHA)<br>`https://dpn-keycloak.ns-dpn-01.svc.cluster.local:8443` → `https://dpn-keycloak-service-lb.ns-dpn-01.svc.cluster.local:8443` (`charts/kafka-stack/values/azure/dev-dpn01.yaml`) |
| Modified | Workflow<br>Workflow | `dpn-gha-uninstall-health-monitoring.yaml` `componentType`<br>`dpn-gha-oauth2-proxy-cd.yaml` `externalUrl` override | `nginx`, `oauth2-proxy` → `oauth2-portal`, `oauth2-perses`, `oauth2-jaeger`, `oauth2-osd` (AWS, Azure GHA)<br>`jaeger` only → `jaeger`, `opensearch` (`dpn-oauth2-proxy-osd`, port `5601`), `perses` (`dpn-oauth2-proxy-perses`, port `8083`) (AWS) |
| Modified | Secret | `ghcr-pull-secret-new` → `ghcr-pull-secret` | Recreate in `ns-dpn-health-01` (Azure GHA) |

---

## DPN Federator Certificate Manager

See [Configure DPN Certificate Manager](../03-dpn-application-deployment/aws-gha-beta/02-configuration/04-configure-dpn-certificate-manager.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/04-configure-dpn-certificate-manager.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/04-configure-dpn-certificate-manager.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value<br>Config JSON | `imagePullSecret`<br>`IMAGE_REGISTRY` | Default `ghcr-pull-secret`; `imagePullSecrets` (default `[]`) takes precedence (all three)<br>Config JSON key; `imageRepository` is the path after it (AWS, Azure GHA) |
| Added | Helm value<br>Helm value | `secrets.vaultAppRoleSecretId`, `secrets.vaultToken`<br>`vault.appRole.role`, `vault.appRole.mountPath` | Direct values-file option with `keyvault.enabled: false` and empty `existingSecret.name` (Azure GHA)<br>Defaults `certificate-manager` and `approle` (Azure GHA) |
| Added | Workflow | `dpn-gha-shared-certificate-manager-cd.yaml`, `dpn-gha-shared-certificate-manager-role-id-creation.yaml` | AWS, Azure GHA: instances `02`..`N`; inputs `environment`, `cluster`, `cloud`, `totalDpnCount`; CD also `imageTag`, `imageRepository` |
| Modified | Workflow | `imageRepository` | `<<your specific value>>/<path>` → `${IMAGE_REGISTRY}/<path>` (AWS, Azure GHA) |
| Modified | Chart template<br>Chart template | IRSA ServiceAccount annotation<br>`JAVA_TOOL_OPTIONS` | Rendered when `serviceAccount.create` → rendered when `serviceAccount.create` or `serviceAccount.name` is set (AWS; also `vault-https`)<br>unset → `-XX:-UseBASE64Intrinsics` on the Certificate Manager container |
| Modified | Pipeline | `shared-certificate-manager-cd.yaml` approval environment | `certificate-manager-<environment>` → `$(APPROVAL_GROUP)` (Azure ADO) |

---

## DPN Federator Gateway

See [Configure DPN Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/05-configure-dpn-federator-gateway.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/05-configure-dpn-federator-gateway.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/05-configure-dpn-federator-gateway.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value<br>Helm value | `federatorServer.idp.assertionLifetimeSeconds`, `federatorClient.idp.assertionLifetimeSeconds`<br>`logLevel` | Optional, template default `300` seconds (`idp.auth.assertion.lifetime.seconds`)<br>Chart default `INFO`, injected as `LOG_LEVEL` |
| Added | Helm value | `kafkaSrc.env.KAFKA_LOG_RETENTION_HOURS`, `kafkaTarget.env.KAFKA_LOG_RETENTION_HOURS` | `KAFKA_LOG_RETENTION_MS: "-1"` (retain forever) → `"4320"` (180 days); set a larger value to keep old behaviour |
| Added | Workflow | `dpn-gha-shared-federator-cd.yaml`, `dpn-gha-shared-federator-rollback.yaml`, `dpn-gha-shared-federator-uninstall.yaml` | AWS, Azure GHA: instances `02`..`N`; inputs `environment`, `cluster`, `cloud`, `totalDpnCount`; CD also `imageTag`, `serverImageRepository`, `clientImageRepository`; rollback `revisions`, `confirm`; uninstall `confirm` |
| Modified | Helm value | `kafkaUI.tls.enabled` | `false` → `true` in checked-in values files (chart default `false`); Kafka UI `http://<kafka-ui load balancer ip>:8086` → `https://<kafka-ui load balancer ip>:8086` |
| Modified | Workflow | `serverImageRepository`, `clientImageRepository` | `ghcr.io/energy-dsi/<path>` → `<IMAGE_REGISTRY>/<path>` (AWS, Azure GHA) |
| Modified | Chart template<br>Chart template<br>Chart template | Federator client nginx `proxy_buffer_size`, `large_client_header_buffers`<br>IRSA ServiceAccount annotation<br>`JAVA_TOOL_OPTIONS` | nginx defaults → `32k` (`4 32k` for header buffers), so Keycloak token cookies no longer fail with 502<br>Rendered when `serviceAccount.create` → rendered when `serviceAccount.create` or `serviceAccount.name` is set (AWS)<br>unset → `-XX:-UseBASE64Intrinsics` on federator, Kafka, ZooKeeper and Kafka UI containers |
| Removed | Secret | nginx proxy credentials for Kafka UI | nginx basic-auth → Keycloak OIDC sign-in (`kafkaUI.oidcRbac.enabled: true`) (Azure ADO) |

---

## DPN REST Federator Gateway

See [Configure DPN REST Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow | `dpn-gha-rest-federator-role-id-creation.yaml` | Restored (removed in 2.1.1) (AWS): run before first `dpn-gha-rest-federator-cd.yaml`; inputs `environment`, `cluster`, `cloud` (default `dev` / `dpn01` / `aws`); creates AppRole `rest-federator` and stores `VAULT_APPROLE_ROLE_ID` / `VAULT_APPROLE_SECRET_ID` under `dpn/<environment>-<cluster>/rest-federator/`; needs `storeRootTokenInSecretsBackend: true` on the Vault deploy |
| Added | Workflow | `dpn-gha-demo-runner-cd.yaml` | Azure GHA: inputs `environment`, `cluster`, `cloud: azure`, `imageTag` (required), `serverImageRepository`, `clientImageRepository`, `deployServer`, `runClient`, `mpan`, `postcode`, `assetId`, `fspId`, `retryMaxAttempts` |
| Added | Workflow | `dpn-gha-shared-rest-federator-cd.yaml`, `dpn-gha-shared-rest-federator-rollback.yaml`, `dpn-gha-shared-rest-federator-uninstall.yaml`, `dpn-gha-shared-demo-runner-client-cd.yaml`, `dpn-gha-shared-demo-runner-client-uninstall.yaml` | AWS, Azure GHA: instances `02`..`N`; inputs `environment`, `cluster`, `cloud`, `totalDpnCount`; REST CD `imageTag`, `imageRepository`; demo runner CD `imageTag`, `clientImageRepository`, `mpan`, `postcode`, `assetId`, `fspId`; rollback `component`, `revisions`; uninstall `confirm` |
| Modified | Helm value | `restFederatorServer.mtls.enabled` | `true` → `false` (documented default); set `true` to require client certificates (Azure ADO, Azure GHA) |
| Modified | Helm value<br>Chart template | `job.otel.logExportBatchSize`<br>`JAVA_TOOL_OPTIONS` (demo runner client) | New key, default `1`<br>`-Dredis.idp.client.secret=…` always → only when `job.redisIdp.clientSecretEnabled`, plus `-XX:-UseBASE64Intrinsics` |
| Modified | Workflow<br>Pipeline | `imageRepository`<br>`rest-federator-cd.yml` `pdev` `CLUSTER_NUM` | `ghcr.io/energy-dsi/<path>` → `<IMAGE_REGISTRY>/<path>` (AWS, Azure GHA)<br>`2` → `1` (Azure ADO) |

---

## DPN Data Pipelines

See [Configure DPN Data Pipelines](../03-dpn-application-deployment/aws-gha-beta/02-configuration/07-configure-dpn-data-pipelines.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/07-configure-dpn-data-pipelines.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/07-configure-dpn-data-pipelines.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Workflow | `selfServiceImagePath`, `consumerImageTag`, `fileExtractorImagePath`, `topicExtractorImagePath` | Inputs of `dpn-gha-self-service-cd.yaml` and `dpn-gha-self-service-rollback.yaml` (AWS, Azure GHA): defaults `dpn-self-service`, `1.0.1`, `dpn-consumer-file-extractor`, `dpn-consumer-topic-extractor` |
| Added | Helm value | `oauth2Proxy.keycloak.publicUrl`, `oauth2Proxy.keycloak.internalUrl` | `service/charts/values/aws/<environment>-<cluster>.yaml` (AWS): browser and in-cluster Keycloak URLs; shipped `https://dpn-keycloak.ns-dpn-01.svc.cluster.local:8443`, set to your Keycloak address |
| Added | Workflow | Pre-deploy checks | Run stops if config JSON contains `TODO` values or `dpn-keycloak-secrets` (`KC_SERVICE_CLIENT_SECRET`) is missing in `ns-dpn-dp-01` (AWS, Azure GHA) |
| Modified | Workflow<br>Helm value | `imageTag`<br>`env.DPN_IMAGE_REGISTRY`, `env.DPN_IMAGE_TAG` | Tag for Self-Service, both consumers and UI `env.DPN_IMAGE_TAG` → Self-Service release only (default `1.0.1`); consumers use `consumerImageTag` (AWS, Azure GHA)<br>Passed by the workflow → set only in `service/charts/values/<cloud>/<environment>-<cluster>.yaml` (shipped tag `latest`); set it to the release you deploy (AWS, Azure GHA) |
| Modified | Config JSON<br>Helm value<br>Helm value | `IMAGE_REGISTRY`<br>Azure GHA Self-Service values file<br>`SERVICE_NAME` (producer and consumer adaptor charts) | AWS: `env:` of `dpn-gha-data-pipelines-cd.yaml` → key in `.github/config/aws/<environment>-<cluster>.json`; Azure GHA: shipped config JSONs already set `ghcr.io/energy-dsi`<br>No Azure file → `service/charts/values/azure/<environment>-<cluster>.yaml` ships only `env.DPN_IMAGE_TAG: latest`; add `imageRegistry`, `imagePullSecretName`, `env.DPN_IMAGE_REGISTRY`, `env.DPN_IMAGE_PULL_SECRET` (default `""`) (Azure GHA)<br>`dpn data pipeline` → `""` (uses the Helm release name, so each deployment is its own Prometheus `job`) |
| Modified | Workflow<br>Secret | `dpn-gha-self-service-cd.yaml` on Azure<br>Secrets copied into `ns-dpn-dp-01` | No Azure values files → Azure GHA supported (`cloud: azure`)<br>`dpn-tls`, `tls-auth-secret`, `dpn-keycloak-secrets`, `producer-file-dp-secret`, `consumer-file-dp-secret` always → only `dpn-keycloak-secrets`, `producer-file-dp-secret`, `consumer-file-dp-secret`; `dpn-tls` and `tls-auth-secret` only if missing; `ghcr-pull-secret` created directly in `ns-dpn-dp-01` (Azure GHA) |

---

## DPN File Scan Service

See [Configure DPN File Scan Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/08-configure-dpn-file-scan-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/08-configure-dpn-file-scan-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/08-configure-dpn-file-scan-service.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | Helm value<br>IAM / infra | `env.quarantineBucket`<br>IAM `s3:PutObject` on `<quarantine-bucket>/*` | AWS: chart default `""` (e.g. `dpn-dev-01-dp-consumer-quarantine`), passed as `S3_BUCKET_QUARANTINE`; create the bucket yourself<br>Add the statement to the IRSA role (AWS) |
| Added | Helm value | `env.quarantineStorageAccount`, `env.quarantineContainer` | Azure GHA, Azure ADO: e.g. `dp-consumer-quarantine`; provision before deploy |
| Added | Config JSON<br>Helm value | `IMAGE_REGISTRY`<br>`keyvault.otelOauthClientSecretName`, `KC-SERVICE-CLIENT-SECRET`, `UNIVERSAL-DPN-CERT-PASSWORD` | Config JSON key `ghcr.io/energy-dsi` (Azure GHA)<br>Azure GHA, Azure ADO: `KC-SERVICE-CLIENT-SECRET` listed in `keyvault.objects` alongside `UNIVERSAL-DPN-CERT-PASSWORD`; Azure GHA values files set `env.otelOauthEnabled: "true"`, `env.otelOauthClientId: dpn-service-client` and `env.otelOauthTokenEndpointUrl` |
| Modified | Secret<br>Helm value | `TRUSTSTORE_PASSWORD` source<br>`env.truststorePath` | Key Vault object `TRUSTSTORE-PASSWORD` → Kubernetes secret `tls-auth-secret`, must exist in the namespace; `keyvault.truststorePasswordSecretName` `"TRUSTSTORE-PASSWORD"` → `"UNIVERSAL-DPN-CERT-PASSWORD"`, retained but unused (Azure GHA, Azure ADO)<br>Example `/etc/kafka/secrets/truststore.jks` → `/etc/secrets/truststore.jks` (Azure ADO) |
| Modified | Workflow | `imageRepository` | Non-blank value applied to the dry run only → also overrides `image.repository` in the actual deploy (AWS, Azure GHA) |

---

## Common Configuration, Firewall Rules and Shared DPN Workflows

See [Common DPN Configuration](../03-dpn-application-deployment/aws-gha-beta/02-configuration/00-common-dpn-configuration.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/00-common-dpn-configuration.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/00-common-dpn-configuration.md).

| Change | Type | Item | Details |
|--------|------|------|---------|
| Added | IAM / infra | Outbound firewall hosts (TLS 443) | `dsm01.dsi(xxx).neso.energy`, `auth.dsm01.dsi(xxx).neso.energy`, `producer.dpn01.dsi(xxx).neso.energy`, `producer-rest01.dpn01.dsi(xxx).neso.energy`, `signin.neso.energy` from the DPN Kubernetes subnet; `ghcr.io/energy-dsi/*`, `github.com/energy-dsi/*` from the node subnet (EKS nodes on AWS, node pool agent VM on Azure ADO, AKS nodes on Azure GHA, `github.com` only); `index.docker.io/*` (Azure GHA) (all three unless stated) |
| Added | Workflow | `dpn-gha-shared-*` workflows | AWS, Azure GHA: instances `02`..`N`, input `totalDpnCount` (includes primary); `dpn-gha-shared-certificate-manager-rollback.yaml` (`component`: `certificate-manager` or `vault-https`, `totalDpnCount` minimum `2`); `dpn-gha-shared-certificate-manager-uninstall.yaml` (`component`: `certificate-manager`, `vault-https` or `both`; `confirm: uninstall`) |
| Added | Pipeline<br>Script | `dpn-gha-certificate-manager-shared-cd.yaml`, `dpn-gha-dpn-tls-shared-cd.yaml`, `dpn-gha-vault-approle-setup-shared-cd.yaml`, `dpn-gha-vault-https-shared-cd.yaml`, `dpn-gha-vault-load-bundle-shared-cd.yaml`, `dpn-gha-vault-tls-bootstrap-shared-cd.yaml`<br>`shared-dpn-wiring-check.sh` | Azure ADO: inputs `ServiceConnection`, `environment`, `dpnCluster` plus component inputs (e.g. `imageTag`, `vaultImageTag`, `targetNamespace`, `extraVaultSans`)<br>`.github/config/scripts/shared-dpn-wiring-check.sh` in the Certificate Manager, Federator Gateway and REST Federator Gateway repositories: arguments `--rendered`, `--instance`, `--label`, `--expect-client-id`, `--expect-role-id`; exits `1` if instance `NN` is not wired only to `dpn-vault-https-NN` |
| Modified | Config JSON | Config JSON key `BASE_REGISTRY` / `ACR_NAME` → `IMAGE_REGISTRY` | `ghcr.io` → `ghcr.io/energy-dsi` (Azure GHA) |
| Removed | IAM / infra | `federator-server` ServiceAccount creation step | `kubectl create serviceaccount federator-server -n ns-dpn-01` → removed (Azure GHA) |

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
