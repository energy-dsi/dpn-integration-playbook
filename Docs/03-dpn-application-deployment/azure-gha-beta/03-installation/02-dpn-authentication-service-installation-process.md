Release : 2.1.0 - Oct 2026

# DPN Authentication Service Installation Process

This document covers the installation of the **DPN Authentication Service** — the platform's OAuth2/OIDC identity provider, **Keycloak** — into a single target environment and DPN cluster on Azure Kubernetes Service (AKS).

**Full instructions live in the configuration guide.** The end-to-end Authentication Service flow — overview, prerequisites, the secrets/TLS/values to populate, deployment, realm configuration and post-deployment verification — is documented in one place:

**[Configure DPN Authentication Service](../02-configuration/02-configure-dpn-authentication-service.md)**

This installation page is a quick-reference summary that points to that guide.

**Deploy this before components that authenticate against it.** The Federator Gateway's Kafka brokers (`kafka.authMode: sasl_ssl`) and the DPN observability UIs (kafka-ui, OpenSearch Dashboards, Jaeger, Perses, Portal, and the Federator Gateway's Job Runner dashboards) authenticate against the realm this service creates. Deploy the Authentication Service first.

---

## Table of Contents

- [Overview](#overview)
- [Step1: Verify Prerequisites](#step1-verify-prerequisites)
- [Step2: Execute CD Workflow](#step2-execute-cd-workflow)
  - [Step2a. Configure GHCR Image Access](#step2a-configure-ghcr-image-access)
  - [Step2b. Execute CD Workflow](#step2b-execute-cd-workflow)
  - [Step2c. Verify CD Workflow](#step2c-verify-cd-workflow)
- [Step3: Post-Deployment Realm and Client Configuration](#step3-post-deployment-realm-and-client-configuration)
- [Step4: Troubleshooting](#step4-troubleshooting)
  - [Secrets Preflight Failure](#secrets-preflight-failure)
  - [KC_HTTPS_KEY_ALIAS Not Found](#kc_https_key_alias-not-found)
  - [Certificate SAN Does Not Cover KC_HOSTNAME](#certificate-san-does-not-cover-kc_hostname)
  - [Internal Load Balancer Is Not Actually Internal](#internal-load-balancer-is-not-actually-internal)
  - [Downstream Login/Logout Failures After Deploy](#downstream-loginlogout-failures-after-deploy)
  - [Rollout Status Check Fails Against the Wrong Resource Kind](#rollout-status-check-fails-against-the-wrong-resource-kind)
- [Review Notes](#review-notes)

---

## Overview

Keycloak is deployed with the `dpn-gha-keycloak-cd.yaml` GitHub Actions workflow (display name **DPN CD - Keycloak**), into `ns-dpn-01` over **standard HTTPS/TLS 1.2+**. It is reachable only inside DPN cluster and through an internal Azure Load Balancer only. Keycloak itself runs as a **StatefulSet** (one PersistentVolumeClaim per replica) and its bundled with its own PostgreSQL instance.

Unlike the source-built DPN components, this service does **not** build a custom image via a CI pipeline — it deploys stock upstream images (`keycloak/keycloak` and `postgres`), pulled via GHCR by default, so there is no separate CI stage to configure.

The workflow, its config and the Keycloak Helm chart all live in `dpn-authentication-service`:

```text
dpn-authentication-service/
├── .github/
│   ├── workflows/
│   │   ├── dpn-gha-keycloak-cd.yaml
│   │   ├── dpn-gha-keycloak-rollback.yaml
│   │   └── dpn-gha-keycloak-uninstall.yaml
│   ├── actions/
│   │   └── cloud-login/action.yml
│   └── config/
│       └── azure/<environment>-<cluster>.json
└── charts/
    └── keycloak/
        └── values/azure/<environment>-<cluster>.yaml
```

---

## Step1: Verify Prerequisites

Confirm the prerequisites before starting — see [Configure DPN Authentication Service → Step1: Meet the Prerequisites](../02-configuration/02-configure-dpn-authentication-service.md#step1-meet-the-prerequisites).

In summary the following must be in place:

- AKS cluster, and a user-assigned managed identity that can read Azure Key Vault through the Secrets Store CSI driver (`keyvault.clientID` in the values file)
- `dpn-tls` Kubernetes secret present in the target namespace (Java `keystore.jks`/`truststore.jks`, **not** a `kubernetes.io/tls` secret) and the shared `tls-auth-secret` (`KEYSTORE_PASSWORD`/`TRUSTSTORE_PASSWORD`) — both created by **DPN CD - Prerequisite Pipeline (Universal TLS)** (`dpn-gha-prerequisite-pipeline.yaml`) run with `cloud: azure`
- Three secrets populated in Azure Key Vault (`KEY_VAULT_NAME`): `KC-DB-PASSWORD`, `KEYCLOAK-ADMIN-PASSWORD`, `KC-SERVICE-CLIENT-SECRET` (the keystore/truststore passwords now come from `tls-auth-secret`, not the SecretProviderClass)
- `.github/config/azure/<environment>-<cluster>.json` and `charts/keycloak/values/azure/<environment>-<cluster>.yaml` populated (no `cloudProvider` value is needed — the chart is Azure-shaped by default)
- Target namespace created (the workflow does not create it)

**Note:** Organisations must review the CD workflow for the following before relying on it.

- `KC-SERVICE-CLIENT-SECRET` (Key Vault) matches whatever secret value is already configured on the consuming services' side (`dpn-health-monitoring-service`'s oauth2-proxy/kafka-ui) — a mismatch does not fail the pipeline, it fails login for every dependent UI
- The environment parameters point to the correct deployment environment
- Required firewall rules are applied (outbound access to `ghcr.io`, and inbound from consuming namespaces to the internal load balancer)

---

## Step2: Execute CD Workflow

### Step2a. Configure GHCR Image Access

All custom and third-party images are pulled from the registry set as `IMAGE_REGISTRY` in your environment config file (`ghcr.io/energy-dsi`). If that registry is GHCR, note that GitHub Container Registry still requires authentication (a GitHub username and Personal Access Token) to pull images reliably.

Create a GitHub Personal Access Token with `read:packages` scope, then create a Kubernetes secret from it:

```bash
kubectl create secret docker-registry ghcr-pull-secret \
     --docker-server=ghcr.io \
     --docker-username=<github-username-or-bot-account> \
     --docker-password=<GitHub PAT with read:packages scope> \
     -n <namespace>
```

### Step2b. Execute CD Workflow

Go to **Actions → DPN CD - Keycloak → Run workflow**, and supply:

| Input | Value |
|-----------|-------|
| `environment` | `dev` / `test` |
| `cluster` | `dpn01` / `dpn02` |
| `cloud` | `azure` |
| `keycloakImageRepository` | Optional — path after your image registry prefix; blank uses the environment values file's configured repository |
| `keycloakImageTag` | Optional — blank uses the environment values file's configured tag |
| `postgresImageRepository` / `postgresImageTag` | Same, for the bundled PostgreSQL image |

The workflow runs, in order: config load → cloud login → secrets preflight (Key Vault only — see [Step4](#secrets-preflight-failure)) → `helm lint` + dry run → `helm upgrade --install` → rollout status → **automatic realm/client/role configuration** (`configure-keycloak.sh` — see [Step3](#step3-post-deployment-realm-and-client-configuration)) → deployed image digest published as a workflow artifact. There is no approval-gate concept built in — configure a required reviewer on the GitHub Environment (`<environment>-<cluster>`) if you want a manual sign-off before deploy.

---

### Step2c. Verify CD Workflow

```bash
kubectl get pods -n <namespace> -l app=dpn-keycloak
kubectl get pods -n <namespace> -l app=dpn-keycloak-postgres
kubectl get svc  -n <namespace> dpn-keycloak-service-lb
```

Confirm Keycloak itself came up as a StatefulSet (one pod per configured replica, each with its own PVC):

```bash
kubectl get statefulset dpn-keycloak -n <namespace>
kubectl get pvc -n <namespace> -l app.kubernetes.io/name=dpn-keycloak
```

Confirm the internal load balancer has an assigned IP/hostname and is annotated internal:

```bash
kubectl get svc dpn-keycloak-service-lb -n <namespace> \
  -o jsonpath='{.metadata.annotations.service\.beta\.kubernetes\.io/azure-load-balancer-internal}'
```

Tail the logs and confirm there are no startup errors, and that the realm-configuration step completed:

```bash
kubectl logs -n <namespace> -l app=dpn-keycloak --tail=100
```

On success, the workflow's realm-configuration step logs `Keycloak configuration complete: realm <realm>, clients <client> + <ui-client>.`

---

## Step3: Post-Deployment Realm and Client Configuration

The Deploy job runs `charts/keycloak/scripts/configure-keycloak.sh` automatically as its last application step, port-forwarding to the internal Service — no separate manual admin-console step is required:

| Object | Purpose |
|---|---|
| `<realmName>` realm (default `dpn-realm`) | Realm-level settings: `ssoSessionIdleTimeout`, `ssoSessionMaxLifespan`, `rememberMe`, login theme, and event/audit toggles |
| `DPN-Client` (machine-to-machine) | Client-credentials-only client for service-to-service calls; realm roles (`dpnreader`, `dpnadmin`, `dpnoperator`) mapped onto its service account |
| Audit logging | `PUT /admin/realms/<realm>/events/config` — enables every event type reported by `/admin/serverinfo`, with configurable retention |
| `dpn-service-client` (UI client) | Shared OIDC client used by every DPN UI behind `oauth2-proxy` (OpenSearch Dashboards, Jaeger, Perses, Portal) plus the native-OIDC Kafka UI; carries the audience/realm-roles/groups protocol mappers |
| Groups (`dpn-admins`, `dpn-readers`, `dpn-operators`) | Each group carries one realm role, so access can be managed by group membership |

Two things to confirm after every deploy:

- The redirect URIs/web origins on `dpn-service-client` cover every UI that needs to authenticate in this environment, including the Federator Gateway Job Runner dashboards (primary and shared instances 2 and 3) (`KC_UI_HOST_FEDERATOR_CLIENT_1`/`KC_UI_HOST_FEDERATOR_CLIENT_2`/`KC_UI_HOST_FEDERATOR_CLIENT_3`).
- `KC-SERVICE-CLIENT-SECRET` in this environment's Key Vault matches the secret value already configured on the consuming services' side — this is a manual, hand-kept-in-sync value, not sourced from a shared location.

**Login theme.** The realm's login screen uses a custom theme, not stock Keycloak. The theme files live under `charts/keycloak/themes/dpn-portal/login/` (`theme.properties` and a CSS resource), get packaged into a ConfigMap by `templates/theme-configmap.yaml`, and are mounted into the Keycloak pod at `/opt/keycloak/themes/dpn-portal`. `configure-keycloak.sh` applies it to the realm via two more `KC_*` environment variables — same pattern as `KC_UI_HOST_*` above, each with a hardcoded script default and no per-environment override in the CD workflow today:

| Variable | Default | Purpose |
|---|---|---|
| `KC_LOGIN_THEME` | `dpn-portal` | Login theme applied realm-wide (every UI's login screen) |
| `KC_DISPLAY_NAME_HTML` | `<span class="dpn-kc-brand"><strong>DSI DPN Platform</strong></span>` | Realm header markup shown above the login form |

Changing the branding therefore means either editing the theme files/CSS directly, or exporting a different `KC_LOGIN_THEME`/`KC_DISPLAY_NAME_HTML` value in the workflow step.

To roll back or remove this service, use `dpn-gha-keycloak-rollback.yaml` (**DPN Rollback - Keycloak**) or `dpn-gha-keycloak-uninstall.yaml` (**DPN Uninstall - Keycloak**) with `cloud: azure` (both default to `aws`) — see [Rollback Procedures, Part 6](../04-rollback/04-rollback-procedures.md#part-6--dpn-authentication-service-rollback) and [Uninstall and Decommissioning, Part 6](../05-uninstall/05-uninstall-decommissioning.md#part-6--uninstall-dpn-authentication-service).

---

## Step4: Troubleshooting

### Secrets Preflight Failure

On the Azure Key Vault path, the workflow's "Key Vault Secret Preflight" step fails with `[MISSING] <secret> not found in <vault>` if any CSI-mounted secret (`KC-DB-PASSWORD`, `KEYCLOAK-ADMIN-PASSWORD`, `KC-SERVICE-CLIENT-SECRET`) is absent. Create the missing secret in `KEY_VAULT_NAME` (e.g. `kv-dpn-azure-dev-uks-001`) and re-run. A missing `tls-auth-secret` stops the Keycloak pod from starting, because its keystore/truststore password environment variables reference it — re-run `dpn-gha-tls-cd.yaml` and check `kubectl describe pod` for the affected pod.

---

### KC_HTTPS_KEY_ALIAS Not Found

Keycloak aborts at startup if `config.KC_HTTPS_KEY_ALIAS` does not match a real alias inside `dpn-tls`'s `keystore.jks`. Find the correct alias:

```bash
kubectl get secret dpn-tls -n <namespace> \
  -o jsonpath='{.data.keystore\.jks}' | base64 -d > keystore.jks

keytool -list -keystore keystore.jks \
  -storepass "$(kubectl get secret tls-auth-secret -n <namespace> \
    -o jsonpath='{.data.KEYSTORE_PASSWORD}' | base64 -d)"
```

For a keystore generated by `dpn-gha-tls-cd.yaml` the alias is `dpn-server`. Set `config.KC_HTTPS_KEY_ALIAS` in `charts/keycloak/values/azure/<environment>-<cluster>.yaml` to the alias listed, then re-run the CD workflow.

---

### Certificate SAN Does Not Cover KC_HOSTNAME

Keycloak will still start if the certificate behind `KC_HTTPS_KEY_ALIAS` does not carry `config.KC_HOSTNAME` as a SAN, but every issuer URL and redirect URI it advertises will use the mismatched hostname, which browsers/consumers will reject. Set `KC_HOSTNAME` to a name the certificate actually carries, or leave it empty with `KC_HOSTNAME_STRICT: "false"` to derive the hostname from the incoming request instead — see the pinning note in [Configure DPN Authentication Service, Step3](../02-configuration/02-configure-dpn-authentication-service.md#step3-configure-tls) for why leaving it empty can itself leak an internal hostname into a browser redirect.

---

### Internal Load Balancer Is Not Actually Internal

The chart's `templates/keycloak-service.yaml` always renders `service.beta.kubernetes.io/azure-load-balancer-internal: "true"` on `dpn-keycloak-service-lb` (plus `azure-load-balancer-ipv4` when `service.loadBalancer.loadBalancerIP` is set). If the load balancer ends up internet-facing, check that the annotation is actually present on the live Service — for example that it was not removed by a manual edit or a modified chart:

```bash
kubectl get svc dpn-keycloak-service-lb -n <namespace> -o yaml | grep -A5 annotations
```

Restore the annotation by redeploying from the current chart.

---

### Downstream Login/Logout Failures After Deploy

If a specific UI cannot complete login, or logout leaves the SSO session alive with an "Invalid redirect uri" error, check:

- The UI's LoadBalancer hostname/IP actually matches what's configured on `dpn-service-client` (see [Step3](#step3-post-deployment-realm-and-client-configuration)) — a UI deployed after this Keycloak deploy, or one whose internal IP changed, will still be on the script's placeholder default or a stale value until the redirect URIs are updated and Keycloak is redeployed.
- For UIs behind `oauth2-proxy` (OpenSearch Dashboards, Jaeger, Perses, Portal), the bare root hostname (no path) matches the `post.logout.redirect.uris` entry and the `post_logout_redirect_uri` the proxy actually sends.
- `KC-SERVICE-CLIENT-SECRET` in Key Vault matches the secret configured on the consuming service's side.

---

### Rollout Status Check Fails Against the Wrong Resource Kind

Keycloak is a **StatefulSet**, not a Deployment (PostgreSQL remains a Deployment) — the workflow's rollout-status step checks each with its matching `kubectl rollout status <kind>/<name>` call. If you see `Error from server (NotFound): statefulsets.apps "dpn-keycloak" not found` (or the reverse, a `deployments.apps "dpn-keycloak" not found`), the workflow file and the deployed chart version have drifted out of sync — redeploy from the current chart, or confirm the workflow file in use matches the chart's resource kind.

---

### Configure Realm, Client, Roles and Audit Logging Step Fails on First Deploy

This workflow step can fail if it reaches Keycloak before the Service's endpoint has finished propagating. `configure-keycloak.sh` port-forwards to the Keycloak Service and polls `${KC_BASE_URL}/realms/master` for up to 60 seconds before authenticating; if it still fails, check the step's own workflow logs, or re-run the workflow — the script is idempotent, so re-running it is safe.

## Review Notes

| Review Date | Last Reviewed By | Status | Version |
|-------------|-------------------|--------|---------|
| Oct-2026 | DSI Assurance   | Final  | V1.0.0 |
| Dec-2026 | DSI Assurance   | Final  | V1.1.2 |
