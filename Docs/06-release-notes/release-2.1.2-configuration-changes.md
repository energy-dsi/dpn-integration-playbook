# Release 2.1.2 — Configuration Changes

This page lists every configuration-level change introduced since **Release 2.1.1**, organised by component. Each table marks an item as **Added**, **Removed**, or **Modified** so a participant already running Release 2.1.1 can see exactly what to review before upgrading.

This page covers **configuration and deployment surface only** (Helm values, pipeline parameters, secrets, endpoints). For narrative descriptions of each change, see the linked configuration guide for that component. Where a change does not apply to every deployment path, the Details column names the paths it applies to: **AWS** (AWS GitHub Actions), **Azure GHA** (Azure GitHub Actions) or **Azure ADO** (Azure DevOps). Authentication Service and REST Federator Gateway are released as `1.1.2`; all other components as `2.1.2`.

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
| Modified | TLS workflow file name `dpn-gha-tls-cd.yml` → `dpn-gha-tls-cd.yaml` | The Universal TLS workflow is now referenced by its `.yaml` name everywhere, and its display name is **DPN CD - Prerequisite Pipeline (Azure/AWS Universal TLS) #1** (AWS: was "AWS Universal TLS"). Any runbook or automation that dispatches it by file name must use the new name |
| Modified | Bootstrap file and secret names: `vault.csr` → `bootstrap.csr`, `vault.key` → `bootstrap.key`, GitHub secret `VAULT_KEY` → `BOOTSTRAP_KEY` | Applies to AWS and Azure GHA. `BOOTSTRAP_KEY` is the private-key input of the bundle-load workflow `dpn-gha-vault-load-bundle-cd.yaml`; set it again under the new name if you still hold it as `VAULT_KEY`. On AWS the secret is set against the Environment `aws-<environment>-<cluster>` |
| Added | `extraVaultSans` (input of `dpn-gha-tls-cd.yaml`) | AWS. Optional comma-separated DNS SANs appended to the Vault DSM bootstrap CSR (`bootstrap.csr`) only — not to the universal `server.crt`. The DSM PKI role signing the CSR must allow these domains. Default empty |
| Added | `IMAGE_REGISTRY` (config JSON, `.github/config/<cloud>/<environment>-<cluster>.json`) | AWS and Azure GHA. Registry path prepended to the workflow's optional image-repository input (`${IMAGE_REGISTRY}/<input>`). Value: `ghcr.io/energy-dsi` |
| Modified | `vaultImageRepository` (input of `dpn-gha-vault-https-cd.yaml`) | AWS and Azure GHA. Now documented as the path after `IMAGE_REGISTRY` + `/` rather than after a hardcoded `ghcr.io/energy-dsi/` |
| Added | `imagePullSecret` (Helm value) | All three. Name of the image pull secret the pod uses (chart default `ghcr-pull-secret`). `imagePullSecrets` (list), if set, takes precedence |

---

## DPN Authentication Service

See [Configure DPN Authentication Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/02-configure-dpn-authentication-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/02-configure-dpn-authentication-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/02-configure-dpn-authentication-service.md).

| Change | Item | Details |
|--------|------|---------|
| Added | `KC_UI_HOST_FEDERATOR_CLIENT_3` | AWS and Azure GHA. Third Federator Gateway Job Runner dashboard (shared instance 3); redirect URIs and web origins on `dpn-service-client` now cover `KC_UI_HOST_FEDERATOR_CLIENT_1`, `_2` and `_3`. Left at the `configure-keycloak.sh` default (in-cluster Service DNS name) unless overridden |
| Added | `dpn-gha-keycloak-rollback.yaml` and `dpn-gha-keycloak-uninstall.yaml` | AWS and Azure GHA. Rollback inputs: `environment`, `cluster`, `cloud`, `targetRevision` (`0` = previous stable revision), `confirm: dpn-keycloak` |
| Added | `dpn-keycloak-rollback-cd.yaml` | Azure ADO. Inputs `ServiceConnection`, `environment`, `dpnCluster`, `revision` (`0` = previous stable release, the default). Replaces the manual `helm rollback dpn-keycloak` as the documented route |
| Modified | `keycloakImageRepository` (input of `dpn-gha-keycloak-cd.yaml`) | AWS and Azure GHA. Now the path after your image registry prefix (`IMAGE_REGISTRY`) rather than after a hardcoded `ghcr.io/energy-dsi/` |
| Modified | `environment` input default | AWS and Azure GHA. Default changed from `test` to `dev` |
| Modified | AWS environment values files | AWS. Shipped environment is now `dev-dpn01` only; add further `<environment>-<cluster>` values files for your own environments (was `dev`/`test` × `dpn01`/`dpn02`) |

