# DPN Data Pipeline Installation Process

---

## Table of Contents

- [Overview](#overview)
- [STEP-01: Installation Prerequisites](#step-01-installation-prerequisites)
  - [STEP-01a: Clone and Prepare Source Repositories](#step-01a-clone-and-prepare-source-repositories)
  - [STEP-01b: Prepare Infrastructure and Application Prerequisites](#step-01b-prepare-infrastructure-and-application-prerequisites)
  - [STEP-01c: Identify Pipeline Repository Structure](#step-01c-identify-pipeline-repository-structure)
  - [STEP-01d: Configure Environment Approval Gates](#step-01d-configure-environment-approval-gates)
- [STEP-02: Install DPN Data Pipeline](#step-02-install-dpn-data-pipeline)
  - [STEP-02a: Validate the Built Image](#step-02a-validate-the-built-image)
  - [STEP-02b: Execute Data Pipeline CD Workflow](#step-02b-execute-data-pipeline-cd-workflow)
    - [One-time setup for a new environment: create secrets and restart pods](#one-time-setup-for-a-new-environment-create-secrets-and-restart-pods)
  - [STEP-02c: Validate Data Pipeline CD Workflow](#step-02c-validate-data-pipeline-cd-workflow)
- [STEP-03: Create the First Data Product](#step-03-create-the-first-data-product)
- [STEP-04: Troubleshooting](#step-04-troubleshooting)
- [STEP-05: Containerized Deployment Using DSI Provided Container Images](#step-05-containerized-deployment-using-dsi-provided-container-images)
- [Review Notes](#review-notes)

---

## Overview

This document provides step-by-step instructions for installing and deploying the **DPN Data Pipeline component** using **GitHub Actions** workflows.

The deployment uses the following repository:

- https://github.com/energy-dsi/dpn-data-pipelines.git

The five container images are already built in and pushed to the GitHub Container Registry (GHCR) under `ghcr.io/energy-dsi`:

  | Image | Purpose |
  |-------|---------|
  | `dpn-producer-file-adaptor-generic` | Generic producer image for the file pathway |
  | `dpn-producer-topic-adaptor-generic` | Generic producer image for the topic pathway |
  | `dpn-consumer-file-extractor` | Consumer file extractor |
  | `dpn-consumer-topic-extractor` | Consumer topic extractor |
  | `dpn-self-service` | DPN Self-Service UI |

 
 - **Continuous Deployment (CD)** — deploys into **Azure Kubernetes Service (AKS)** with the **`DPN CD - Self-Service Data Pipelines`** workflow (`dpn-gha-self-service-cd.yaml`, `cloud: azure`), which installs three Helm releases into `ns-dpn-dp-01`:
  - `dpn-consumer-file-extractor` and `dpn-consumer-topic-extractor` — the two fixed consumer pipelines
  - `dpn-self-service` — the DPN Self-Service UI

**Producer data products are not deployed by a workflow.** They are created at runtime from the Self-Service UI, which launches the generic producer image with that product's configuration (see [STEP-03](#step-03-create-the-first-data-product) and the [DPN Data Pipeline UI Operations guide](../../../05-dpn-user-interfaces/11-dpn-data-pipeline-ui-operations.md)). No per-product CI/CD run, folder copy or image build is required.

> **Upgrading from a release before 2.1.0:** data products created before DPN release 2.1.0 (deployed as separate per-product producer/consumer Helm releases) are **not automatically imported** into the Self-Service UI. Each must be recreated (rehosted) manually through the UI after this installation (see [STEP-03](#step-03-create-the-first-data-product)), and the old releases removed afterwards as described in [Uninstall DPN Data Pipeline](../05-uninstall/05-uninstall-decommissioning.md#part-2--uninstall-dpn-data-pipeline).

---

## STEP-01: Installation Prerequisites

The following prerequisites must be completed before beginning the installation process.

### STEP-01a: Clone and Prepare Source Repositories

Clone the official repository from GitHub.

```bash
git clone https://github.com/energy-dsi/dpn-data-pipelines.git
```

Switch to the desired branch.

```bash
git checkout main
```

or

```bash
git checkout release/<version>
```

---

### STEP-01b: Prepare Infrastructure and Application Prerequisites

Ensure the following prerequisites are completed before deployment:

- AKS cluster provisioned and accessible, with the **metrics-server** add-on running (enabled by default on AKS)
- GitHub Actions OIDC federated credential for the Azure subscription configured, as used by every other CD workflow on this path (see [Continuous Deployment (CD)](../02-configuration/00-common-dpn-configuration.md#continuous-deployment-cd)). The workflows read `AZURE_CLIENT_ID` and `AZURE_TENANT_ID` from GitHub repository or Environment secrets
- DPN Streaming Service (Kafka) deployed, with SASL/TLS authentication through DPN Authentication Service (Keycloak). Topics do **not** need to be pre-created; the pipeline creates them (see the [Configuration Guide overview](../02-configuration/07-configure-dpn-data-pipelines.md#overview))
- DPN Health Monitoring Service deployed and the OTEL collector container in a running state
- Storage accounts available for the `file` integration pathway. Blob containers are created by the pipeline — see the [Configuration Guide overview](../02-configuration/07-configure-dpn-data-pipelines.md#overview)
- The data pipeline namespace `ns-dpn-dp-01` created first, as part of the one-time cluster bootstrap in [AKS Namespace Configuration](../02-configuration/00-common-dpn-configuration.md#step23-aks-namespace-configuration). No workflow creates it. The shared secrets created in `ns-dpn-01` (`dpn-tls`, `tls-auth-secret`, `dpn-keycloak-secrets`, `producer-file-dp-secret` and `consumer-file-dp-secret`) must then be copied into `ns-dpn-dp-01` as described in that step. `dpn-gha-tls-cd.yaml` copies `dpn-tls` and `tls-auth-secret` automatically, but only if `ns-dpn-dp-01` already existed when it ran.
- The following Kubernetes secrets created **in the data pipeline namespace** (`ns-dpn-dp-01` by default) before the CD workflow runs. The containers refuse to start without valid values:

  | Secret | Purpose |
  |--------|---------|
  | `dpn-tls` | Kafka truststore (`truststore.jks`), mounted into pods |
  | `tls-auth-secret` | `TRUSTSTORE_PASSWORD` and `KEYSTORE_PASSWORD` |
  | `dpn-keycloak-secrets` | Keycloak client secret (`KC_SERVICE_CLIENT_SECRET`) |
  | `producer-file-dp-secret` | Blob Storage connection strings used by the Self-Service UI and the file producers |
  | `consumer-file-dp-secret` | Blob Storage connection strings for the consumer file extractor |
  | `ghcr-pull-secret` | Pull secret for the private GHCR registry |

  See the [Secrets Table](../02-configuration/07-configure-dpn-data-pipelines.md#step-02-secrets-table) for the contents of each. On the first deployment into a new environment, restart the pods once the secrets exist; see [One-time setup for a new environment](#one-time-setup-for-a-new-environment-create-secrets-and-restart-pods).
- Keycloak client `dpn-service-client` configured for the Self-Service UI login: **Standard flow** enabled, and the UI's `<externalUrl>/oauth2/callback` registered as a valid redirect URI. The realm roles `dpnadmin`, `dpnoperator` and `dpnreader` assigned to the people who will use the UI.
- Network and firewall rules applied as described in [Network and Ports Configuration](../02-configuration/00-common-dpn-configuration.md#step5-network-and-ports-configuration), including outbound access to `ghcr.io`
- Software prerequisites (GitHub Actions access, GHCR access)

[Refer to the **Prerequisites** and **Configuration** documentation for details](../01-prerequisites/01-dpn-prerequisites.md)

**Note:** Organisations must review the CI/CD workflow code for the following.

- This deployment does not use CI: the container images are built and published by DSI, so there are no build, test or image-push steps to run
- The container image is appropriate and referred from the GHCR repository unless the organisation plans to use a separate image repository of its own
- There should not be any placeholder values left in `.github/config/azure/<environment>-<cluster>.json` (for example `dev-dpn01.json`). The DSI package provides these to ensure configuration is modified by Organisations.
- The DSM endpoints are correctly pointing to the respective environment
- Required Firewall rules are applied
- Both CI and CD are verified for the above prerequisites before execution

---

### STEP-01c: Identify Pipeline Repository Structure

All CD workflows, their per-cloud configuration and the charts they deploy live in the `dpn-data-pipelines` repository itself:

```text
dpn-data-pipelines/
├── .github/
│   ├── workflows/
│   │   ├── dpn-gha-self-service-cd.yaml          <- DPN CD - Self-Service Data Pipelines
│   │   ├── dpn-gha-self-service-rollback.yaml    <- DPN Rollback - Self-Service Data Pipelines
│   │   ├── dpn-gha-self-service-uninstall.yaml   <- DPN Uninstall - Self-Service Data Pipelines
│   │   ├── dpn-gha-data-pipelines-cd.yaml        <- DPN CD - Data Pipelines (single reference chart per run)
│   │   ├── dpn-gha-data-pipelines-rollback.yaml  <- DPN Rollback - Data Pipelines
│   │   └── dpn-gha-data-pipelines-uninstall.yaml <- DPN Uninstall - Data Pipelines
│   ├── actions/
│   │   └── cloud-login/action.yml
│   └── config/
│       └── azure/<environment>-<cluster>.json
├── blueprints/{producer,consumer}/{file,topic}/{adaptor|extractor}/charts/values.yaml
└── service/charts/values.yaml
```

Each workflow reads `.github/config/azure/<environment>-<cluster>.json` and logs in through the repository's `.github/actions/cloud-login` action with `cloud: azure`, which uses `ARM_SUBSCRIPTION_ID`, `RESOURCE_GROUP` and `AKS_CLUSTER` from that file to get the AKS context. `dpn-gha-self-service-cd.yaml` also uses the optional `OAUTH2_PROXY_EXTERNAL_URL`.

All workflows run on a self-hosted runner with the labels `[self-hosted, vmss]` (register a runner with those labels, or change `runs-on` to a runner pool you control) and use the GitHub Environment `<environment>-<cluster>` (for example `test-dpn01`), which must exist in the repository.

---

### STEP-01d: Configure Environment Approval Gates

There is no ADO-style approval-check concept for GitHub Actions workflows by default. If you want a manual sign-off before running the CD workflow against a given environment, configure a required reviewer on the corresponding GitHub Environment (`<environment>-<cluster>`).

---

## STEP-02: Install DPN Data Pipeline

> **This step deploys the two consumer pipelines and the Self-Service UI** with `dpn-gha-self-service-cd.yaml`. Producer data products are then created from the UI in [STEP-03](#step-03-create-the-first-data-product).

---

### STEP-02a: Validate the Built Image

Verify that the image registry the charts will pull from contains `dpn-consumer-file-extractor`, `dpn-consumer-topic-extractor`, `dpn-self-service` and the two generic producer images with the expected image tag before running the CD workflow.

---

### STEP-02b: Execute Data Pipeline CD Workflow

Go to **Actions → DPN CD - Self-Service Data Pipelines → Run workflow** (`.github/workflows/dpn-gha-self-service-cd.yaml`), and supply:

| Input | Value |
|---|---|
| `environment` | `dev` / `test` (default `dev`) |
| `cluster` | `dpn01` / `dpn02` (default `dpn01`) |
| `cloud` | `azure` (the default is `aws`, so change it) |
| `imageTag` | Image tag for `dpn-self-service` (default `1.0.1`) |
| `selfServiceImagePath` | Image path for `dpn-self-service`, after `ghcr.io/energy-dsi/` (default `dpn-self-service`; a sub-folder such as `1.0.1/dpn-self-service` is allowed) |
| `consumerImageTag` | Image tag for the consumer file and topic extractors (default `1.0.1`) |
| `fileExtractorImagePath` | Image path for the consumer file extractor, after ghcr.io/energy-dsi/ (default `dpn-consumer-file-extractor`) |
| `topicExtractorImagePath` | Image path for the consumer topic extractor, after ghcr.io/energy-dsi/ (default `dpn-consumer-topic-extractor`) | 

In one run it:

1. Stops early if the config JSON still contains `TODO` placeholder values, then verifies the `ns-dpn-dp-01` namespace exists and that `dpn-keycloak-secrets` (key `KC_SERVICE_CLIENT_SECRET`) is present in it.
2. Installs `dpn-consumer-file-extractor` and `dpn-consumer-topic-extractor` from `blueprints/consumer/{file,topic}/extractor/charts`, applying `values/azure/<environment>-<cluster>.yaml` only if the chart ships one (otherwise the chart defaults are used), setting `imageName` to the `fileExtractorImagePath` / `topicExtractorImagePath` input, `imageTag` to `consumerImageTag` and `cloudProviderType` to `azure`. The config JSON's `IMAGE_REGISTRY` (`ghcr.io/energy-dsi`), when present, is passed as `imageRegistry`.
3. Installs `dpn-self-service` from `service/charts` the same way, with `imageTag` and `imageName` from the `imageTag` and `selfServiceImagePath` inputs, and `env.DPN_CLOUD_PROVIDER` and `loadBalancer.cloud` set to `azure`. The workflow does not set `env.DPN_IMAGE_TAG` or `env.DPN_IMAGE_REGISTRY`: the tag the UI uses for the producer pods it creates comes from `service/charts/values/azure/<environment>-<cluster>.yaml` (shipped as `latest`). The oauth2-proxy (Keycloak login, HTTPS) is enabled with `oauth2Proxy.externalUrl` set to the config JSON's `OAUTH2_PROXY_EXTERNAL_URL`, or else to the address of the existing `dpn-self-service-external` LoadBalancer. On a first deploy with neither, it installs once with the proxy off, waits up to 3 minutes for an IP, then redeploys with the proxy on — register `<that URL>/oauth2/callback` on `dpn-service-client` afterwards (the workflow prints a warning with the URL).

> **Notes:**
> - The namespace itself is not created by the workflow and must exist already (see [AKS Namespace Configuration](../02-configuration/00-common-dpn-configuration.md#step23-aks-namespace-configuration)).
> - Consumer scheduling defaults to `SCHEDULER_BACKEND: interval`. This is preconfigured in the consumer charts' `values.yaml`; keep the default (see the [Configuration Guide overview](../02-configuration/07-configure-dpn-data-pipelines.md#overview)).
> - One other data pipeline CD workflow exists: **DPN CD - Data Pipelines** (`dpn-gha-data-pipelines-cd.yaml`, inputs `environment`, `cluster`, `cloud`, `configType`, `processType`, `productType`, `schemaType`, `imageTag`, optional `imageName`) helm-installs a single reference chart, `blueprints/<configType>/<processType>/<adaptor|extractor>/charts`, as release `dpn-<configType>-<processType>-<adaptor|extractor>-<productType>` into the config JSON's `NAMESPACE`. It always passes `-f <chart>/values/<cloud>/<environment>-<cluster>.yaml`, which the blueprint charts do not currently ship. Use `dpn-gha-self-service-cd.yaml` for the standard deployment.

#### One-time setup for a new environment: create secrets and restart pods

Every time the DPN Data Pipeline is deployed into a **new environment** (a new `<environment>-<cluster>`, or a newly created `ns-dpn-dp-01`), do the following once:

1. Create the secrets in `ns-dpn-dp-01`. Copy the shared secrets from `ns-dpn-01` as described in [Copy shared secrets into ns-dpn-dp-01](../02-configuration/00-common-dpn-configuration.md#copy-shared-secrets-into-ns-dpn-dp-01-data-pipelines-prerequisite), and create the storage secrets as described in the [Secrets Table](../02-configuration/07-configure-dpn-data-pipelines.md#step-02-secrets-table). Confirm that every secret listed in [STEP-01b](#step-01b-prepare-infrastructure-and-application-prerequisites) exists:

   ```bash
   kubectl get secrets -n ns-dpn-dp-01
   ```

2. Restart the pods so they pick up the secrets. A pod reads secret values only when it starts, so pods created before the secrets existed stay in `CreateContainerConfigError` or `CrashLoopBackOff`, or run without the values, until they are restarted:

   ```bash
   kubectl rollout restart deployment -n ns-dpn-dp-01
   kubectl get pods -n ns-dpn-dp-01 -w
   ```

3. Once every pod shows `Running`, continue with [STEP-02c](#step-02c-validate-data-pipeline-cd-workflow).

This is needed only once per environment. Later CD runs into the same environment reuse the existing secrets. Repeat steps 1 and 2 only when a secret is rotated.

> **Rollback and uninstall:** the three releases are rolled back with **DPN Rollback - Self-Service Data Pipelines** (`dpn-gha-self-service-rollback.yaml`, inputs `environment`, `cluster`, `cloud`, `release_name`, `targetRevision`, `confirm`) and removed with **DPN Uninstall - Self-Service Data Pipelines** (`dpn-gha-self-service-uninstall.yaml`, inputs `environment`, `cluster`, `cloud`, `release_name`, `confirm`; `release_name` can also be `all`). Neither touches UI-created producer Deployments, which are managed from the UI. Releases deployed by `dpn-gha-data-pipelines-cd.yaml` in `ns-dpn-01` have their own workflows, **DPN Rollback - Data Pipelines** (`dpn-gha-data-pipelines-rollback.yaml`) and **DPN Uninstall - Data Pipelines** (`dpn-gha-data-pipelines-uninstall.yaml`). All four default to `cloud: aws`, so select `azure`. See [Rollback Procedures, Part 1](../04-rollback/04-rollback-procedures.md#part-1--dpn-data-pipeline-rollback) and [Uninstall DPN Data Pipeline](../05-uninstall/05-uninstall-decommissioning.md#part-2--uninstall-dpn-data-pipeline).

---

### STEP-02c: Validate Data Pipeline CD Workflow

Once the deployment has completed, the namespace (`ns-dpn-dp-01`) should show the two consumer pipelines and the Self-Service UI running:

```bash
kubectl get pods -n <namespace>
```

Expected workloads:

```text
dpn-consumer-file-extractor-xxxxxxxx-xxxxx   1/1   Running
dpn-consumer-topic-extractor-xxxxxxxx-xxxxx  1/1   Running
dpn-self-service-xxxxxxxx-xxxxx              1/1   Running
```


If oauth2-proxy is enabled, its pod also shows `Running`. Check that the UI is exposed and that the rollout completed:

```bash
kubectl rollout status deployment/dpn-self-service -n <namespace>
kubectl get svc dpn-self-service-external -n <namespace>
```

Verify clean logs inside a container:

```bash
kubectl logs <pod-name> -n <namespace>
```

---

## STEP-03: Create the First Data Product

Producer data products are created from the Self-Service UI, not from a workflow.

1. Open the UI at the address reported in [STEP-02c](#step-02c-validate-data-pipeline-cd-workflow) and sign in with a user holding the `dpnadmin` or `dpnoperator` role.
2. Create a data product following the [DPN Data Pipeline UI Operations guide](../../../05-dpn-user-interfaces/11-dpn-data-pipeline-ui-operations.md): choose the `product_type`, the `file` or `topic` pathway and the schedule, then review and confirm the proposed names.
3. Verify that a Deployment named `dpn-producer-<pathway>-<product_type>` is running:

   ```bash
   kubectl get deployments -n <namespace>
   ```

4. Use **Run Now** and the logs view in the UI to confirm a first cycle completes.

See the [DPN Data Pipeline UI Operations guide](../../../05-dpn-user-interfaces/11-dpn-data-pipeline-ui-operations.md) for the UI screens in detail.

> **Rehosting data products from a release before 2.1.0:** repeat steps 2–4 for every data product that existed before the upgrade. Pre-2.1.0 products (separate per-product producer/consumer Helm releases) are **not automatically imported** into the Self-Service UI and must be recreated manually. The UI only accepts storage container and Kafka topic names that do not exist yet, so confirm new names and update anything that used the old ones. Once each recreated product is verified, remove the old releases as described in [Uninstall DPN Data Pipeline](../05-uninstall/05-uninstall-decommissioning.md#part-2--uninstall-dpn-data-pipeline).

---

## STEP-04: Troubleshooting

| Symptom | Likely cause | Action |
|---------|--------------|--------|
| Container image not found | The expected image/tag was not pushed to GHCR | Rebuild and push the missing image before running the CD workflow |
| `ImagePullBackOff` / `ErrImagePull` | AKS cannot pull from GHCR, or the image tag does not exist | Confirm `ghcr-pull-secret` exists in the target namespace with a valid, non-expired GitHub PAT (`read:packages`), and that the tag is published |
| Pod stuck in `Pending` or not starting | Insufficient node resources, or a Secret the pod references is missing | `kubectl describe pod <pod> -n <namespace>` and read the Events |
| `CrashLoopBackOff` | Missing or incorrect secret, wrong truststore password, or invalid configuration value | `kubectl logs <pod> -n <namespace>`. Check the [Secrets Table](../02-configuration/07-configure-dpn-data-pipelines.md#step-02-secrets-table) and that storage connection strings are base64-encoded |
| Self-Service UI not reachable or login fails | The redirect URI is not registered in Keycloak, or the user has no `dpnadmin`, `dpnoperator` or `dpnreader` role | Register `<externalUrl>/oauth2/callback` on `dpn-service-client`. Assign a role |
| `401` on every UI request | The request bypassed oauth2-proxy (for example `kubectl port-forward`) | Use the UI's external address |
| HPA not scaling | HPA is disabled by default (intentional while `SCHEDULER_BACKEND: interval` is in use); if enabled, metrics-server may be missing or pods lack CPU/memory `requests` | Confirm `kubectl get deployment metrics-server -n kube-system`, and that Deployment specs set `requests` so HPA has a baseline to compute against |
| Kafka SASL `invalid_token` | The Keycloak token endpoint uses the load-balancer hostname | Use the `dpn-keycloak` ClusterIP service URL |

---

## STEP-05: Containerized Deployment Using DSI Provided Container Images

This path pulls the **container images published by DSI** to `ghcr.io/energy-dsi`. There is no CI to run (see the [Overview](#overview)).

| Image Name | GHCR Path | Tag |
|---|---|---|
| dpn-producer-file-adaptor-generic | `ghcr.io/energy-dsi/dpn-producer-file-adaptor-generic` | `<version>` |
| dpn-producer-topic-adaptor-generic | `ghcr.io/energy-dsi/dpn-producer-topic-adaptor-generic` | `<version>` |
| dpn-consumer-file-extractor | `ghcr.io/energy-dsi/dpn-consumer-file-extractor` | `<version>` |
| dpn-consumer-topic-extractor | `ghcr.io/energy-dsi/dpn-consumer-topic-extractor` | `<version>` |
| dpn-self-service | `ghcr.io/energy-dsi/dpn-self-service` | `<version>` |

### STEP-05a: Configure GHCR Image Access

Even though the `energy-dsi` GHCR packages are **public**, GHCR still requires authentication (a GitHub username and Personal Access Token) to pull reliably. Unauthenticated pulls are rate-limited and may fail in automated environments.

Create a GitHub Personal Access Token with `read:packages` scope, then create the pull secret in the data pipeline namespace:

```bash
kubectl create secret docker-registry ghcr-pull-secret \
     --docker-server=ghcr.io \
     --docker-username=<github-username-or-bot-account> \
     --docker-password=<GitHub PAT with read:packages scope> \
     -n ns-dpn-dp-01
```

### STEP-05b: Point the workflow at GHCR

`.github/config/azure/<environment>-<cluster>.json` already sets `"IMAGE_REGISTRY": "ghcr.io/energy-dsi"` for every shipped environment, which the workflow passes to Helm as `imageRegistry` for the consumer charts. For the Self-Service chart, add the following to `service/charts/values/azure/<environment>-<cluster>.yaml`, which ships with only `env.DPN_IMAGE_TAG: latest`: `imageRegistry: ghcr.io/energy-dsi`, `imagePullSecretName: ghcr-pull-secret`, `env.DPN_IMAGE_REGISTRY: ghcr.io/energy-dsi` and `env.DPN_IMAGE_PULL_SECRET: ghcr-pull-secret`. The workflow does not pass the Self-Service registry, so these values come from this file. The AWS file `service/charts/values/aws/<environment>-<cluster>.yaml` is a working template.

### STEP-05c: Run and verify

Run **DPN CD - Self-Service Data Pipelines** as described in [STEP-02b](#step-02b-execute-data-pipeline-cd-workflow) with `cloud: azure`, and `imageTag` and `consumerImageTag` set to the DSI `<version>`, then validate as in [STEP-02c](#step-02c-validate-data-pipeline-cd-workflow).

---

## Review Notes

| Review Date | Last Reviewed By | Status | Semver Version (Major.Minor.Patch) |
|-------------|------------------|--------|-------------------------------------|
| Oct-2026 | DSI Assurance   | Final  | V1.0.0 |
| Dec-2026 | DSI Assurance   | Final  | V1.1.2 |
