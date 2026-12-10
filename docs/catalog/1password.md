---
nav_exclude: true
trajectory: "stable"
parent: "Technology Catalog"
nav_order: 99
title: "1Password"
category: "security/passwords"
status: "stable"
license: "Proprietary"
source: "-"
repository: "-"
documentation: "https://support.1password.com"
docker_image: "-"
community: "-"
autonomy_level: "A0"
transparency_level: "T0"
depends_on: []
optional_deps: []
depended_by: []
critical_criteria: ["Exit", "Recoverability"]
last_verified: "2026-12-10"
---

# 1Password

> **TAS Score: S0/3 — D4/5 · A0 / T0**
> _(S0: cannot pause, exit cleanly, or recover independently — all data on 1Password servers. D4 not D5: usage data sharing is on by default in Teams and Business accounts, collected since November 2024 (D1 Personalisation). The vault exports losslessly to the documented 1PUX format, so there is no format lock-in; the proprietary service is reflected in S0 and T0.)_
> **Critical criteria for this category:** Exit, Recoverability.

## Why it's in the catalog

1Password is one of the most widely used password managers. It is included as an anti-example — to make the trade-offs visible when choosing between a convenient cloud service and a self-hosted alternative.

## Brief Description

Cloud-based password manager with polished clients for all platforms. Strong UX, team sharing, Travel Mode. No self-hosting option — all vault data is stored on 1Password's servers.

## Architectural Role

Cannot be self-hosted. Operates entirely on 1Password's infrastructure. Clients sync through 1Password's servers on every device.

## Technical Autonomy

- [ ] Works without internet (read-only cache only)
- [ ] Stores data locally
- [ ] Does not require external accounts
- [x] Allows data export (1PUX, CSV — limited)
- [ ] Provides offline updates

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ❌     | Stopping subscription locks vault access |
| Exit                  | ⚠️     | 1PUX export is complete, including attachments (passkeys excepted), in a documented JSON format; CSV export covers logins and passwords only. Few other managers import 1PUX directly |
| Recoverability        | ❌     | Recovery depends entirely on 1Password's infrastructure |
| Visibility            | ❌     | Fully proprietary; no code to inspect |
| External Dependencies | ❌     | 100% dependent on 1Password servers |

## Autonomous Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [Vaultwarden](vaultwarden.md) | A3 / T2 | Self-hosted Bitwarden-compatible server; MIT |
| [Bitwarden](bitwarden.md) | A3 / T2 | Official self-hosted server; AGPL-3.0 |
| [KeePass](keepass.md) | A3 / T2 | Local-only; no server needed |

---

## Trajectory

**Direction: stable**

No signal changed in the last 3 years.

Background: 1Password has no local-only mode or perpetual license; the vault requires an active subscription. The company raised $620M in 2021 and focuses on enterprise B2B growth. The 1PUX export format is proprietary and needs tooling to convert.

**Signal assessment:**

| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | Proprietary; subscription required; no perpetual option |
| Feature gating | ➖ | Team/Business features behind higher-tier subscriptions |
| Self-hosting | ➖ | No self-hosting path exists or is planned |
| Governance | ➖ | VC-backed ($620M raised 2021); enterprise B2B pivot |

---

## Sources

- **Website:** https://1password.com
- **Documentation:** https://support.1password.com
- **Community:** https://1password.community
- **Usage data (Teams and Business):** https://support.1password.com/telemetry-teams/
- **1PUX format:** https://support.1password.com/1pux-format/