> **Known gap:** the diff for this release documents no change to the Authentication Service's NLB/load-balancer annotations, so none is listed here. Check the chart's `values.yaml` for the `1.1.2` release if you rely on custom annotations.

---

## DPN Health Monitoring Service

See [Configure DPN Health Monitoring Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/03-configure-dpn-health-monitoring-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/03-configure-dpn-health-monitoring-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/03-configure-dpn-health-monitoring-service.md).

| Change | Item | Details |
|--------|------|---------|
| Added | `provisioning.datasourceUrl` (`charts/perses/values.yaml`) | All three. Default `http://dpn-prometheus-health-ui:9081`. Perses is now provisioned with the **DPN Data Pipeline Metrics** dashboard (project `dpn-monitoring`) and a default `prometheus` datasource through the `dpn-perses-provisioning` ConfigMap — no manual setup needed |
| Modified | Secret `dpn-mon-storage-connection-string` (Thanos `objstore.yml`) | AWS. Now created on every run of `dpn-gha-prometheus-cd.yaml` from `charts/thanos/objstore-aws.yaml` (`type: S3`, credentials via IRSA) instead of manually. Set `config.bucket` (and `region`/`endpoint` if different) in that file to your own bucket first — the checked-in value is a dev-environment bucket name |
| Modified | OTel Collector `prometheusremotewrite` exporters | AWS and Azure GHA. One exporter per Prometheus replica (`prometheusRemoteWrite.replicas`, default `2`; also `podPrefix`, `headlessService`, `port`), each posting straight to its own Prometheus pod on `:9090` instead of through `dpn-prometheus-health-ui:9081`. Keep it equal to Prometheus `prometheusSpec.replicas` |
| Modified | Uninstall workflow `componentType` options (`dpn-gha-uninstall-health-monitoring.yaml`) | AWS and Azure GHA. `oauth2-proxy` (and, on AWS/Azure, `nginx`) replaced by `oauth2-portal`, `oauth2-perses`, `oauth2-jaeger`, `oauth2-osd`; `all` and the other options unchanged |
| Modified | Pull secret name `ghcr-pull-secret-new` → `ghcr-pull-secret` | Azure GHA. The Azure values files now reference `ghcr-pull-secret`; recreate the secret under the new name in `ns-dpn-health-01` |
| Modified | `environment` input default | AWS and Azure GHA. Default changed from `test` to `dev` |

---

## DPN Federator Certificate Manager

See [Configure DPN Certificate Manager](../03-dpn-application-deployment/aws-gha-beta/02-configuration/04-configure-dpn-certificate-manager.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/04-configure-dpn-certificate-manager.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/04-configure-dpn-certificate-manager.md).

| Change | Item | Details |
|--------|------|---------|
| Added | `imagePullSecret` (Helm value) | All three. Name of the image pull secret the pod uses (chart default `ghcr-pull-secret`). `imagePullSecrets` (list, default `[]`) is retained and takes precedence when set |
| Added | `IMAGE_REGISTRY` (config JSON) | AWS and Azure GHA. Same key as for the Vault Service — see that section. `imageRepository` is now the path after `IMAGE_REGISTRY` + `/` |
| Modified | TLS workflow file name | AWS and Azure GHA. `dpn-gha-tls-cd.yml` → `dpn-gha-tls-cd.yaml`; it creates `cert-manager-truststore` and `tls-auth-secret`, which the Certificate Manager requires |

> **Cross-repo dependency:** `cert-manager-truststore` and `tls-auth-secret` are produced by `dpn-gha-tls-cd.yaml`, which lives in this same repository (`dpn-federator-certificate-manager`) but is consumed by several other components. Re-running it under the new file name is enough; no secret contents change.

---

## DPN Federator Gateway

