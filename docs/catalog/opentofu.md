---
parent: "Compute"
grand_parent: "Technology Catalog"
trajectory: "stable"
title: "OpenTofu"
category: "compute/orchestration"
status: "stable"
license: "MPL-2.0"
source: "https://opentofu.org"
repository: "https://github.com/opentofu/opentofu"
documentation: "https://opentofu.org/docs/"
docker_image: "ghcr.io/opentofu/opentofu"
community: "https://github.com/opentofu/opentofu/discussions"
autonomy_level: "A3"
transparency_level: "T2"
depends_on: []
optional_deps: []
depended_by: []
critical_criteria: ["Recoverability", "Exit"]
last_verified: "2026-12-10"
---

# OpenTofu

> **TAS Score: S3/3 · D5/5 · A3 / T2**
> _(A3: Pause, Exit and Recoverability all pass. T2: MPL-2.0, OSI-approved. D5: no telemetry, no closing signal. OpenTofu's first stable release was in January 2024, so it has no direction of its own yet.)_
> **Critical criteria for this category:** Recoverability, Exit.

## Brief Description

Infrastructure as code, the community fork of [Terraform](terraform.md). It was announced in August 2023, days after HashiCorp moved Terraform to the Business Source License, joined the Linux Foundation in September 2023 and released 1.6.0, its first stable version, on 10 January 2024. It became a CNCF sandbox project on 23 April 2025. Configurations and state from Terraform 1.5 and earlier work unchanged; the two tools have diverged since.

OpenTofu has added features that Terraform does not have, such as client-side state encryption (1.7, 2024).

## Architectural Role

Provisioning layer. A command-line tool run by a person or a CI job; it keeps a state file that maps the configuration to real resources. It manages other infrastructure rather than running as a service.

## Telemetry

OpenTofu removed the Checkpoint version-check calls it inherited from Terraform. Since 1.10 it can export OpenTelemetry traces, but only to an endpoint you configure; nothing is sent by default.

By default, `tofu init` downloads providers and modules from `registry.opentofu.org`, run by the project. For offline use, configure a provider mirror, an OCI registry mirror (1.10) or a plugin cache.

## Technical Autonomy

- [x] Works without internet (with providers mirrored locally; managing cloud resources still needs their APIs)
- [x] Stores data locally (state file on disk, or a self-hosted backend)
- [x] Does not require external accounts
- [x] Allows data export (state is documented JSON; configuration is plain HCL)
- [x] Provides offline updates (single binary)

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ✅     | No daemon; nothing runs between commands |
| Exit                  | ✅     | HCL configuration and JSON state; encrypted state can be decrypted with your own keys |
| Recoverability        | ✅     | State backups and versioned backends; resources can be re-imported |
| Visibility            | ✅     | MPL-2.0, fully auditable |
| External Dependencies | ✅     | Public registry by default, replaceable by a local or OCI mirror |

## Counterarguments

| Claim | Challenge | Resolution |
|-------|-----------|------------|
| Exit ✅ | Configurations that use OpenTofu-only features, such as state encryption, do not run in Terraform | Exit asks whether data and configuration can leave in a usable form. State can be decrypted and is JSON; OpenTofu-only features need rewriting, which costs time but locks nothing in. |
| External Dependencies ✅ | Almost every `tofu init` reaches the public registry | The registry is run by the open-source project, needs no account and can be replaced by a mirror. This is the same pattern as Terraform, without a company in control of it. |
| Trajectory: stable | The project is too young to have a direction | A first release is ➖ on every signal (evidence rule 4). The move into CNCF in 2025 stayed inside the Linux Foundation, so control did not change. |

## Configuration (Minimal)

```hcl
terraform {
  backend "local" {
    path = "state/terraform.tfstate"
  }
}
```

CLI configuration (`~/.tofurc`) with a local provider cache:

```hcl
plugin_cache_dir = "$HOME/.terraform.d/plugin-cache"
```

## Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [Terraform](terraform.md) | A3 / T1 | The original; BUSL-1.1 since August 2023, IBM-owned since February 2025 |
| Pulumi | A3 / T2 | Infrastructure as code in general-purpose languages; Apache-2.0 |
| Ansible | A3 / T2 | Configuration management; overlaps for some provisioning tasks |

---

## Trajectory

**Direction: stable**

OpenTofu's first stable release (1.6.0, January 2024) falls inside the 3-year window, so it has no earlier state to compare against (evidence rule 4). Since then the license has stayed MPL-2.0 and control has stayed with Linux Foundation bodies. The fork exists because of a closing move by HashiCorp; that move is reflected on the [Terraform](terraform.md) card.

**Signal assessment:**

| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | MPL-2.0 since the fork; unchanged. CNCF accepted MPL-2.0 by exception in 2025 |
| Feature gating | ➖ | No paid tier |
| Self-hosting | ➖ | Self-hosting is the only mode; unchanged |
| Governance | ➖ | Linux Foundation project since September 2023; CNCF sandbox since 23 April 2025, a move inside the same foundation |

---

## Sources

- **Website:** https://opentofu.org
- **Documentation:** https://opentofu.org/docs/
- **Repository:** https://github.com/opentofu/opentofu
- **Docker image:** ghcr.io/opentofu/opentofu
- **CNCF project page:** https://www.cncf.io/projects/opentofu/
- **OpenTelemetry tracing (local only):** https://opentofu.org/docs/internals/tracing/
- **Blog archive (fork, GA dates):** https://opentofu.org/blog/archive/
