Release : 2.1.0 - Oct 2026

# DPN REST Federator Gateway Configuration

This section describes how to configure and deploy the **DPN REST Federator Gateway**, provided by the `dpn-rest-federator-gateway` repository. It is a **REST/HTTPS-based alternative to the gRPC Federator Gateway**, for producers and consumers that need a synchronous, request/response API instead of a streamed Kafka-to-Kafka pipeline. It reuses the same Management Node, Identity Provider, and certificate infrastructure as the gRPC Federator Gateway, so both federation styles can be run side by side against a single DPN control plane.

> **Depends on Vault and the Certificate Manager.** Like the gRPC Federator Gateway, the REST Federator Gateway reads its mTLS keystore/truststore material directly from Vault at start-up. Complete [Configure DPN Vault Service](01-configure-dpn-vault-service.md) and [Configure DPN Certificate Manager](04-configure-dpn-certificate-manager.md) first, and ensure the certificate's SANs cover this gateway's endpoint (e.g. `producer-rest01.<dpn>...`) in addition to the gRPC Federator's.

> **Single environment, single cluster, multi-cloud:** These instructions target **one environment** (`<env>`) and **one DPN cluster** (`<cluster>`). The CD workflow also takes a **`cloud`** input (`azure`/`aws`/`gcp`, default `aws` — select `azure` explicitly) that selects which per-cloud config file (`.github/config/azure/<environment>-<cluster>.json`) and values file (`values/azure/<environment>-<cluster>.yaml`) to resolve — see [Step4](#step4-configure-deployment-parameters).

---

## Table of Contents

- [Overview](#overview)
- [Repository Components](#repository-components)
  - [Running the reference demo](#running-the-reference-demo)
- [REST Endpoint Behaviour and Release Scope](#rest-endpoint-behaviour-and-release-scope)
- [Step1: Meet the Prerequisites](#step1-meet-the-prerequisites)
- [Step2: Configure Secrets](#step2-configure-secrets)
- [Step3: Environment Configuration](#step3-environment-configuration)
  - [Step3a: Configure the Gateway](#step3a-configure-the-gateway)
  - [Step3b: Configure Vault Authentication](#step3b-configure-vault-authentication)
    - [One-time AppRole setup (Azure, before first deploy)](#one-time-approle-setup-azure-before-first-deploy)
  - [Step3c: Configure Autoscaling](#step3c-configure-autoscaling)
  - [Step3d: Configure Azure ServiceAccount (Workload Identity)](#step3d-configure-azure-serviceaccount-workload-identity)
  - [Step3e: Configure OTel Collector Security](#step3e-configure-otel-collector-security)
  - [Step3f: Configure Redis Security](#step3f-configure-redis-security)
- [Step4: Configure Deployment Parameters](#step4-configure-deployment-parameters)
- [Integrating a Consumer](#integrating-a-consumer)
- [Review Notes](#review-notes)

---

## Overview

The gateway is a **generic authorising reverse proxy** — it carries no business logic and no knowledge of any particular data product. On the producer (server) side:

1. Terminates mTLS and validates the caller's JWT against the DSM Identity Provider (Keycloak) — client identity comes from the token's `azp`/`client_id` claim.
2. Verifies the caller is a registered consumer of a REST data product via the Management Node's product configuration.
3. Verifies the caller's certificate has not been revoked, via an OCSP check against the Management Node.
4. Checks the request's HTTP method and path against that product's allowed-path configuration.
5. Forwards the authorised request — method, path, query string, headers and body — verbatim to a configured internal backend (authenticated with a shared API key, since the backend sits outside the DPN trust chain), and returns the backend's response verbatim.

On the consumer (client) side, an organisation imports the `rest-federator-client` library into its own application rather than deploying a separate component. The library bootstraps from the Management Node (`getConsumerConfig`) to discover subscribed products, builds a per-product mTLS-enabled HTTP client with certificate hot-reload, attaches a Bearer token, and exposes `get`/`post`/`put`/`patch`/`delete(ProductKey(organisation, productName), path, ...)`. The client does **not** police allowed paths itself — the gateway enforces that authoritatively.

| Component | Purpose |
|-----------|---------|
| REST Federator Server (`dpn-rest-federator`) | The gateway described above. Deployed as a container |
| Redis (`dpn-redis`, this chart's own release) | Cache used by the gateway; deployed and rolled back independently of the gateway itself |
| `rest-federator-client` | Importable library jar — not a deployed component. A consumer's own application depends on it |

Supported HTTP verbs: GET, POST, PUT, PATCH, DELETE.

---

## Repository Components

The `dpn-rest-federator-gateway` repository is a Maven multi-module build (`mvn clean install` from the root builds everything, in dependency order) containing four distinct pieces. Only the first two are part of the actual DPN data path — the other two are an illustrative reference implementation, useful for testing a deployment end to end but not required by it.

| Module (path in repo) | Artifact / release | Role |
|---|---|---|
| `server/` — `rest-federator-server` | Deployed container (`dpn-rest-federator`) | **The gateway itself** — the generic authorising reverse proxy described in [Overview](#overview). This is the only server-side piece a producer runs. |
| `client/` — `rest-federator-client` | Importable library jar | The **consumer's** integration point — a participant imports this into their own application (it is never deployed as its own container) and gets mTLS, JWT, OCSP, Management Node bootstrap, and certificate hot-reload handled for it. See [Integrating a Consumer](#integrating-a-consumer). |
| `demo/demo-runner-server/` — `demo-runner-server` | Deployed container, its own Helm chart (`dpn-demo-runner-server`) | **Example only — illustrative, not production.** A standalone Spring Boot backend implementing a subset of the MHHS FMAR specification (`GET/POST /api/v1/fmar/...`), sitting *behind* the gateway as its internal backend. Data is held in memory, not persisted. Terminates HTTPS with the same Vault-issued certificate the gateway uses (server-only TLS) and requires the shared backend API key on every call. |
| `demo/demo-runner-client/` — `demo-runner-client` | One-shot Kubernetes Job, its own Helm chart (`dpn-demo-runner-client`) | **Example only.** A plain Java console application (no Spring) that imports `rest-federator-client` and drives a scripted call sequence against `demo-runner-server` *through* the gateway — register an asset, look it up, attempt a duplicate registration (expects `409`), and call a path deliberately outside the product's allowed-path configuration (expects `403`) — to demonstrate the gateway's authorisation working end to end. |

`server` and `client` are the two sides of a federated exchange — the gateway is the sole authority on authorisation (consumer + method/path, from producer config); the client library only handles the plumbing and lets the integrator drive the calls. `demo-runner-server`/`demo-runner-client` are a worked example of exactly that shape, useful for validating a new environment's deployment without needing a second real organisation to test against.

### Running the reference demo

Run via its own workflow, independent of the gateway's own CD workflow:

```text
<dpn-rest-federator-gateway repo>/
└── .github/
    └── workflows/
        └── dpn-gha-demo-runner-cd.yaml
```

Triggered via **Actions → DPN CD - Demo Runner → Run workflow**, with inputs `environment` (`dev`/`test`), `cluster` (`dpn01`/`dpn02`) and `cloud` (`azure`/`aws`/`gcp`, default `azure` — select `azure` explicitly to match the rest of this component's deployment).

The workflow runs two independent jobs — **deploy-server** (a normal Deployment + Service) and **run-client** (a one-shot Job; since a Job's pod spec is immutable, every run creates a *new* Job object suffixed with the GitHub Actions run ID, rather than re-triggering an existing one).

| Parameter | Description |
|-----------|-------------|
| `environment` / `cluster` / `cloud` | As with the gateway's own CD workflow |
| `imageTag` | Tag of the demo-runner images to deploy (a separate build from the gateway's own) |
| `serverImageRepository` / `clientImageRepository` | Optional — override the image path after `ghcr.io/energy-dsi/` for the server/client images; leave blank to use the defaults (`dpn-demo-runner-server` / `dpn-demo-runner-client`) |
| `deployServer` / `runClient` | Booleans — run either job independently, e.g. `runClient: true` with `deployServer: false` to re-run just the client against an already-deployed server |
| `mpan`, `postcode`, `assetId`, `fspId` | Demo run parameters passed into the client Job's environment — the specific asset to register/look up on each run |

`organisationName`/`productName` (which organisations/products the client targets) are **not** workflow inputs — they're set in the `dpn-demo-runner-client` chart's own values file per environment (blank targets every subscribed product). Completed Jobs are kept for `ttlSecondsAfterFinished` (1h default) so their output can be read afterward:

```bash
kubectl logs job/dpn-demo-runner-client-1-<run-id> -n <namespace>
```

---

## REST Endpoint Behaviour and Release Scope

Unlike the gRPC Federator's static topic wiring, a REST product's endpoint shape is **not a Helm value** — it is fetched at runtime from the Management Node as part of that product's configuration (a `topic` array of `{request_type, request_path}` entries) and enforced by the gateway on every request: is the caller a registered consumer of this product → is its certificate still valid (OCSP) → does the requested method/path match one of the product's allowed entries. Any failed check returns `403`, and an unparseable or empty allowed-path configuration denies everything by default (fail closed).

This release delivers **endpoint registration, method-listing, GET/POST proxying, and consumer authorisation** (deny-if-unauthorised) end to end. The following are **explicitly out of scope for this release** and deferred to PI5, per functional-requirement review:

| Not yet delivered | Why |
|---|---|
| Payload/template alignment validation | The gateway is a generic byte-for-byte proxy — it does not inspect or reshape the payload against a Data Product's template. Requires a dedicated schema-validation service, planned for PI5 |
| Filtering / slicing and documented query parameters | No query-parameter handling exists beyond passthrough to the backend |
| REST metadata describing endpoint capabilities | Not generated by the gateway; would be part of the same PI5 schema-validation work |
| Audit logging of access attempts | Planned for a follow-up sprint via the OpenSearch/HTTPS observability work — not present in this release |

> **One-time connection reuse.** The `rest-federator-client` library builds one mTLS-enabled HTTP client per subscribed product when it starts up, and reuses that same client for the life of the process — it is rebuilt only on certificate rotation (via a file watcher), never per request. There is no separate "sharing agreement" record: a consumer's authorisation to connect is enforced by its membership in that product's consumer list, which the gateway fetches dynamically from the Management Node — this list **is** the technical sharing agreement check for REST.

> **Automatic pickup of new REST products.** The gateway re-fetches its producer/consumer configuration from the Management Node on a short TTL (`restFederatorServer.managementNode.cacheTtlSeconds`, default 60s — see [Step3a](#step3a-configure-the-gateway) and the Azure values files) rather than only at start-up — so a newly-published REST product becomes reachable over an already-established connection with no gateway reconfiguration or restart.

---

## Step1: Meet the Prerequisites

| # | Prerequisite | Notes |
|---|--------------|-------|
| 1 | **DPN Vault deployed, initialised, and loaded** | Supplies the certificate material and keystore/truststore passwords under `pki-client/node-net/client/*`. See [Configure DPN Vault Service](01-configure-dpn-vault-service.md) |
| 2 | **Certificate Manager deployed**, with this gateway's endpoint included in the certificate's SANs | e.g. `producer-rest01.<dpn>...` alongside the gRPC Federator's `producer.<dpn>...`/`consumer.<dpn>...` — see [Configure DPN Certificate Manager, Step3a](04-configure-dpn-certificate-manager.md#step3a-set-up-helm-values) |
| 3 | **`cert-manager-truststore` and `tls-auth-secret` Kubernetes secrets present** | `cert-manager-truststore` is created by the `dpn-gha-vault-tls-bootstrap-cd.yaml` workflow (`dpn-federator-certificate-manager` repository) and trusts Vault's HTTPS endpoint; the gateway pod also reads `VAULT_TRUSTSTORE_PASSWORD` from `tls-auth-secret`/`TRUSTSTORE_PASSWORD` |
| 4 | **Vault authentication configured — AppRole** | The Azure values files set `restFederatorServer.vault.authMethod: approle` — see prerequisite #13 and [Configure DPN Vault Service, Step 3E](01-configure-dpn-vault-service.md#step-3e-configure-approle-authentication) |
| 5 | **DPN Authentication Service (Keycloak) reachable** | Inbound JWTs are validated against its JWKS endpoint. See [Configure DPN Authentication Service](02-configure-dpn-authentication-service.md) |
| 6 | **AKS cluster** | `AKS_CLUSTER` / `RESOURCE_GROUP` in the config JSON |
| 7 | **OAuth2 client ID + Management Node URL + IDP URLs** | Received from DSM during onboarding, same as the gRPC Federator |
| 8 | **A backend to proxy to** | The gateway forwards authorised requests verbatim to `backend.baseUrl` — this is the organisation's own service, not provided by this chart |
| 9 | **Backend API key created** | In **Azure Key Vault** at `BACKEND-API-KEY` (or via a Kubernetes `Secret` — see [Step2](#step2-configure-secrets)) |
| 10 | **Container image tag available** | Supplied to the CD workflow as `imageTag` |
| 11 | **Config JSON and values file populated for the `<environment>-<cluster>` combination** | See [Step3](#step3-environment-configuration) and [Step4](#step4-configure-deployment-parameters) |
| 12 | **Vault AppRole configured for this component** | Run the **`DPN CD - REST Federator Role ID Creation (AWS Vault AppRole Setup)`** workflow (`dpn-gha-rest-federator-role-id-creation.yaml`) with `cloud: azure` once per environment/cluster **before** the first deploy — despite its name it supports Azure too. See [Step3b](#step3b-configure-vault-authentication) |

---

## Step2: Configure Secrets

Only the backend API key (and the Vault AppRole `secret-id`) is provisioned outside the chart on Azure — the certificate material itself is sourced the same way as the gRPC Federator Gateway.

| Secret | Mechanism | Purpose |
|--------|-----------|---------|
| Backend API key | Kubernetes `Secret` (`restFederatorServer.backend.apiKeySecret`, `dpn-backend-api-key`/`apiKey` in the Azure values files) created out of band, or synced via the CSI driver from **Azure Key Vault** (`BACKEND-API-KEY`) when `keyvault.enabled: true` (the Azure values files ship with `keyvault.enabled: false`) | Authenticates the gateway to the internal backend (`X-Backend-Api-Key` header) |
| Vault credentials | **AppRole** — the `DPN CD - REST Federator Role ID Creation (AWS Vault AppRole Setup)` workflow publishes the `secret-id` to Key Vault as `VAULT-APPROLE-SECRET-ID-REST-FEDERATOR` and prints the `role-id`, which is copied into the values file. The pod reads the `secret-id` from the Kubernetes Secret named by `restFederatorServer.vault.appRole.secretIdSecretName`/`secretIdSecretKey` (chart default `certificate-manager-secrets`/`VAULT_APPROLE_SECRET_ID`, not overridden in the Azure values files) — see [Step3b](#step3b-configure-vault-authentication) | Reads certificate material and keystore/truststore passwords from Vault |
| Vault truststore password | Read by the CD workflow from Key Vault (`TRUSTSTORE-PASSWORD`, the actively-rotated object written by the Certificate Manager's TLS workflow) and passed to the chart via `--set restFederatorServer.vault.truststorePassword` | Lets the gateway's outbound HTTPS client to Vault validate Vault's certificate |

---

## Step3: Environment Configuration

Set the parameters below in your environment/cluster's values file.

```text
dpn-rest-federator-gateway/
├── charts/
│     ├── dpn-rest-federator/
│     │     ├── values.yaml                                <- Reference file; do not edit directly
│     │     └── values/azure/<environment>-<cluster>.yaml <- Your environment + cluster overrides
│     └── dpn-redis/
│           ├── values.yaml
│           └── values/azure/<environment>-<cluster>.yaml <- Redis cache overrides (deploy-redis job)
└── scripts/
      └── vault/
            ├── rest-federator-policy.hcl
            └── setup-approle.sh                          <- Used by the Role ID Creation workflow
```

> Each chart has a `values/azure/<environment>-<cluster>.yaml` file for your environment and cluster. Before the first run, set the values that must be confirmed: Key Vault settings, AppRole role-id and IDP URLs.

### Step3a: Configure the Gateway

| Parameter | Purpose | Example (placeholder) |
|-----------|---------|-----------------------|
| `restFederatorServer.tls.enabled` | Whether this listener terminates HTTPS itself | `true` |
| `restFederatorServer.mtls.enabled` | Require inbound connections to present a client certificate | `true` - **Note** - Set this value to `false` when the mTLS is negotiated over Edge proxy or at layer 7 load balancer |
| `restFederatorServer.backend.baseUrl` | Internal backend the gateway proxies authorised requests to | `https://<backend-service>:8080` |
| `restFederatorServer.producerId` | This producer's identifier, as registered with the Management Node | `<producer-id>` |
| `restFederatorServer.managementNode.baseUrl` | DSI DSM Management Node URL | `https://management.dsm01.dsiXXX.neso.energy` |
| `restFederatorServer.idp.jwksUrl/tokenUrl` | Identity Provider endpoints (as the gRPC Federator) | `https://auth-mtls.dsm01.dsiXXX.neso.energy/...` |
| `restFederatorServer.idp.clientId` | Identity Provider client ID | `<Your Client ID>` |
| `restFederatorServer.redis.host` / `port` | Points at the Service of the separate `dpn-redis` release (its `redisCache.name`) | `dpn-rest-federator-redis-1.<namespace>.svc.cluster.local` / `6379` |

### Step3b: Configure Vault Authentication

The REST Federator Gateway has its **own** AppRole automation, via `scripts/vault/{rest-federator-policy.hcl,setup-approle.sh}` and the `DPN CD - REST Federator Role ID Creation (AWS Vault AppRole Setup)` GitHub Actions workflow (`.github/workflows/dpn-gha-rest-federator-role-id-creation.yaml`), both in the `dpn-rest-federator-gateway` repository. Despite the "AWS" in its display name, the workflow supports `cloud: azure` (Key Vault backend). All four Azure values files set `authMethod: approle`.

| Parameter | Purpose | Example (placeholder) |
|-----------|---------|-----------------------|
| `restFederatorServer.vault.authMethod` | `token` or `approle`; the Azure values files use `approle`. With `token`, the pod reads `VAULT_TOKEN` from `certificate-manager-secrets` | `approle` |
| `restFederatorServer.vault.appRole.roleId` | Non-sensitive role-id. On Azure the CD workflow does **not** fetch it — copy the value printed in the Role ID Creation workflow's run summary into the values file | `<role-id>` |
| `restFederatorServer.vault.appRole.mountPath` | Vault mount path the `approle` auth method is enabled at | `approle` |
| `restFederatorServer.vault.appRole.useSecretIdRef` | Source the AppRole `secret-id` from a Kubernetes Secret rather than a plaintext value | `true` |
| `restFederatorServer.vault.appRole.secretIdSecretName` / `secretIdSecretKey` | Kubernetes Secret and key holding the `secret-id`. Not overridden in the Azure values files, so the chart default applies | `certificate-manager-secrets` / `VAULT_APPROLE_SECRET_ID` |
| `restFederatorServer.vault.tlsBasePath` | KV v2 path holding the certificate material | `node-net/client` |
| `restFederatorServer.vault.tlsKeystoreAlias` | Alias used for the in-memory keystore entry | `federator` |

#### One-time AppRole setup (Azure, before first deploy)

Run **Actions → DPN CD - REST Federator Role ID Creation (AWS Vault AppRole Setup) → Run workflow** (`.github/workflows/dpn-gha-rest-federator-role-id-creation.yaml`) with `cloud: azure`, once per `<environment>-<cluster>` combination, **after** Vault is deployed and initialised and **before** the first `dpn-gha-rest-federator-cd.yaml` run. In one run it:

1. Resolves the Vault pod (`app=dpn-vault-https`) in the config JSON's `NAMESPACE`, copies `setup-approle.sh` and `rest-federator-policy.hcl` into it, and runs the script there (using the admin token read from Key Vault `VAULT-TOKEN`) to enable the `approle` auth method, write the `rest-federator-policy`, and create/update the `rest-federator` AppRole role (`token_ttl=1h`, `token_max_ttl=4h`, non-expiring `secret_id`).
2. Publishes the generated **`secret-id`** to Key Vault (`KEY_VAULT_NAME`) as `VAULT-APPROLE-SECRET-ID-REST-FEDERATOR`, stamped with a +355-day expiry to satisfy the Key Vault maximum-validity governance policy.
3. Prints the **`role-id`** in the run summary — set it as `restFederatorServer.vault.appRole.roleId` in `charts/dpn-rest-federator/values/azure/<environment>-<cluster>.yaml`, then redeploy.

`workflow_dispatch` inputs: `environment` (`dev`/`test`, default `test`), `cluster` (`dpn01`/`dpn02`, default `dpn01`), `cloud` (default `aws` — select `azure`). The temporary script/policy files are removed from the Vault pod at the end of every run. Re-run the workflow before the Key Vault copy expires to rotate the `secret-id`, then redeploy.

> **Prerequisites:** Vault deployed and unsealed; the admin/root token available in Azure Key Vault as `VAULT-TOKEN`; KV v2 enabled at `pki-client`.

### Step3c: Configure Autoscaling

| Parameter | Purpose | Example (placeholder) |
|-----------|---------|-----------------------|
| `hpa.enabled` | Horizontal Pod Autoscaler for the gateway — **on by default**, not opt-in | `true` |
| `hpa.minReplicas` / `hpa.maxReplicas` | Scaling bounds | `1` / `3` |
| `hpa.scaleUp.cpuUtilization` / `.memoryUtilization` | Target average utilisation (%) that triggers scale-up | `80` / `80` |
| `hpa.scaleUpBehavior.stabilizationWindowSeconds` / `hpa.scaleDown.stabilizationWindowSeconds` | How long a scale-up/scale-down decision must hold before acting | `60` / `300` |

No per-environment values file currently overrides these — every environment inherits the chart defaults above. Unlike the Vault/Key Vault wiring in [Step3b](#step3b-configure-vault-authentication) and [Step3d](#step3d-configure-azure-serviceaccount-workload-identity), the HPA template and its defaults are identical on the AWS path — see [Configure DPN REST Federator Gateway (AWS), Step3c](../../aws-gha-beta/02-configuration/06-configure-dpn-rest-federator-gateway.md#step3c-configure-autoscaling).

### Step3e: Configure OTel Collector Security

| Parameter | Purpose | Example (placeholder) |
|-----------|---------|-----------------------|
| `restFederatorServer.otel.tls.enabled` | HTTPS for OTLP export to the Collector. Reuses the mounted vault truststore, so no new secret is needed. | `true` |
| `restFederatorServer.otel.oauth2.enabled` | Send an `Authorization: Bearer` token with OTLP export, using the `redisIdp` Keycloak client (`dpn-service-client`). | `true` |

Enable both together where the Collector enforces HTTPS and Bearer auth.

### Step3f: Configure Redis Security

`dpn-redis` is TLS-only (plaintext disabled) and uses the shared `dpn-tls` certificate. There is no Redis username/password; access is gated by a Keycloak session.

| Parameter | Purpose | Example (placeholder) |
|-----------|---------|-----------------------|
| `restFederatorServer.redis.host` / `port` | Service of the `dpn-redis` release | `dpn-rest-federator-redis-1.<namespace>.svc.cluster.local` / `6379` |
| `restFederatorServer.redis.tlsEnabled` | Always `true`. `dpn-redis` is TLS-only | `true` |
| `restFederatorServer.keycloakAuthEnabled` | Gate Redis access with a Keycloak session. `true` in every real environment | `true` |
| `restFederatorServer.redisIdp.tokenUrl` | Keycloak token endpoint. Set per environment | `https://dpn-keycloak.<namespace>.svc.cluster.local:8443/realms/dpn-realm/protocol/openid-connect/token` |
| `restFederatorServer.redisIdp.clientId` | Keycloak client used for Redis and OTLP authentication | `dpn-service-client` |
| `restFederatorServer.redisIdp.clientSecretEnabled` | Read the client secret from `dpn-keycloak-secrets` (`KC_SERVICE_CLIENT_SECRET`) | `true` |

> The `dpn-keycloak-secrets` Secret must exist in the namespace before deploy.

---

## Step4: Configure Deployment Parameters

Deployed with the **`DPN CD - REST Federator Gateway`** GitHub Actions workflow (`dpn-gha-rest-federator-cd.yaml`) in the `dpn-rest-federator-gateway` repository:

```text
dpn-rest-federator-gateway/
└── .github/
    ├── workflows/
    │   ├── dpn-gha-rest-federator-cd.yaml
    │   ├── dpn-gha-rest-federator-role-id-creation.yaml
    │   ├── dpn-gha-demo-runner-cd.yaml
    │   ├── dpn-gha-rest-federator-rollback.yaml    <- DPN Rollback - REST Federator Gateway
    │   └── dpn-gha-rest-federator-uninstall.yaml   <- DPN Uninstall - REST Federator Gateway
    ├── actions/
    │   └── cloud-login/action.yml      <- Shared cloud login (Azure OIDC) + AKS kubeconfig step
    └── config/
        └── azure/<environment>-<cluster>.json
```

`workflow_dispatch` inputs:

| Input | Description |
|-----------|-------------|
| `environment` | `dev` / `test` (default `dev`) |
| `cluster` | The target DPN cluster — `dpn01` or `dpn02` (default `dpn01`) |
| `cloud` | Target cloud provider — `azure`, `aws`, or `gcp` (default `aws`, so select `azure`; gcp not yet supported — config pending). Resolves `.github/config/<cloud>/<environment>-<cluster>.json` |
| `imageTag` | Tag of the REST Federator Server image to deploy (required) |
| `imageRepository` | Optional. Image path after `ghcr.io/energy-dsi/` (e.g. `dpn-rest-federator-server`) — leave blank to use `ghcr.io/energy-dsi/dpn-rest-federator-server`|

The **deploy-redis** job runs `helm lint` and a `--dry-run` before `helm upgrade --install dpn-redis`, then waits for the Redis Deployment (named by `redisCache.name`) to roll out. The **deploy-rest-federator** job likewise runs **Helm Lint + Dry Run** before **Helm Deploy**, overriding `restFederatorServer.image.repository`/`image.tag` from the inputs.

---

## Integrating a Consumer

A consumer does not deploy a component from this chart — it imports the `rest-federator-client` library into its own application:

```xml
<dependency>
  <groupId>org.dsi.dpn</groupId>
  <artifactId>rest-federator-client</artifactId>
  <version>1.0.0</version>
</dependency>
```

The client is configured via a `client.properties` file (pointed to by the `FEDERATOR_CLIENT_PROPERTIES` environment variable) naming a shared `common-configuration.properties` — the same properties file shape the gRPC Federator client uses, supplying the Management Node URL, Identity Provider settings, and either keystore/truststore file paths or `vault.*` keys to source mTLS material from Vault instead.

Once initialised, the client bootstraps a registration per subscribed product and exposes it by `ProductKey(organisation, productName)`:

```java
PropertyUtil.init(new File(System.getenv()
        .getOrDefault("FEDERATOR_CLIENT_PROPERTIES", "client.properties")));

RestClient client = new RestClient();   // bootstraps from getConsumerConfig

ProductKey orgB = new ProductKey("Org B", "Data Product X");
String body = client.get(orgB, "/api/v1/things?id=42", Map.of());
```

See the `dpn-rest-federator-gateway` repository's `demo/demo-runner-client` for a complete worked example, including the different result behaviour with both success and failure examples

---

## Review Notes

| Review Date | Last Reviewed By | Status | Semver Version (Major.Minor.Patch) |
|-------------|------------------|--------|----------|
| Oct-2026 | DSI Assurance   | Final  | V1.0.0 |
