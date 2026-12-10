---
parent: "Compute"
grand_parent: "Technology Catalog"
trajectory: "closing"
title: "Terraform"
category: "compute/orchestration"
status: "stable"
license: "BUSL-1.1"
source: "https://www.terraform.io"
repository: "https://github.com/hashicorp/terraform"
documentation: "https://developer.hashicorp.com/terraform/docs"
docker_image: "hashicorp/terraform"
community: "https://discuss.hashicorp.com/c/terraform-core/"
autonomy_level: "A3"
transparency_level: "T1"
depends_on: []
optional_deps: []
depended_by: []
critical_criteria: ["Recoverability", "Exit"]
last_verified: "2026-12-10"
---

# Terraform

> **TAS Score: S3/3 · D4/5 · A3 / T1**
> _(A3: Pause, Exit and Recoverability all pass. T1: the source is public, but Business Source License 1.1 is not OSI-approved. D4 not D5: IBM completed its acquisition of HashiCorp in February 2025, a governance change inside the 3-year window (D5 Trajectory). The move from MPL-2.0 to BSL in August 2023 is outside the window; its result is the T1.)_
> **Critical criteria for this category:** Recoverability, Exit.

## Brief Description

Infrastructure as code: describes servers, networks, DNS records and cloud resources in HCL files and applies the changes through providers. Created by HashiCorp in 2014. From version 1.6 (August 2023) it is released under the Business Source License 1.1, which forbids using it in services that compete with HashiCorp. IBM completed its acquisition of HashiCorp on 27 February 2025. The community fork is [OpenTofu](opentofu.md) (MPL-2.0).

## Architectural Role

Provisioning layer. A command-line tool run by a person or a CI job; it keeps a state file that maps the configuration to real resources. It manages other infrastructure rather than running as a service.

## Telemetry

The CLI contacts HashiCorp's Checkpoint service (`checkpoint-api.hashicorp.com`) to check for new versions and security bulletins. The request carries the product name, version, platform and an anonymous signature; it does not carry configuration or usage data, so under the criteria it is a version check, not usage analytics. To turn it off, set `CHECKPOINT_DISABLE=1` or `disable_checkpoint = true` in the CLI configuration file.

By default, `terraform init` downloads providers and modules from `registry.terraform.io`, run by HashiCorp. For offline use, configure a provider mirror or a plugin cache.

## Technical Autonomy

- [x] Works without internet (with providers mirrored locally; managing cloud resources still needs their APIs)
- [x] Stores data locally (state file on disk, or a self-hosted backend)
- [x] Does not require external accounts (HCP Terraform is optional)
- [x] Allows data export (state is documented JSON; configuration is plain HCL)
- [x] Provides offline updates (single binary)

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ✅     | No daemon; nothing runs between commands |
| Exit                  | ✅     | HCL configuration and JSON state are read by OpenTofu without conversion for most setups |
| Recoverability        | ✅     | State backups and versioned backends; resources can be re-imported |
| Visibility            | ⚠️     | Source is public under BUSL-1.1, which is not OSI-approved |
| External Dependencies | ✅     | Public registry by default, replaceable by a local mirror |

## Counterarguments

| Claim | Challenge | Resolution |
|-------|-----------|------------|
| Exit ✅ | OpenTofu and Terraform have diverged since 2023; newer Terraform-only language features do not run in OpenTofu | Exit asks whether your data and configuration can leave in a usable form. State is JSON and configuration is plain text; features that do not exist elsewhere need rewriting, which costs time but locks nothing in. |
| D4, not lower | BSL lets the owner decide what counts as a "competitive" use, which could be read as a surprising clause (D4) | For self-hosted use the restriction does not apply, and the license text is public. The license is counted once, in T1. |
| Trajectory: closing | The acquisition changed no license or feature, so nothing actually closed | Governance changes are counted as they happen, before any consequence. An acquisition is a closing signal under the criteria. |

## Configuration (Minimal)

```hcl
terraform {
  backend "local" {
    path = "state/terraform.tfstate"
  }
}
```

CLI configuration (`~/.terraformrc`) for offline use:

```hcl
disable_checkpoint = true
plugin_cache_dir   = "$HOME/.terraform.d/plugin-cache"
```

## Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [OpenTofu](opentofu.md) | A3 / T2 | Linux Foundation fork from 2023, MPL-2.0, CNCF sandbox project since April 2025 |
| Pulumi | A3 / T2 | Infrastructure as code in general-purpose languages; Apache-2.0 |
| Ansible | A3 / T2 | Configuration management; overlaps for some provisioning tasks |

---

## Trajectory

**Direction: closing**

The license change of August 2023 falls just outside the 3-year window, so it does not count as a signal; its result is the T1. Inside the window, IBM announced the acquisition of HashiCorp in April 2024 and completed it in February 2025. The self-hosted CLI works as before.

**Signal assessment:**

| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | MPL-2.0 → BUSL-1.1 in August 2023, outside the 3-year window; the result is T1 |
| Feature gating | ➖ | No capability of the CLI moved to a paid tier in the window |
| Self-hosting | ➖ | The CLI and self-hosted backends work as before |
| Governance | ⚠️ | IBM's acquisition of HashiCorp, announced April 2024, completed 27 February 2025 |

---

## Sources

- **Website:** https://www.terraform.io
- **Documentation:** https://developer.hashicorp.com/terraform/docs
- **Repository:** https://github.com/hashicorp/terraform
- **Docker image:** hashicorp/terraform
- **Checkpoint client (version check):** https://github.com/hashicorp/terraform/blob/main/checkpoint.go
- **License change and acquisition timeline:** https://spacelift.io/blog/hashicorps-license-change
