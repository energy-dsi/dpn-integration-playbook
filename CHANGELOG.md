# Changelog

**Repository:** `DPN Integration Playbook`  
**Description:** `Tracks all notable changes, version history, and roadmap towards DPN deployment component .`

<!-- SPDX-License-Identifier: OGL-UK-3.0 -->

--- 

All notable changes to this repository will be documented in this file.

This project follows **Semantic Versioning (SemVer)** ([semver.org](https://semver.org/)), using the format:

`[MAJOR].[MINOR].[PATCH]`
- **MAJOR** (`X.0.0`) – Addition of new component/services in the architecture.
- **MINOR** (`0.X.0`) – Backward-compatible new features, enhancements, or functionality changes.
- **PATCH** (`0.0.X`) – Backward-compatible minor corrections, typos , image rectification.
- **Pre-release versions** – Use suffixes such as `-alpha`, `-beta`, `-rc.1` (e.g., `2.1.0-beta.1`).
- **Build metadata** – If needed, use `+build` (e.g., `2.1.0+20250314`).

---
## Release 2.1.2 - Dec 2026

Aligns the AWS (GitHub Actions), Azure (GitHub Actions) and Azure (Azure DevOps) deployment guides with `release-internal/2.1.2` (`1.1.2` for the Authentication Service and the REST Federator Gateway).

### Added

- Health Monitoring: provisioned Perses dashboard "DPN Data Pipeline Metrics" and the `provisioning.datasourceUrl` setting.
- Federator Gateway: `federatorServer.idp.assertionLifetimeSeconds` and `federatorClient.idp.assertionLifetimeSeconds`, `logLevel`, and the `KAFKA_LOG_RETENTION_HOURS` default.
- Data Pipelines: new `selfServiceImagePath`, `consumerImageTag`, `fileExtractorImagePath` and `topicExtractorImagePath` workflow inputs, and the `oauth2Proxy.keycloak.publicUrl` / `internalUrl` values.
- File Scan: quarantine bucket (AWS) and quarantine container (Azure) for malicious files.
- Vault and Certificate Manager: `extraVaultSans` input, `imagePullSecret` value and the `IMAGE_REGISTRY` config key.
- Shared DPN workflows (`dpn-gha-shared-*`) noted in the Vault, Certificate Manager and Federator Gateway guides, and in rollback and uninstall.
- Authentication Service: `KC_UI_HOST_FEDERATOR_CLIENT_3`, plus the rollback and uninstall workflows in the file tree.

### Changed

- The TLS workflow is documented as `dpn-gha-tls-cd.yaml`; bootstrap files are `bootstrap.csr` / `bootstrap.key` and the load-bundle secret is `BOOTSTRAP_KEY`.
- Federator Gateway: Kafka UI is served over HTTPS and the nginx proxy is retired.
- REST Federator Gateway: AppRole creation uses the `dpn-gha-rest-federator-role-id-creation.yaml` workflow.
- Data Pipelines: a single `dpn-gha-self-service-cd.yaml` workflow now serves all clouds.
- Health Monitoring: Thanos secret created from `charts/thanos/objstore-aws.yaml`; OTel Collector uses one remote-write exporter per Prometheus replica; uninstall `componentType` options updated.
- Firewall rules: added `dsm01`, `auth`, `producer` and `producer-rest01` hosts, `signin.neso.energy` (NESO CIAM), and `ghcr.io` / `github.com` scoped to `/energy-dsi/*`.
- Example image registry uses `ghcr.io/energy-dsi`; the `environment` input default is documented as `dev`.
- Review Notes on every deployment page updated to V1.1.2 / V2.1.2.

### Fixed

- Azure DevOps Keycloak rollback documented (a rollback pipeline exists).
- `mtls.enabled` default for the REST Federator Gateway corrected to `false`; removed a dead Step 3d link.
- Stale step anchors and workflow display names in the Vault and Certificate Manager guides.

### Dependencies

- None

---
## Release 2.1.1 - Nov 2026

### Added

- Shared DPN guide — [Set Up a Shared DPN](Docs/07-shared-dpn-architecture/01-shared-dpn-setup.md) explains how to deploy one or more additional LOEs (instances `02` to `0N`) onto an existing DPN. Each LOE gets its own Vault, Certificate Manager, federators and REST federator Redis; all other services stay shared.
- Shared DPN pipelines (`shared-*`) driven by a `totalDpnCount` parameter, with pre-deployment checks and a Vault wiring check. The primary release is never touched.
- Per-instance `-0N` values-file overlays for the dev and test environments.
- DPN Portal tiles and Keycloak redirect URI for the shared DPN Vaults and job runners.

### Changed

- Each shared federator now has its own server and client ConfigMaps, so it no longer overwrites the primary's.
- Shared Vaults renamed to `dpn-vault-https-0N`.

### Fixed

- Federator Gateway: file transfer when a consumer ingests all files from the beginning, topic streaming defects, and critical/high Checkmarx findings.

### Dependencies

- None

---
## Release 2.1.0 - Oct 2026

**See [Release 2.1.0 Configuration Changes](Docs/06-release-notes/release-2.1.0-configuration-changes.md) for a full component-by-component Added/Removed/Modified breakdown of every configuration item.**

### Added

- DPN Data Pipeline Orchestration user guide — the Keycloak-SSO-gated landing page to manage and run data products.

### Changed

- DPN data pipeline installation and configuration guide updated to replace apache airflow based data orchestration with a self service data product management.
- Keycloak authentication on the OTel Collector.
- In DPN UI Portal the GRPC Gateway client changed from http to https and a new role named as dpnoperator has been provisioned to have access to DPN UI Portal

### Fixed

- None

### Dependencies

- None

---
## Release 2.0.0 - Sep 2026

**See [Release 2.0.0 Configuration Changes](Docs/06-release-notes/release-2.0.0-configuration-changes.md) for a full component-by-component Added/Removed/Modified breakdown of every configuration item.**

### Added

- Two new components in the architecture: the DPN Authentication Service (Keycloak) and the DPN REST Federator Gateway — see the linked configuration-changes page for the major-version rationale.
- DPN Authentication Service (Keycloak) configuration guide — deployment, TLS, and secrets for the platform's shared Identity Provider.
- DPN REST Federator Gateway configuration guide — a synchronous, HTTPS-based alternative to the gRPC Federator, and how to integrate the `rest-federator-client` library as a consumer.
- Vault AppRole authentication guidance — the recommended alternative to the Vault root token for the Certificate Manager and Federator Gateway, alongside the automated provisioning pipeline.
- AWS File Scan Service RUNBOOK — Amazon GuardDuty Malware Protection for S3, consumed via an SNS → SQS event flow, as the AWS equivalent of the existing Azure Defender for Storage integration.
- DPN Portal user guide — the Keycloak-SSO-gated landing page for the observability UIs, including its current group-based tile visibility model.

### Changed

- Certificate Manager and Federator Gateway configuration guides updated to reflect certificate material being built in memory directly from Vault — the shared Azure SMB file share these components previously used has been removed.
- Federator Gateway configuration guide updated: Kafka brokers now run `SASL_SSL`/`OAUTHBEARER` against Keycloak by default.
- Kafka UI, Kafka Health UI, OpenSearch Dashboard, and Jaeger Dashboard user guides updated to reflect HTTPS access gated by Keycloak SSO via the DPN Portal, superseding direct HTTP/basic-auth access as the standard path.
- Introduction updated to describe the Federator Platform's two federation styles (gRPC and REST) and the platform's Keycloak-based Identity Provider.

### Fixed

- None

### Dependencies

- None

---

## Release 1.0.0 - July 2026

### Added

- DPN application deployment process.
- DPN prerequisites for Azure cloud specific installation using ADO
- DPN configuration parameter for azure cloud specific installation
- DPN installation procedure on Azure cloud
- DPN uninstall and decommission procedure on Azure
- DPN prerequisite for AWS cloud specific installation manually
- DPN configuration parameter for AWS cloud specific installation
- DPN installation procedure on AWS cloud
- DPN architecture components
- DPN User Intefaces Guidance

### Fixed

- None


### Changed

- None

### Dependencies

- None
---

## Maintained by the National Energy System Operator (NESO)

Copyright 2026 NESO.  This work is licensed under the Open Government Licence 3.0 (OGL). This work has been developed by NESO using content licensed by the Department for Business and Trade (UK) under the OGL.   
 
Licensed under the Open Government Licence v3.0.

For full licensing terms, [OGL_LICENSE.md](./OGL_LICENSE.md)
