---
parent: "Network"
grand_parent: "Technology Catalog"
trajectory: "stable"
title: "OPNsense"
category: "network/firewall"
status: "stable"
license: "BSD-2-Clause"
source: "https://opnsense.org"
repository: "https://github.com/opnsense/core"
documentation: "https://docs.opnsense.org"
docker_image: "-"
community: "https://forum.opnsense.org"
autonomy_level: "A3"
transparency_level: "T2"
depends_on: []
optional_deps: []
depended_by: []
critical_criteria: ["Pause", "Recoverability"]
last_verified: "2026-12-10"
---

# OPNsense

> **TAS Score: S3/3 · D5/5 · A3 / T2**
> _(A3: Pause, Exit and Recoverability all pass. T2: BSD-2-Clause, OSI-approved. D5: no usage reporting by default, no closing signal.)_
> **Critical criteria for this category:** Pause, Recoverability.

## Brief Description

Firewall and router distribution based on FreeBSD, developed by Deciso B.V. It started in January 2015 as a fork of pfSense. The Community Edition is released twice a year (26.1 in January 2026, 26.7 in July 2026) under the 2-clause BSD license. Deciso also sells a Business Edition: a separately tested update repository, released in April and October and based on a community version, with a few extra components such as central management of several firewalls.

## Architectural Role

Network layer: perimeter firewall, router, NAT, VPN endpoint (WireGuard, OpenVPN, IPsec), DHCP and DNS resolver, intrusion detection with Suricata. Every packet between the local network and the internet passes through it.

## Telemetry and outbound connections

OPNsense sends no usage statistics by default. Firmware and plugin updates are downloaded from the mirror you choose. Crash reports are uploaded only when you submit them from System > Firmware > Reporter. The ET Pro Telemetry edition of the intrusion detection rules is a separate opt-in service; it is off by default.

## Technical Autonomy

- [x] Works without internet
- [x] Stores data locally (`config.xml`)
- [x] Does not require external accounts
- [x] Allows data export (`config.xml` backup)
- [x] Provides offline updates (installation images; mirrors can be self-hosted)

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ✅     | Stop or reboot without losing configuration |
| Exit                  | ✅     | The whole configuration is one XML file that can be read and edited outside OPNsense |
| Recoverability        | ✅     | Install from an offline image and restore `config.xml`; configuration history is kept on the device |
| Visibility            | ✅     | BSD-2-Clause, source on GitHub |
| External Dependencies | ✅     | Runs fully self-contained; update mirrors are configurable |

## Counterarguments

| Claim | Challenge | Resolution |
|-------|-----------|------------|
| Feature gating ✅ | One cron job moving to the free edition is a small change to count as an opening signal | The rule counts direction regardless of size. It is dated and documented in the release notes, so it counts; it does not change the overall direction, which stays `stable`. |
| Governance is neutral | One company, Deciso, controls the project and sells the Business Edition | That concentration is a state, noted here. It has not changed inside the window, so it is not a signal and does not count in D5. |
| D5 | The Business Edition gets tested updates that the Community Edition does not | Each Business Edition release is built on a community version with additional reliability fixes, and its extra components are listed openly. That is a standing arrangement that did not move inside the window; D5 counts only movement. |

## Configuration (Minimal)

OPNsense is installed on hardware or a virtual machine; there is no container image. After installation, keep a copy of the configuration:

- System > Configuration > Backups > Download configuration
- System > Firmware > Settings: choose the mirror, or point it at your own

## Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [pfSense CE](pfsense.md) | A3 / T2 | The original; Apache-2.0; since 2024 new installations need Netgate's online installer |
| OpenWrt | A3 / T2 | Linux router distribution; strongest on consumer routers |

---

## Trajectory

**Direction: stable**

Inside the 3-year window the license stayed BSD-2-Clause and Deciso stayed in control. Release 26.7 (July 2026) moved one function from the Business Edition into the Community Edition. One opening signal is not enough for `opening`, which needs two.

**Signal assessment:**

| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | BSD-2-Clause; unchanged |
| Feature gating | ✅ | 26.7 (July 2026): the LDAP cleanup sync job from the Business Edition was open-sourced |
| Self-hosting | ➖ | Offline installation images and self-hosted mirrors, as before |
| Governance | ➖ | Deciso controls the project; unchanged |

---

## Sources

- **Website:** https://opnsense.org
- **Documentation:** https://docs.opnsense.org
- **Repository:** https://github.com/opnsense/core
- **26.1 release notes:** https://docs.opnsense.org/releases/CE_26.1.html
- **26.7 release notes (Business Edition feature open-sourced):** https://docs.opnsense.org/releases/CE_26.7.html
- **Business Edition release schedule:** https://docs.opnsense.org/releases/BE_26.10.html
- **Crash reporter:** https://docs.opnsense.org/hardware/support.html
- **ET Pro Telemetry (opt-in):** https://shop.opnsense.com/etpro-telemetry-faq/