See [Configure DPN Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/05-configure-dpn-federator-gateway.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/05-configure-dpn-federator-gateway.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/05-configure-dpn-federator-gateway.md).

| Change | Item | Details |
|--------|------|---------|
| Added | `federatorServer.idp.assertionLifetimeSeconds`, `federatorClient.idp.assertionLifetimeSeconds` | All three. Optional lifetime (JWT `exp`) in seconds of the `private_key_jwt` client assertion sent to the IdP; rendered as `idp.auth.assertion.lifetime.seconds`. Not in `values.yaml` — the template defaults to `300` |
| Added | `logLevel` | All three. Top-level value (chart default `INFO`), injected as `LOG_LEVEL` into the Federator Server and Client |
| Added | `kafkaSrc.env.KAFKA_LOG_RETENTION_HOURS`, `kafkaTarget.env.KAFKA_LOG_RETENTION_HOURS` | All three. Now default to `"4320"` (180 days) in `values.yaml`, replacing `KAFKA_LOG_RETENTION_MS: "-1"` (retain forever). `KAFKA_LOG_RETENTION_MS` is only rendered when set. **Existing deployments will start expiring Kafka data after 180 days** unless you override it |
| Modified | `kafkaUI.tls.enabled` | All three. Still `false` in the chart default, but `true` in the checked-in AWS, Azure GHA and Azure ADO values files: Kafka UI is served over `https://<kafka-ui load balancer ip>:8086` (was `http`) |
| Removed | nginx observability proxy credentials for Kafka UI | All three. The nginx proxy is retired; no proxy credentials are needed. Azure GHA and Azure ADO sign in through Keycloak OIDC (`kafkaUI.oidcRbac.enabled: true`); the AWS values files run with `AUTH_TYPE: "DISABLED"` |
| Modified | `serverImageRepository`, `clientImageRepository`; `environment` default | AWS and Azure GHA. Image paths are relative to the config JSON `IMAGE_REGISTRY`; `environment` now defaults to `dev` (was `test`) |

---

## DPN REST Federator Gateway

See [Configure DPN REST Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md).

| Change | Item | Details |
|--------|------|---------|
| Added | Workflow `dpn-gha-rest-federator-role-id-creation.yaml` | AWS. Run **before the first** `dpn-gha-rest-federator-cd.yaml` deploy (inputs `environment`, `cluster`, `cloud`; default `dev` / `dpn01` / `aws`). It enables `approle`, writes `rest-federator-policy`, creates the `rest-federator` AppRole and stores `VAULT_APPROLE_SECRET_ID` / `VAULT_APPROLE_ROLE_ID` under `dpn/<environment>-<cluster>/rest-federator/` in Secrets Manager. Previously you created the AppRole and the two secrets by hand. It needs the Vault admin token in Secrets Manager (`storeRootTokenInSecretsBackend: true` on the Vault deploy) |
| Modified | Same workflow, display name | Azure GHA. Now **DPN CD - REST Federator Role ID Creation (Vault AppRole Setup)** (the "AWS" label is dropped); still run with `cloud: azure`, and the role-id still has to be copied into `restFederatorServer.vault.appRole.roleId` |
| Modified | `restFederatorServer.mtls.enabled` | Azure ADO and Azure GHA. Documented default is `false` (chart default and all four Azure values files); set it to `true` to require client certificates. Earlier docs showed `true` |
| Modified | `imageRepository`; `environment` default | AWS and Azure GHA. Path is relative to your container registry (`IMAGE_REGISTRY` on AWS); `environment` now defaults to `dev` |

---

## DPN Data Pipelines

See [Configure DPN Data Pipelines](../03-dpn-application-deployment/aws-gha-beta/02-configuration/07-configure-dpn-data-pipelines.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/07-configure-dpn-data-pipelines.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/07-configure-dpn-data-pipelines.md).

