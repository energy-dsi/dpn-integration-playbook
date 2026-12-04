# Release 2.1.1 — Configuration Changes

This page lists every configuration-level change introduced since **Release 2.1.0**, organised by component. Each table marks an item as **Added**, **Removed**, or **Modified** so a participant already running Release 2.1.0 can see exactly what to review before upgrading.

This page covers **configuration and deployment surface only** (Helm values, pipeline and workflow inputs, secrets, endpoints, config JSON keys, values overlays). For narrative descriptions of each change, see the linked configuration guide for that component.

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

| Change | Item | Details |
|--------|------|---------|
| Added | `shared-*` pipelines (`shared-vault-https-cd`, `shared-vault-load-bundle-cd`, `shared-vault-approle-setup-cd`, `shared-certificate-manager-cd`, `shared-federator-cd`, `shared-rest-federator-cd`, `shared-demo-runner-client-cd`, plus `shared-*-rollback` and `shared-*-uninstall-cd`)<br>`totalDpnCount` | Pipelines under `.pipelines/azure-pipelines/cd-pipelines/shared-dpn/`; deploy only `-0N` releases, never the primary.<br>Total DPNs including the primary (`2` deploys `02`; `3` deploys `02` and `03`); same value in every run. |
| Added | `values-<env>-<cluster>-0N.yaml` overlays<br>Per-LOE identity keys | Layered as `-f values-<env>-<cluster>.yaml -f values-<env>-<cluster>-0N.yaml`.<br>Unique `oauth2.clientId`, `federatorServer.idp.clientId`, `federatorClient.idp.clientId`, `restFederatorServer.idp.clientId`, `job.idp.clientId`, `cert.subject.cn`, `cert.subject.altNames`, AppRole `roleId`; `loadBalancerIP: ""`. |
| Added | Per-instance secrets | Key Vault `VAULT-TOKEN-0N`, `VAULT-APPROLE-SECRET-ID-0N`; Secret `certificate-manager-0N-secrets`; ConfigMap `dpn-certificate-manager-0N-config`; Secure Files `bootstrap-0N.key`, `certificate-0N.pem`, `ca-chain-0N.pem` |
| Modified | Shared Vault name<br>Federator ConfigMaps | `dpn-vault-https-0N` via `fullnameOverride` (release `vault-https-0N`, `service.aliasEnabled: false`).<br>Per-instance server and client ConfigMaps set by `shared-federator-cd`; demo runner client uses `job.clientProperties.configMapName`. |
| Modified | DPN Portal `charts/dpn-portal/values-dpn01.yaml` | Per instance, add the federator client and Vault URLs to `otherUiUrls` and the tiles **GRPC Gateway Client N** and **Certification Vault Service N**; re-run portal CD. |
| Modified | Keycloak `charts/keycloak/scripts/configure-keycloak.sh` | Per instance, define `KC_UI_HOST_FEDERATOR_CLIENT_N` and add it to `redirectUris` and `webOrigins` of `dpn-service-client`; re-run Keycloak CD |

> **Cross-repo dependency:** deploy the Certificate Manager before the federator, REST federator and demo runner client; client ID and `roleId` must match across all four overlays.

---

## DPN Vault Service and TLS Prerequisite Pipeline

See [Configure DPN Vault Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/01-configure-dpn-vault-service.md) and [Common DPN Configuration](../03-dpn-application-deployment/aws-gha-beta/02-configuration/00-common-dpn-configuration.md). AWS GHA only.

| Change | Item | Details |
|--------|------|---------|
| Modified | `dpn-gha-tls-cd.yaml` → `dpn-gha-tls-cd.yml`<br>GitHub Environment | Workflow file renamed.<br>`dpn-gha-tls-cd.yml` and `dpn-gha-vault-load-bundle-cd.yaml` run in `aws-<environment>-<cluster>`; define `DPN_TLS_*`, `BOOTSTRAP_KEY`, `CERTIFICATE_PEM`, `CA_CHAIN_PEM` there (or at repository level). |
| Modified | `VAULT_KEY` → `BOOTSTRAP_KEY`<br>`DPN_TLS_CLIENT_P12_PASSWORD` | Holds `bootstrap.key` contents (was `vault.key`); CSR published as `certs/bootstrap.csr` (was `certs/vault.csr`).<br>Protects `dpn-client.p12` (was `dsm-client.p12`). |
| Modified | `targetNamespace`<br>`runVaultInit` | Also accepts `ns-dpn-dp-01`.<br>Default `true`; now also waits for Vault, initialises if needed and waits for auto-unseal. |

