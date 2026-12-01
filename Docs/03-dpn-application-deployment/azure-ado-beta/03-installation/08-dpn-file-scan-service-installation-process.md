# DPN File Scan Service Installation Process

---

## Table of Contents

- [Overview](#overview)
- [Step1: Validate the Prerequisites](#step1-validate-the-prerequisites)
- [Step2: Execute Prerequisite CD Pipeline](#step2-execute-prerequisite-cd-pipeline)
  - [Step2a: Validate Prerequisite Pipeline Execution](#step2a-validate-prerequisite-pipeline-execution)
- [Step3: Execute CI Pipeline](#step3-execute-ci-pipeline)
  - [Step3a. Validate CI Pipeline Execution](#step3a-validate-ci-pipeline-execution)
  - [Step3b. Execute CD Pipeline](#step3b-execute-cd-pipeline)
  - [Step3c. Verify CD Pipeline](#step3c-verify-cd-pipeline)
  - [Step3d. Verify Scanning Service Execution](#step3d-verify-scanning-service-execution)
- [Step4: Troubleshooting](#step4-troubleshooting)
  - [Scan-Result Events Not Reaching the Verification Service](#scan-result-events-not-reaching-the-verification-service)
  - [Verification Service Cannot Read or delete from `dp-consumer-raw`](#verification-service-cannot-read-or-delete-from-dp-consumer-raw)
  - [Verified Files Not Appearing in `dp-consumer-stage`](#verified-files-not-appearing-in-dp-consumer-stage)
  - [Authentication Issue to Storage Account](#authentication-issue-to-storage-account)
  - [HPA Not Scaling](#hpa-not-scaling)
- [Step5: Containerized Deployment Using DSI Provided Container Images](#step5-containerized-deployment-using-dsi-provided-container-images)
  - [Step5a. Configure GHCR Image Access](#step5a-configure-ghcr-image-access)
  - [Step5b. Execute CD Pipeline](#step5b-execute-cd-pipeline)
  - [Step5c. Verify CD Pipeline](#step5c-verify-cd-pipeline)
- [Review Notes](#review-notes)

---

## Overview

This document describes the planned installation process for the DPN File Scanning Service which inserts a malware-scanning gate in front of the existing DPN Data Pipeline Consumer Extractor. 

---

## Step1: Validate the Prerequisites

The following prerequisites must be met.

- Defender for Cloud Storage is enabled at the subscription level or more
- The source and target storage accounts are provisioned
- The source storage account contains a container `dp-consumer-raw` and target storage account contains a container named `dp-consumer-stage` or other names if modifed
- An AKS cluster with service connection access to deploy new workloads
- Azure subscription access sufficient to enable Microsoft Defender for Storage
- Service connection required roles to create an Event Grid System Topic and provision a Service Bus namespace/topic
- Service Bus user access administrator permission to create and assign Managed Identities and RBAC role assignments
- The quarantine storage account and container (`env.quarantineStorageAccount`/`env.quarantineContainer`) exist; the prerequisites pipeline does not create them
- DPN Health monitoring service is up and running. OTEL log aggregator container is healthy
- The Service Principal created with the required role assignments and its Client ID/Secret noted (see [Configure DPN File Scan Service → Step1](../02-configuration/08-configure-dpn-file-scan-service.md#step1-prepare-service-principal-in-azure-ad))
- The per-environment config file (`config/<env>-<cluster>.json`) and Helm values overlay (`values-<env>-<cluster>.yaml`) prepared (see [Configure DPN File Scan Service → Step3](../02-configuration/08-configure-dpn-file-scan-service.md#step3-configure-file-scan-deployment-pipeline) and [Step4](../02-configuration/08-configure-dpn-file-scan-service.md#step4-configure-helm-chart-files))
- The required Azure Key Vault secrets created — `FILESCAN-CLIENT-ID`, `FILESCAN-CLIENT-SECRET`, `FILESCAN-OTEL-TRUSTSTORE`, `KC-SERVICE-CLIENT-SECRET` — plus the pre-existing `dpn-tls` and `tls-auth-secret` Kubernetes secrets in the target namespace (the latter supplies `TRUSTSTORE_PASSWORD` directly; it is not a separate Key Vault secret for this component) (see [Configure DPN File Scan Service → Step5](../02-configuration/08-configure-dpn-file-scan-service.md#step5-configure-azure-key-vault--secrets))

**Note:** Organisations must review the CI/CD Pipeline codes for the following. 

- DSI Package contains certain tool usage recommendations to run CI pipeline. For example CheckMarx, SonarQube, JfrogXray etc. These steps should be carefully removed by Organisations and keep only relevant build, unit test and image push step using Helm before running the CI pipeline
- The agent pool name has been modified to Organisation required agent pool name
- There should not be any `<<Your specific value>>` in the parameters. The DSI package has provided this specific paramter to ensure configuration is modified by Organisations
- The container image is pulled from the environment's ACR by default (`image.repository` resolves from `BASE_REGISTRY` in the environment config file) — see Step5 for pulling the DSI-provided GHCR image instead
- The environment parameters are pointing to correct deployment environment
- The DSM endpoints are correctly pointing to the target deployment environment
- Required Firewall rules are applied
- Both CI and CD pipelines to be verified for the above prerequisites before execution

---

## Step2: Execute Prerequisite CD Pipeline

The file scan prerequisite pipeline yaml file is placed in this location.

```text
Root-Repository/
└── .pipelines/
    └── azure-pipelines/
        └── cd-pipelines/
            └── dpn-file-scan-service-prerequisites-cd.yaml
```
Prepare a new pipeline from this yaml file and run. This pipeline will require a set of runtime parameters as defined in [File Scan Service Prerequisite Pipeline Run Parameters](../02-configuration/08-configure-dpn-file-scan-service.md#step2a-setup-prerequisite-pipeline-parameters)

### Step2a: Validate Prerequisite Pipeline Execution

Once the pipeline runs successfully then validate the following. 

- A new service bus topic is created
- A new container named `dp-consumer-raw` is created in source container storage account unless renamed to something else

## Step3: Execute CI Pipeline

The File Scan service CI pipeline yaml file is placed in this location to set up the CI pipeline.

```text
Root-Repository/
└── .pipelines/
    └── azure-pipelines/
        └── ci-pipelines/
            └── dpn-file-scan-service-ci.yaml
```

The CI pipeline requires the following paramters to be passed.

| Parameter | Value |
|-----------|-------|
| `serviceConnection` | `A given Service Connection able to deploy the services` |
| `environment` | `environment abbreviation` |
| `dpncluster` | `dpn01` or `dpn02` (`dpn02` applies to `dev`/`devtest`/`test` only; `pdev`/`ptest`/`puat` are single-cluster, `dpn01` only) |


Execute the CI pipeline to build the image and push to image registry.

### Step3a. Validate CI Pipeline Execution

Once the CI pipeline executes successfully a new image is pushed in the image registry mentioned in the configuration file. 

The image tag is mentioned in the pipeline clean up stage with a random numeric value as build id. The image registry to be checked if the following images are pushed. 

```text
dpn-file-scan-service:`<image tag>`
```

### Step3b. Execute CD Pipeline

Create a CD pipeline from the following yaml file. 

```text
Root-Repository/
└── .pipelines/
    └── azure-pipelines/
        └── cd-pipelines/
            └── dpn-file-scan-service-cd.yml
```
The CD Pipeline would require the following run time parameters. 

| Parameter | Value |
|-----------|-------|
| `ServiceConnection` | `A given Service Connection able to deploy the services` |
| `environment` | `environment abbreviation` |
| `dpncluster` | `dpn01` or `dpn02` (`dpn02` applies to `dev`/`devtest`/`test` only; `pdev`/`ptest`/`puat` are single-cluster, `dpn01` only) |
| `imageTag` | The same image tag created from the CI pipeline when pushing the image | 

---

### Step3c. Verify CD Pipeline

After deployment, confirm the following components are running and validate end-to-end connectivity using the container logs. Alternatively, check the logs from DPN health monitoring dashboard. The dashboard starts filling after some time once the heartbit signal flow begins. 

```bash
kubectl get pods -n <namespace> # check for dpn-file-scan-service-XXXXXXXXX
kubectl logs -f dpn-file-scan-service-XXXXXXXXX
```
The kubectl logs should not showcase any [error] message if the deployment is successful. 

---

### Step3d. Verify Scanning Service Execution

- Upload a clean test file into `dp-consumer-raw` container on source storage account and confirm it lands in `dp-consumer-stage` container on destination storage account after scanning
- Verify a corresponding log entry in the OTEL aggregator is arrived on file scan
- Upload an [EICAR test file](https://www.eicar.org/download-anti-malware-testfile/) into `dp-consumer-raw` and confirm Defender for Storage flags it as malicious, copies it to the quarantine container (`env.quarantineContainer`) and deletes it from `dp-consumer-raw`
- The malicious file should never appears in `dp-consumer-stage`.
- The OTEL Collector logs the malicious-file event appropriately.

---

## Step4: Troubleshooting

### Scan-Result Events Not Reaching the Verification Service

Check the Event Grid subscription's delivery status and the Service Bus Topic/Subscription for dead-lettered messages. Confirm the Event Grid System Topic's Managed Identity has the **Azure Service Bus Data Sender** role on the topic.

### Verification Service Cannot Read or delete from `dp-consumer-raw`

Confirm the Verification Service's Managed Identity has the **Storage Blob Data Contributor** role scoped to the `dp-consumer-raw` container, and that Managed Identity (not a connection string) is actually being used at runtime.

### Verified Files Not Appearing in `dp-consumer-stage`

Confirm the Verification Service's Managed Identity has the **Storage Blob Data Contributor** role scoped to `dp-consumer-stage` target storage account, and check the service's logs (via the OTEL aggregator) for write failures.

### Authentication Issue to Storage Account

Verify the Service Principal Client ID and Client Secret are correct. Secert is not expired and the connection string has correct storage container name.

### HPA Not Scaling

If `kubectl get hpa` shows `<unknown>` under `TARGETS`, confirm metrics-server is running (`kubectl get deployment metrics-server -n kube-system`) and that the pod has CPU/memory `requests` set in its Deployment spec.

---

## Step5: Containerized Deployment Using DSI Provided Container Images

This section covers deployment using **custom and 3rd party open source container images** published by DSI to `ghcr.io/energy-dsi` image repository. Organisations using this approach pull DSI-provided images directly rather than building container images via CI pipelines.

File scan service images are found in GHCR with following name

| Image Name | GHCR Path | Tag |
|---|---|---|
| dpn-file-scan-service | `ghcr.io/energy-dsi/dpn-file-scan-service` | `e.g. 2.1.2` |


### Step5a. Configure GHCR Image Access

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

### Step5b. Execute CD Pipeline

To deploy the DSI-provided GHCR image, use the same CD pipeline as the standard path, with the Helm values' `image.repository` set to the GHCR path (`ghcr.io/energy-dsi/dpn-file-scan-service`) and `image.tag` to the desired version (see [Configure DPN File Scan Service → Step4](../02-configuration/08-configure-dpn-file-scan-service.md#step4-configure-helm-chart-files)).

```text
Root-Repository/
└── .pipelines/
    └── azure-pipelines/
        └── cd-pipelines/
            └── dpn-file-scan-service-cd.yml
```
The CD Pipeline would require the following run time parameters. 

| Parameter | Value |
|-----------|-------|
| `ServiceConnection` | `A given Service Connection able to deploy the services` |
| `environment` | `environment abbreviation` |
| `dpncluster` | `dpn01` or `dpn02` (`dpn02` applies to `dev`/`devtest`/`test` only; `pdev`/`ptest`/`puat` are single-cluster, `dpn01` only) |
| `imageTag` | The GHCR image tag to deploy (e.g. `2.0.0`) |

Execute this CD Pipeline to perform deployment.

---

### Step5c. Verify CD Pipeline

Follow the same verification steps mentioned in step3c and step3d as above.

---

## Review Notes

| Review Date | Last Reviewed By | Status | Semver Version (Major.Minor.Patch) |
|-------------|------------------|--------|----------|
| May-2026 | DSI Assurance   | Final  | V1.0.0 | 
| Sep-2026 | DSI Assurance   | Final  | V2.0.0 |
| Oct-2026 | DSI Assurance   | Final  | V2.1.0 |  
| Dec-2026 | DSI Assurance   | Final  | V2.1.1 |  