| Change | Item | Details |
|--------|------|---------|
| Added | `selfServiceImagePath` (input of `dpn-gha-self-service-cd.yaml`) | AWS and Azure GHA. Image path for `dpn-self-service` after the registry. Default `dpn-self-service`; a sub-folder such as `1.0.1/dpn-self-service` is allowed |
| Added | `consumerImageTag` | AWS and Azure GHA. Tag for the consumer file and topic extractors. Default `1.0.1` |
| Added | `fileExtractorImagePath`, `topicExtractorImagePath` | AWS and Azure GHA. Defaults `dpn-consumer-file-extractor` and `dpn-consumer-topic-extractor`. The same inputs, plus `consumerImageTag`, are also the inputs of `dpn-gha-self-service-rollback.yaml` (Azure GHA) |
| Modified | `imageTag` | AWS and Azure GHA. Now applies to the Self-Service release only (default `1.0.1`); the consumer releases take `consumerImageTag`. It is no longer passed to the UI as `env.DPN_IMAGE_TAG` |
| Modified | `env.DPN_IMAGE_REGISTRY`, `env.DPN_IMAGE_TAG` | AWS and Azure GHA. Registry and tag of the producer images the UI creates now come from `service/charts/values/<cloud>/<environment>-<cluster>.yaml` only (shipped tag `latest`); the workflow no longer sets them. Set the tag to the DSI release you deploy |
| Modified | `IMAGE_REGISTRY` location | AWS. Now a key in `.github/config/aws/<environment>-<cluster>.json` (was the `env:` block of `dpn-gha-data-pipelines-cd.yaml`); both CD workflows pass it to the consumer charts as `imageRegistry`. Azure GHA: shipped config JSONs already set `"IMAGE_REGISTRY": "ghcr.io/energy-dsi"` (earlier docs told you to add it) |
| Added | `oauth2Proxy.keycloak.publicUrl`, `oauth2Proxy.keycloak.internalUrl` | AWS. In `service/charts/values/aws/<environment>-<cluster>.yaml`. `publicUrl` is followed by the browser, `internalUrl` is used for in-cluster token and key calls. Shipped files set both to `https://dpn-keycloak.ns-dpn-01.svc.cluster.local:8443` — set them to your Keycloak address |
| Modified | Single workflow `dpn-gha-self-service-cd.yaml` for all clouds | Azure GHA. The Azure DevOps pipeline is no longer the only route for the Self-Service UI on Azure; `cloud: azure` is supported |
| Added | Pre-deploy checks of `dpn-gha-self-service-cd.yaml` | AWS and Azure GHA. The workflow stops if the config JSON still contains `TODO` placeholder values (for example `EFS_FILESYSTEM_ID`) or if `dpn-keycloak-secrets` (key `KC_SERVICE_CLIENT_SECRET`) is missing from `ns-dpn-dp-01` |
| Modified | Secrets copied into `ns-dpn-dp-01` | Azure GHA. `dpn-tls` and `tls-auth-secret` are no longer in the default copy list (copy only if missing — `dpn-gha-tls-cd.yaml` normally writes them); only `dpn-keycloak-secrets`, `producer-file-dp-secret` and `consumer-file-dp-secret` are copied. `ghcr-pull-secret` is created directly in `ns-dpn-dp-01` |

> **Known gap:** the diff documents no new S3 bucket or IAM statement for Data Pipelines on AWS in this release, so none is listed here (the only new bucket is the File Scan quarantine bucket below).

---

## DPN File Scan Service

See [Configure DPN File Scan Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/08-configure-dpn-file-scan-service.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/08-configure-dpn-file-scan-service.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/08-configure-dpn-file-scan-service.md).

