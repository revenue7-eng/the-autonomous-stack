---
nav_exclude: true
trajectory: "stable"
parent: "Technology Catalog"
nav_order: 99
title: "Tuta (Tutanota)"
category: "communication/email"
status: "stable"
license: "GPL-3.0"
source: "https://github.com/tutao/tutanota"
repository: "https://github.com/tutao/tutanota"
documentation: "https://tuta.com/support"
docker_image: "-"
community: "https://github.com/tutao/tutanota/discussions"
autonomy_level: "A0"
transparency_level: "T1"
depends_on: []
optional_deps: []
depended_by: []
critical_criteria: ["Exit", "External Dependencies"]
last_verified: "2026-12-10"
---

# Tuta (Tutanota)

> **TAS Score: S0/3 — D4/5 · A0 / T1**
> _(S0: cloud-only, no self-hosting. T1 not T2: client is GPL-3.0 open source but server is closed — partial transparency. D4 not D5: no IMAP, POP3 or SMTP on any plan, so mail is used only through Tuta's own clients and protocol (D3 Hidden cost: lock-in via protocol). Tuta's stated reason is end-to-end encryption; the indicator counts the effect. Tuta states it uses no analytics tools.)_
> **Critical criteria for this category:** Exit, External Dependencies.

## Why it's in the catalog

Tuta is a privacy-focused encrypted email service. Like Proton Mail, it is included to distinguish privacy from autonomy — open-source clients do not make a cloud service self-hostable.

## Brief Description

End-to-end encrypted email and calendar. Client apps are GPL-3.0 open source — you can audit what runs on your device. The server is closed source. No IMAP/SMTP support — proprietary protocol only. No self-hosting option.

## Architectural Role

Cannot be self-hosted. All mail stored on Tuta's servers in Germany. The open-source client is a meaningful transparency signal — but the server controls delivery and storage.

## Technical Autonomy

- [ ] Works without internet
- [ ] Stores data locally
- [ ] Does not require external accounts
- [x] Allows data export (EML export available)
- [ ] Provides offline updates

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ❌     | Cancelling account = losing access to all mail |
| Exit                  | ⚠️     | EML export available; no IMAP so standard client migration is blocked |
| Recoverability        | ❌     | Recovery depends entirely on Tuta's infrastructure |
| Visibility            | ⚠️     | Client GPL-3.0 and auditable; server closed |
| External Dependencies | ❌     | 100% dependent on Tuta servers; no IMAP/SMTP |

## Autonomous Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [Mailcow](mailcow.md) | A3 / T2 | Full self-hosted mail server |
| [Stalwart](stalwart.md) | A3 / T2 | Modern self-hosted mail server, Rust-based |

---

## Trajectory

**Direction: stable**

No signal changed in the last 3 years.

Background: Tuta's client is GPL-3.0, rare for a commercial email service, and the company is bootstrapped without VC funding. The server is closed with no self-hosting roadmap, and IMAP/SMTP is deliberately not supported. Tutanota was renamed Tuta in 2024.

**Signal assessment:**

| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | Client GPL-3.0; open source since launch |
| Feature gating | ➖ | Free tier functional; paid adds storage and custom domains |
| Self-hosting | ➖ | No self-hosting path; no IMAP/SMTP by design |
| Governance | ➖ | Bootstrapped, no VC; Tuta GmbH; community-responsive |

---

## Sources

- **Website:** https://tuta.com
- **Documentation:** https://tuta.com/support
- **Repository:** https://github.com/tutao/tutanota
- **Community:** https://github.com/tutao/tutanota/discussions
- **Why no IMAP:** https://tuta.com/blog/desktop-clients-tutanota