---

## DPN Authentication Service

See [Configure DPN Authentication Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/02-configure-dpn-authentication-service.md). AWS GHA only.

| Change | Item | Details |
|--------|------|---------|
| Added | `KC_UI_HOST_JAEGER_PROXY`, `KC_UI_HOST_PERSES_PROXY`, `KC_UI_HOST_OPENSEARCH_DASHBOARDS_PROXY` | `configure-keycloak.sh` registers the `oauth2-proxy` hosts (defaults `dpn-oauth2-proxy-jaeger`, `-perses`, `-osd` in `ns-dpn-health-01`) on `dpn-service-client` |
| Modified | `cloudProvider: aws` | Keep set in AWS values files (chart default `azure`); renders internal NLB annotations on `dpn-keycloak-service-lb`; needs AWS Load Balancer Controller. |
| Modified | `service.loadBalancer.loadBalancerIP` | Ignored on AWS; keep `""`. |

---

## DPN Health Monitoring Service

See [Configure DPN Health Monitoring Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/03-configure-dpn-health-monitoring-service.md). AWS GHA only.

| Change | Item | Details |
|--------|------|---------|
| Added | **Validate Required Secrets** job in `dpn-gha-health-monitoring-cd-install.yaml` | Fails if `tls-auth-secret` (`KEYSTORE_PASSWORD`, `TRUSTSTORE_PASSWORD`) is missing in `ns-dpn-health-01`, or `ADMIN_PASSWORD`, `KIBANASERVER_PASSWORD`, `DATAWRITER_PASSWORD` are missing under `dpn/<environment>-<cluster>/opensearch/` |
| Modified | `charts/thanos/objstore-aws.yaml`<br>`dpn-mon-storage-connection-string` | Set the Thanos S3 bucket; give Prometheus' ServiceAccount an IRSA role for it.<br>Now created by the Prometheus workflow (key `objstore.yml`). |
| Modified | `otelImageRepository`, `portalImageRepository` | Resolved relative to config JSON `IMAGE_REGISTRY`. |

---

## DPN Federator Gateway and Certificate Manager

See [Configure DPN Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/05-configure-dpn-federator-gateway.md) and [Configure DPN Certificate Manager](../03-dpn-application-deployment/aws-gha-beta/02-configuration/04-configure-dpn-certificate-manager.md). AWS GHA only.

| Change | Item | Details |
|--------|------|---------|
| Added | Gateway `imagePullSecret` | `ghcr-pull-secret` in the checked-in AWS values files. |
| Added | `tls-auth-secret` check in `dpn-gha-federator-cd` and `dpn-gha-certificate-manager-cd.yaml` | Fails early if `tls-auth-secret` is missing (gateway: non-empty `KEYSTORE_PASSWORD`, `TRUSTSTORE_PASSWORD`); run `dpn-gha-tls-cd.yml` first. |
| Modified | `serverImageRepository`, `clientImageRepository` | Relative to config JSON `IMAGE_REGISTRY`. |
| Modified | `federatorClient.storage.aws.bucket` and Server bucket | Must exist before deployment; IRSA only, no S3 secrets. |
| Modified | Certificate Manager `cert.subject.altNames` | Include the load-balancer DNS name when clients use it. |

---

## DPN REST Federator Gateway

See [Configure DPN REST Federator Gateway](../03-dpn-application-deployment/aws-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md). AWS GHA only.

| Change | Item | Details |
|--------|------|---------|
| Added | `imagePullSecret` | `ghcr-pull-secret` in `NAMESPACE`; empty skips `imagePullSecrets`. |
| Added | `demoRunnerServer.vault.*` | `uri`, `truststorePath`, `authMethod`, `appRole.mountPath`, `appRole.renewalIntervalSeconds`, `appRole.secretIdSecretName` / `secretIdSecretKey` (`dpn-rest-federator-server-secrets` / `VAULT_APPROLE_SECRET_ID`), `tlsEnabled`, `tlsBasePath`, `tlsKeystoreAlias`; truststore password from `dpn/<environment>-<cluster>/demo-runner-server/VAULT_TRUSTSTORE_PASSWORD`. |
| Modified | `dpn/<environment>-<cluster>/rest-federator/VAULT_APPROLE_ROLE_ID`, `VAULT_APPROLE_SECRET_ID` | Store both in Secrets Manager before first deploy; `secretsManager.secretPrefix` stays `dpn/<environment>-<cluster>/rest-federator`. |
| Modified | `restFederatorServer.vault.appRole.roleId` | Values-file value is a fallback only; CD overrides it from Secrets Manager. |
| Removed | `dpn-gha-rest-federator-role-id-creation.yaml`, `scripts/vault/setup-approle.sh`, `scripts/vault/rest-federator-policy.hcl` | Provision AppRole `rest-federator` manually: enable `approle`; policy read/list on `pki-client/data/node-net/client/*` and `pki-client/metadata/node-net/client/*`, read on `sys/mounts`; reference `token_ttl=1h`, `token_max_ttl=4h`, non-expiring `secret_id`. |