| Change | Item | Details |
|--------|------|---------|
| Added | Quarantine S3 bucket and `env.quarantineBucket` | AWS. Bucket malicious files are copied to before removal from inbound (chart default `""`, e.g. `dpn-dev-01-dp-consumer-quarantine`); passed to the container as `S3_BUCKET_QUARANTINE`. You must create it yourself — neither file-scan workflow does, and the name is not read from the config JSON |
| Added | IAM `s3:PutObject` on `<quarantine-bucket>/*` | AWS. Add to the inline policy of the IRSA role (`dpn-file-scan-service-permissions` when created by `dpn-gha-file-scan-prerequisites-cd.yaml`) |
| Added | `env.quarantineStorageAccount`, `env.quarantineContainer` | Azure GHA and Azure ADO. Storage account and Blob container malicious files are copied to (`QUARANTINE_STORAGE_ACCOUNT`, `QUARANTINE_CONTAINER`; e.g. `dp-consumer-quarantine`). The workflow does not create them — provision them before deploying |
| Added | `IMAGE_REGISTRY` (config JSON) | Azure GHA. Registry prefix the CD workflow prepends to its `imageRepository` input. On AWS and Azure GHA a non-blank `imageRepository` now overrides `image.repository` in the actual deploy, not only the dry run |
| Modified | `TRUSTSTORE_PASSWORD` source and `keyvault.truststorePasswordSecretName` | Azure GHA and Azure ADO. Now read from the `tls-auth-secret` Kubernetes secret (create with `dpn-gha-tls-cd.yaml`, must exist in the namespace); the Key Vault setting is retained in values files but no longer consumed by the chart |
| Added | `keyvault.otelOauthClientSecretName` and Key Vault object `KC-SERVICE-CLIENT-SECRET` | Azure GHA and Azure ADO. Secret of `dpn-service-client` used for OTLP export; must also be listed in `keyvault.objects`. Azure GHA values files now set `env.otelOauthTokenEndpointUrl` and `env.otelOauthEnabled: "true"` |
| Modified | `env.truststorePath` | Azure ADO. Example path now `/etc/secrets/truststore.jks` (was `/etc/kafka/secrets/truststore.jks`) |
| Modified | `environment` default | AWS and Azure GHA. Default changed from `test` to `dev` |

---

## Common Configuration, Firewall Rules and Shared DPN Workflows

See [Common DPN Configuration](../03-dpn-application-deployment/aws-gha-beta/02-configuration/00-common-dpn-configuration.md) (AWS), [the Azure GHA equivalent](../03-dpn-application-deployment/azure-gha-beta/02-configuration/00-common-dpn-configuration.md) or [the Azure ADO equivalent](../03-dpn-application-deployment/azure-ado-beta/02-configuration/00-common-dpn-configuration.md).

| Change | Item | Details |
|--------|------|---------|
| Added | Outbound firewall: `dsm01.dsi(xxx).neso.energy`, `auth.dsm01.dsi(xxx).neso.energy` | All three. From the DPN Kubernetes subnet, TLS 443 |
| Added | Outbound firewall: `producer.dpn01.dsi(xxx).neso.energy`, `producer-rest01.dpn01.dsi(xxx).neso.energy` | All three. From the DPN Kubernetes subnet, TLS 443 |
| Added | Outbound firewall: `signin.neso.energy` (NESO CIAM, external user authentication) | All three. From the DPN Kubernetes subnet, TLS 443 |
| Added | Outbound firewall: `ghcr.io/energy-dsi/*`, `github.com/energy-dsi/*` | All three. Scoped to `/energy-dsi/*`, the registry the DPN images are pulled from. From the node subnet (EKS worker nodes on AWS, AKS nodes on Azure GHA, node pool agent VM on Azure ADO) |
| Added | Outbound firewall: `index.docker.io/*` | Azure GHA. Added to the Docker registry row alongside `registry-1.docker.io`, `auth.docker.io`, `production.cloudflare.docker.com` and `quay.io` |
| Modified | Config JSON key `BASE_REGISTRY` / `ACR_NAME` → `IMAGE_REGISTRY` | Azure GHA. Base container registry, value `ghcr.io/energy-dsi` (was `ghcr.io`). GHCR is used on both clouds, not Azure Container Registry |
| Removed | **ACR Push** role requirement | Azure GHA. The GitHub Actions flow pulls images from `ghcr.io`, so the identity needs no ACR Push role (still required for the ADO flow) |
| Modified | Workflow `environment` input default `test` → `dev` | AWS and Azure GHA, all CD, rollback and uninstall workflows. Pass `environment` explicitly if you relied on the old default |
| Added | Shared DPN workflows `dpn-gha-shared-*` | AWS and Azure GHA. Parallel workflows for additional instances `02`..`N` on the same cluster, each taking `totalDpnCount` (includes the primary), never touching the primary release. Include `dpn-gha-shared-certificate-manager-rollback.yaml` (`component`: `certificate-manager` or `vault-https`, `totalDpnCount` minimum `2`) and `dpn-gha-shared-certificate-manager-uninstall.yaml` (`component`: `certificate-manager`, `vault-https` or `both`, `confirm` must be exactly `uninstall`) |

> **Note:** the `dsi(xxx)` placeholder in the firewall hosts now refers to the environment domains (for example `dsipreprod1`) rather than only `dev`/`test`; the hosts must be opened from both organisations' network perspectives.

