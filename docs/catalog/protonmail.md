---
nav_exclude: true
trajectory: "stable"
parent: "Technology Catalog"
nav_order: 99
title: "Proton Mail"
category: "communication/email"
status: "stable"
license: "Proprietary"
source: "-"
repository: "-"
documentation: "https://proton.me/support/mail"
docker_image: "-"
community: "https://www.reddit.com/r/ProtonMail"
autonomy_level: "A0"
transparency_level: "T1"
depends_on: []
optional_deps: []
depended_by: []
critical_criteria: ["Exit", "External Dependencies"]
last_verified: "2026-12-10"
---

# Proton Mail

> **TAS Score: S0/3 — D3/5 · A0 / T1**
> _(S0: cannot pause, exit cleanly, or recover independently — all mail on Proton servers. D3 not D5: Proton Mail, Calendar, Drive and Bridge share usage statistics by default (D1 Personalisation); IMAP/SMTP access through Bridge needs a paid plan, so free accounts are tied to Proton's own clients (D3 Hidden cost: lock-in via protocol). The closed server is reflected in T1.)_
> **Critical criteria for this category:** Exit, External Dependencies.

## Why it's in the catalog

Proton Mail is widely used as a "privacy-respecting" alternative to Gmail. It is included to make the trade-offs visible — privacy from Google does not mean autonomy. You are still a tenant on someone else's infrastructure.

## Brief Description

Encrypted email service with zero-knowledge architecture. End-to-end encrypted between Proton users. Proton Bridge allows standard email clients (IMAP/SMTP) — but only on paid plans. No self-hosting option.

## Architectural Role

Cannot be self-hosted. All mail stored on Proton's servers in Switzerland. Encryption happens client-side — Proton cannot read your mail, but they control delivery, storage, and access.

## Technical Autonomy

- [ ] Works without internet
- [ ] Stores data locally
- [ ] Does not require external accounts
- [x] Allows data export (via Proton Mail export tool — MBOX/EML)
- [ ] Provides offline updates

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ❌     | Cancelling account = losing access to all mail |
| Exit                  | ⚠️     | Export tool exists but requires active account; attachments included |
| Recoverability        | ❌     | Recovery depends entirely on Proton's infrastructure |
| Visibility            | ⚠️     | Cryptographic architecture documented; server code closed |
| External Dependencies | ❌     | 100% dependent on Proton servers |

## Autonomous Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [Mailcow](mailcow.md) | A3 / T2 | Full self-hosted mail server |
| [Stalwart](stalwart.md) | A3 / T2 | Modern self-hosted mail server, Rust-based |

---

## Trajectory

**Direction: stable**

No signal changed in the last 3 years; no free-tier reduction is documented in the window.

Background: Bridge (IMAP/SMTP) is a paid feature, the server is proprietary, and there is no self-hosting path. Proton's acquisitions of SimpleLogin and Standard Notes point to a platform strategy.

**Signal assessment:**

| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | Server proprietary; clients partially open source |
| Feature gating | ➖ | Bridge (IMAP/SMTP) is a paid feature; no free-tier reduction documented in the last 3 years. |
| Self-hosting | ➖ | No self-hosting path exists or is planned |
| Governance | ➖ | Proton AG controls direction; VC-backed growth phase |

---

## Sources

- **Website:** https://proton.me/mail
- **Documentation:** https://proton.me/support/mail
- **Community:** https://www.reddit.com/r/ProtonMail
- **Usage statistics:** https://proton.me/support/share-usage-statistics
