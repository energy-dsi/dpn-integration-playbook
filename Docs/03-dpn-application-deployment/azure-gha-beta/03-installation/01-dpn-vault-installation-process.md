Release : 2.1.0 - Oct 2026

# DPN Vault Service Installation Process

This document covers the installation of the **DPN HashiCorp Vault service** into a single target environment on Azure Kubernetes Service (AKS).

**Full instructions live in the configuration guide.** The end-to-end Vault flow — prerequisites, the values/config to populate, the deployment pipelines, post-deployment auto-unseal, and verification — is documented in one place:

**[Configure DPN Vault Service](../02-configuration/01-configure-dpn-vault-service.md)**
This installation page is a quick-reference summary that points to that guide.

---

## Table of Contents

- [Certificate Bootstrapping and Edge Certificates](#certificate-bootstrapping-and-edge-certificates)
  - [Bootstrapping the Federator Certificate](#bootstrapping-the-federator-certificate)
  - [Edge Certificate (Server Sign Certificate)](#edge-certificate-server-sign-certificate)
- [Containerized Deployment Using DSI Provided Container Images](#containerized-deployment-using-dsi-provided-container-images)
  - [Configure GHCR Image Access](#configure-ghcr-image-access)
  - [Verify Image Pull Capability](#verify-image-pull-capability)
  - [Execute CD Pipeline](#execute-cd-pipeline)
  - [Verify CD Pipeline](#verify-cd-pipeline)
- [Review Notes](#review-notes)

---

## Certificate Bootstrapping and Edge Certificates

Every DPN node's certificate is generated and signed from the DSI portal's Certificate Management page, see the [DSI Certificate Management UI Guide](../../../05-dpn-user-interfaces/10-dsi-certificate-management-ui-operations.md) for the full walkthrough. This section places the two certificate paths in the context of the Vault installation.

### Bootstrapping the Federator Certificate

1. Download `certs/bootstrap.csr` from the `dpn-gha-tls-cd.yaml` workflow's artifact (see [Configure DPN Vault Service, Step 3A](../02-configuration/01-configure-dpn-vault-service.md#step-3a-configure-bootstrap-vault-tls-dpn-gha-vault-tls-bootstrap-cdyaml)) — do **not** generate a new key pair/CSR by hand; this file is already generated for you and must be the one you submit.
2. Request a **Federator bootstrap certificate** (portal `Type: BOOTSTRAP`, short-lived) from the DSI portal's Certificate Management page, submitting that CSR — see [DSI Certificate Management UI Guide, Step 6](../../../05-dpn-user-interfaces/10-dsi-certificate-management-ui-operations.md#3-walkthrough-issuing-a-certificate).
3. Set the signed bundle — the same `bootstrap.key` from that artifact, plus the `certificate.pem`/`ca-chain.pem` DSM returns — as the `BOOTSTRAP_KEY` / `CERTIFICATE_PEM` / `CA_CHAIN_PEM` GitHub Actions secrets and run the bundle-load workflow — see [Configure DPN Vault Service, Step 3C](../02-configuration/01-configure-dpn-vault-service.md#step-3c-configure-certificate-bundle-dpn-gha-vault-load-bundle-cdyaml).

Once installed, the Certificate Manager renews this certificate automatically — no manual re-bootstrap is required afterwards.

### Edge Certificate (Server Sign Certificate)

For organisations that front their DPN deployment with an edge proxy (e.g. Cloudflare) instead of exposing the Federator directly:

1. Generate a **server sign certificate** CSR on the edge component, requested with a **60-day TTL** longer than the Federator bootstrap certificate's short-lived default, since this certificate fronts the edge listener rather than bootstrapping the Federator.
2. Request an **Edge component certificate** from the DSI portal's Certificate Management page — see [DSI Certificate Management UI Guide, Step 6](../../../05-dpn-user-interfaces/10-dsi-certificate-management-ui-operations.md#3-walkthrough-issuing-a-certificate).
3. Install the signed bundle at the edge component.

Unlike the Federator bootstrap certificate, the edge certificate is **not** renewed automatically — it must be manually reinstated at the edge on every renewal.

---

## Containerized Deployment Using DSI Provided Container Images

This section covers deployment using **custom and 3rd party open source container images** published by DSI to `ghcr.io/energy-dsi`. Organisations using this approach pull DSI-provided images directly rather than building from source via CI pipelines.

The DPN Hashicorp Vault service 3rd party platform images are found in GHCR with following names

| Purpose | GHCR Path |
|---|---|
| Vault | `ghcr.io/energy-dsi/vault:<latest or DSI provided stable version>` |

---

### Configure GHCR Image Access

All custom and third-party images are pulled from `ghcr.io/energy-dsi`.

Even though the `energy-dsi` GHCR packages are **public**, GitHub Container Registry still requires authentication (a GitHub username and Personal Access Token) to pull images reliably. Unauthenticated pulls are subject to strict rate limits and may fail in automated environments.

Create a GitHub Personal Access Token with `read:packages` scope. Once the token is available, create a kubernetes secret from the same.This secret will be used during the image pull.

```bash
kubectl create secret docker-registry ghcr-pull-secret \
     --docker-server=ghcr.io \
     --docker-username=<github-username-or-bot-account> \
     --docker-password=<GitHub PAT with read:packages scope> \
     -n <namespace>
```

---

### Verify Image Pull Capability

Confirm the cluster nodes have outbound HTTPS access to `ghcr.io`, then test a pull:

```bash
kubectl run ghcr-pull-test --rm -it \
  --image=ghcr.io/energy-dsi/vault:<version> \
  --namespace=<namespace> \
  --command -- echo "Image pull successful"
```

---

### Execute CD Pipeline

Trigger the `dpn-gha-vault-https-cd.yaml` GitHub Actions workflow from the `dpn-federator-certificate-manager` repository. It's already pointing at the GHCR repository by default and fetches the image tag you specify — no separate GHCR-specific workflow variant exists. It deploys the `vault-https` chart from `charts/vault-https` (release `vault-https`) with the values file `charts/vault-https/values/azure/<environment>-<cluster>.yaml`.

```text
dpn-federator-certificate-manager/
└── .github/
    └── workflows/
        └── dpn-gha-vault-https-cd.yaml
```

Go to **Actions → DPN CD - Vault HTTPS → Run workflow** and supply:

| Input | Value |
|-----------|-------|
| `environment` | `dev` / `test` |
| `cluster` | `dpn01` / `dpn02` (DSI provides two dpn configurations per environment. Organisations may keep only one such as dpn01 to run a single DPN cluster) |
| `cloud` | `azure` |
| `vaultImageTag` | Release version or image tag to pull from GHCR — default `1.16` |
| `vaultImageRepository` | Optional — overrides `image.repository` for this run only (path after the config JSON `IMAGE_REGISTRY` (`ghcr.io/energy-dsi`) + `/`, e.g. `vault`) — leave blank to use the environment's configured repository |
| `runVaultInit` | Enable KV v2 + audit logging — default `true`, safe to re-run |
| `storeRootTokenInSecretsBackend` | `true` on the first deploy, so the bundle-load workflow can read the root token |

> **Prerequisite:** Azure Key Vault auto-unseal must already be configured — see [Configure DPN Vault Service, Step 1](../02-configuration/01-configure-dpn-vault-service.md#step-1-prerequisites-before-vault-can-be-deployed) — otherwise this workflow's Vault Init step will fail against a sealed Vault.

Run the workflow to perform deployment.

---

### Verify CD Pipeline

After deployment, confirm the following components are running and validate end-to-end connectivity using the container logs. Alternatively, check the logs from DPN health monitoring dashboard. The dashboard starts filling after some time once the heartbit signal flow begin. 

```bash
kubectl get pods -n <namespace> # check for dpn-vault-https-XXXXXX
kubectl logs -f dpn-vault-https-XXXXXXXXX
```
The kubectl logs should not showcase any [error] message if the deployment is successful. 

---

## Review Notes

| Review Date | Last Reviewed By | Status | Version |
|-------------|------------------|--------|---------|
| Oct-2026 | DSI Assurance   | Final  | V1.0.0 |
| Dec-2026 | DSI Assurance   | Final  | V1.1.1 |