> **Cross-repo dependency:** deploy the REST Federator before the demo runner server (same namespace); it reads the CSI-synced `secret-id`.

---

## DPN Data Pipelines

See [Configure DPN Data Pipelines](../03-dpn-application-deployment/aws-gha-beta/02-configuration/07-configure-dpn-data-pipelines.md). AWS GHA only.

| Change | Item | Details |
|--------|------|---------|
| Modified | Consumer stage and target S3 buckets | Not created by `dpn-gha-self-service-cd.yaml`. Stage: `dpn-<environment>-<cluster-no>-dp-consumer-stage-<account-id>-<region>`; target: `dp-consumer-target-<environment>-<cluster-no>-<account-id>-<region>`; set as `srcContainerName` / `targetContainerName` in `blueprints/consumer/file/extractor/charts/values.yaml`. |
| Modified | IRSA role `dpn-data-pipeline` policy | `arn:aws:s3:::*` replaced by scoped statements; adds `ProducerDataProductBuckets` (`s3:CreateBucket`, `s3:DeleteBucket`, `s3:ListBucket`, `s3:GetBucketLocation`, object access) for buckets ending `-stage` or `-target`. |
| Modified | `dpn-tls` in `ns-dpn-dp-01` | Created by `dpn-gha-tls-cd.yaml` with `targetNamespace: ns-dpn-dp-01`. |

> **Known gap:** S3 bucket names are global; reusing a data product name across environments or accounts fails with `BucketAlreadyExists`.

---

## DPN File Scan Service

See [Configure DPN File Scan Service](../03-dpn-application-deployment/aws-gha-beta/02-configuration/08-configure-dpn-file-scan-service.md). AWS GHA only.

| Change | Item | Details |
|--------|------|---------|
| Added | `imagePullSecret` | `ghcr-pull-secret`. |
| Added | `IMAGE_REGISTRY`, `EFS_FILESYSTEM_ID` config JSON keys | `IMAGE_REGISTRY` read only when `imageRepository` is set; prerequisites workflow fails if any JSON value starts with `<`. |
| Added | `tls-auth-secret` check in `dpn-gha-file-scan-cd.yaml` | Fails early if `TRUSTSTORE_PASSWORD` is missing. |
| Modified | `FILESCAN_SOURCE_BUCKET`, `FILESCAN_DEST_BUCKET` | Not created by the workflows. Inbound: `dp-consumer-raw-<environment>-<cluster-no>-<account-id>-<region>`; outbound: `dpn-<environment>-<cluster-no>-dp-consumer-stage-<account-id>-<region>`. |
| Modified | `serviceAccount.create`, `.name`, `.irsaRoleArn` | `create: true` required on AWS (chart default `false`); `irsaRoleArn` sets `eks.amazonaws.com/role-arn`. |
| Modified | `keyvault.otelOauthClientSecretName` | Read from `dpn-keycloak-secrets` (`KC_SERVICE_CLIENT_SECRET`), not Secrets Manager. |

---

## Upgrade Checklist

Moving from Release 2.1.0:

1. **AWS GHA, mandatory if re-running TLS or Vault bundle workflows:** use `dpn-gha-tls-cd.yml`; rename secret `VAULT_KEY` to `BOOTSTRAP_KEY`; define it with `DPN_TLS_*`, `CERTIFICATE_PEM`, `CA_CHAIN_PEM` in Environment `aws-<environment>-<cluster>`.
2. **AWS GHA:** run `dpn-gha-tls-cd.yml` before Certificate Manager, Federator Gateway and File Scan CD; confirm the OpenSearch passwords exist in Secrets Manager before Health Monitoring CD.
3. **AWS GHA, REST Federator (new environments):** provision the `rest-federator` AppRole and store `VAULT_APPROLE_ROLE_ID` / `VAULT_APPROLE_SECRET_ID`; ensure `ghcr-pull-secret` exists or set `imagePullSecret` empty.
4. **AWS GHA, Data Pipelines and File Scan:** create the inbound, stage and target buckets; review the new scoped `dpn-data-pipeline` IRSA policy.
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