---

## Upgrade Checklist

For an organisation moving from Release 2.1.1:

1. **All components (GHA deployments)**: add `"IMAGE_REGISTRY": "ghcr.io/energy-dsi"` to each `.github/config/<cloud>/<environment>-<cluster>.json` that does not already have it (Azure GHA: replace `BASE_REGISTRY` / `ACR_NAME`). **Mandatory** if you use any optional `*ImageRepository` input, otherwise optional.
2. **Firewall rules (mandatory)**: open the new outbound hosts — `dsm01`, `auth.dsm01`, `producer`, `producer-rest01`, `signin.neso.energy`, and `ghcr.io` / `github.com` scoped to `/energy-dsi/*` (plus `index.docker.io` on Azure GHA) — from your DPN Kubernetes subnet and node subnet. Do this before the first deployment.
3. **Vault / Certificate Manager**: update any automation that dispatches `dpn-gha-tls-cd.yml` to `dpn-gha-tls-cd.yaml`. If you still hold the bundle-load secret as `VAULT_KEY`, set `BOOTSTRAP_KEY` (from `bootstrap.key`) before the next run of `dpn-gha-vault-load-bundle-cd.yaml` — **mandatory** for that workflow. `extraVaultSans` and `imagePullSecret` are optional.
4. **Federator Gateway**: decide your Kafka retention before upgrading — the new default (`KAFKA_LOG_RETENTION_HOURS: "4320"`, 180 days) replaces retain-forever. Set a larger value in your values file to keep the old behaviour. Kafka UI is now reached over `https://…:8086`; update bookmarks and any monitor.
5. **Health Monitoring**: on AWS, set `config.bucket` in `charts/thanos/objstore-aws.yaml` to your bucket and confirm the IRSA role can access it (the secret is now overwritten from this file on each `dpn-gha-prometheus-cd.yaml` run — **mandatory**, or manual edits to the secret are lost). Keep `prometheusRemoteWrite.replicas` equal to Prometheus `prometheusSpec.replicas`. On Azure GHA, recreate the pull secret as `ghcr-pull-secret` in `ns-dpn-health-01`. Update any uninstall automation that used `componentType: oauth2-proxy` or `nginx`.
6. **REST Federator Gateway (AWS)**: for a new environment, run `dpn-gha-rest-federator-role-id-creation.yaml` before the first deploy. Environments that already have the AppRole and the two Secrets Manager entries need no action. On Azure, confirm `restFederatorServer.mtls.enabled` matches the behaviour you want (`false` is the default).
7. **Data Pipelines**: if you dispatch `dpn-gha-self-service-cd.yaml` or its rollback with explicit inputs, add `consumerImageTag` and, if you use non-default image paths, `selfServiceImagePath`, `fileExtractorImagePath` and `topicExtractorImagePath`. Set `env.DPN_IMAGE_TAG` in the Self-Service values file to the release you deploy (the workflow no longer sets it). On AWS, set `oauth2Proxy.keycloak.publicUrl` / `internalUrl` if your Keycloak address differs from the shipped one. Make sure the config JSON has no `TODO` values and `dpn-keycloak-secrets` exists in `ns-dpn-dp-01`, or the run stops early.
8. **File Scan**: create the quarantine bucket (AWS) or storage account and container (Azure), set `env.quarantineBucket` or `env.quarantineStorageAccount` / `env.quarantineContainer`, and on AWS add `s3:PutObject` on the quarantine bucket to the IRSA role. **Mandatory** if you want malicious files quarantined. On Azure, make sure `tls-auth-secret` exists in the namespace and `KC-SERVICE-CLIENT-SECRET` is in `keyvault.objects`.
9. **Authentication Service**: no mandatory action. If you use the third Federator Job Runner dashboard, set or confirm `KC_UI_HOST_FEDERATOR_CLIENT_3`.
10. **Scripts and runbooks that rely on the old `environment` default**: pass `environment` explicitly; the default is now `dev`, not `test`.

---

## Review Notes

| Review Date | Last Reviewed By | Status | Version |
|-------------|-------------------|--------|---------|
| — | — | Draft — pending DSI Assurance review | V0.1.0 |
