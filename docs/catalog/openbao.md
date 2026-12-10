---
parent: "Security"
grand_parent: "Technology Catalog"
trajectory: "stable"
title: "OpenBao"
category: "security/secrets"
status: "stable"
license: "MPL-2.0"
source: "https://openbao.org"
repository: "https://github.com/openbao/openbao"
documentation: "https://openbao.org/docs/"
docker_image: "ghcr.io/openbao/openbao"
community: "https://github.com/openbao/openbao/discussions"
autonomy_level: "A3"
transparency_level: "T2"
depends_on: ["docker"]
optional_deps: ["postgresql"]
depended_by: []
critical_criteria: ["Exit", "Recoverability"]
last_verified: "2026-12-10"
---

# OpenBao

> **TAS Score: S3/3 · D5/5 · A3 / T2**
> _(A3: Pause, Exit and Recoverability all pass. T2: MPL-2.0, OSI-approved. D5: no usage reporting, no closing signal. OpenBao's first stable release was in 2024, so it has no direction of its own yet.)_
> **Critical criteria for this category:** Exit, Recoverability.

## Brief Description

Secrets manager: stores and issues API keys, passwords, certificates and encryption keys, with access policies and audit logs. OpenBao is the community fork of HashiCorp Vault 1.14, the last version under MPL-2.0. It was started in late 2023 after Vault moved to BSL 1.1, reached a production release (2.0) in 2024 and joined the OpenSSF, a Linux Foundation project, as a sandbox project in June 2025. It keeps Vault's API for most use cases.

Several capabilities that Vault reserves for its paid edition are open in OpenBao, for example namespaces (since 2.3, 2025).

## Architectural Role

Security layer: central secrets management, dynamic database credentials, PKI and encryption as a service. The open alternative to [Vault](vault.md).

## Telemetry

OpenBao does not report usage to the project or to any vendor. Its `telemetry` configuration block only exports metrics to a system you run (Prometheus, StatsD and similar).

## Technical Autonomy

- [x] Works without internet (including air-gapped installations)
- [x] Stores data locally (integrated Raft storage, or PostgreSQL)
- [x] Does not require external accounts
- [x] Allows data export (Raft snapshots; secrets readable through the API)
- [x] Provides offline updates (packages or container images can be mirrored)

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ✅     | Stop the server; data stays encrypted at rest. Restart requires unsealing |
| Exit                  | ✅     | Secrets are readable through the documented API and can be written into another system; Vault-compatible API |
| Recoverability        | ✅     | Raft snapshot save and restore, or a backup of the PostgreSQL backend |
| Visibility            | ✅     | MPL-2.0, fully auditable |
| External Dependencies | ✅     | No cloud service required. Auto-unseal can use a cloud KMS, but Shamir unsealing and HSMs work without one |

## Counterarguments

| Claim | Challenge | Resolution |
|-------|-----------|------------|
| Exit ✅ | A Raft snapshot can only be restored into OpenBao, and migrating from newer Vault versions is not guaranteed | The snapshot is the recovery path, not the exit path. The exit path is the API: every secret can be read and written elsewhere. Data that only exists inside OpenBao, such as issued dynamic credentials, is short-lived by design. |
| Pause ✅ | After a restart the server is sealed and needs unseal keys | Sealing is the intended security behaviour; no data is lost. Losing the unseal keys is an operator failure that the documentation warns about. |
| Trajectory: stable | The project is too young to have a direction | A first release is ➖ on every signal (evidence rule 4). The move into OpenSSF in 2025 stayed inside the Linux Foundation, so control did not change. |

## Configuration (Minimal)

Development server for testing (in-memory, unsealed, never for production):

```bash
bao server -dev
```

Production with integrated storage (`config.hcl`):

```hcl
storage "raft" {
  path    = "/var/lib/openbao/data"
  node_id = "node1"
}

listener "tcp" {
  address       = "127.0.0.1:8200"
  tls_cert_file = "/etc/openbao/tls/cert.pem"
  tls_key_file  = "/etc/openbao/tls/key.pem"
}

api_addr     = "https://127.0.0.1:8200"
cluster_addr = "https://127.0.0.1:8201"
```

Start with `bao server -config=config.hcl`, then `bao operator init` and `bao operator unseal`.

## Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [Vault](vault.md) | A3 / T1 | The original; BSL 1.1 since August 2023, IBM-owned since February 2025 |
| SOPS | A3 / T2 | File-based encryption of secrets in Git; no server |

---

## Trajectory

**Direction: stable**

OpenBao's first stable release was in 2024, inside the 3-year window, so it has no earlier state to compare against (evidence rule 4). Since then the license has stayed MPL-2.0 and control has stayed with Linux Foundation bodies. The fork exists because of a closing move by HashiCorp; that move is reflected on the [Vault](vault.md) card.

**Signal assessment:**

| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | MPL-2.0 since the fork; unchanged |
| Feature gating | ➖ | No paid tier. Namespaces (2.3, 2025) were added as a new open feature, not moved from a paid tier of OpenBao |
| Self-hosting | ➖ | Self-hosting is the only mode; unchanged |
| Governance | ➖ | Hosted by the Linux Foundation since the start; joined OpenSSF as a sandbox project in June 2025, a move inside the same foundation |

---

## Sources

- **Website:** https://openbao.org
- **Documentation:** https://openbao.org/docs/
- **Repository:** https://github.com/openbao/openbao
- **Docker image:** ghcr.io/openbao/openbao
- **Joining OpenSSF:** https://openbao.org/blog/tags/announcement/
- **Namespaces announcement:** https://openbao.org/blog/namespaces-announcement/
- **Release notes:** https://openbao.org/community/release-notes/2-6-0/
