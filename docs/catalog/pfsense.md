---
parent: "Network"
grand_parent: "Technology Catalog"
trajectory: "closing"
title: "pfSense CE"
category: "network/firewall"
status: "stable"
license: "Apache-2.0"
source: "https://www.pfsense.org"
repository: "https://github.com/pfsense/pfsense"
documentation: "https://docs.netgate.com/pfsense/en/latest/"
docker_image: "-"
community: "https://forum.netgate.com"
autonomy_level: "A3"
transparency_level: "T2"
depends_on: []
optional_deps: []
depended_by: []
critical_criteria: ["Pause", "Recoverability"]
last_verified: "2026-12-10"
---

# pfSense CE

> **TAS Score: S3/3 · D4/5 · A3 / T2**
> _(A3: Pause, Exit and Recoverability pass for a running firewall. T2: pfSense CE is Apache-2.0. D4 not D5: since 2024 new installations need Netgate's online installer, and no offline image is published for current versions (D5 Trajectory, self-hosting became harder).)_
> **Critical criteria for this category:** Pause, Recoverability.

## Brief Description

Firewall and router distribution based on FreeBSD, developed by Netgate. pfSense CE (Community Edition) is the open-source line under Apache-2.0; pfSense Plus is Netgate's closed commercial line. Netgate stopped offering free pfSense Plus for home and lab use in October 2023.

CE releases are infrequent: 2.7.2 in December 2023, then 2.8.0 in 2025 and 2.8.1 later that year. Netgate's release announcements encourage CE users to move to Plus.

## Architectural Role

Network layer: perimeter firewall, router, NAT, VPN endpoint (WireGuard, OpenVPN, IPsec), DHCP and DNS resolver. Every packet between the local network and the internet passes through it.

## Telemetry and outbound connections

When it checks for updates, pfSense contacts Netgate servers and sends the Netgate Device ID, a unique identifier of the installation, together with the software and package versions, architecture and platform. Netgate's documentation says these server logs, including the IP address, are kept for up to a year. The dashboard update check can be switched off under System > Update > Update Settings.

Automatic Configuration Backup (ACB) uploads the configuration, encrypted, to Netgate's servers. It is optional.

Since 2024, a fresh installation uses the Netgate Installer, which needs an internet connection and downloads the software from Netgate during installation.

## Technical Autonomy

- [x] Works without internet (as a running firewall)
- [x] Stores data locally (`config.xml`)
- [x] Does not require external accounts for CE
- [x] Allows data export (`config.xml` backup)
- [ ] Provides offline updates (installation and updates come from Netgate servers)

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ✅     | Stop or reboot without losing configuration |
| Exit                  | ✅     | The whole configuration is one XML file that can be read and edited outside pfSense |
| Recoverability        | ✅     | Restore `config.xml` onto a fresh installation |
| Visibility            | ✅     | Apache-2.0 source on GitHub |
| External Dependencies | ⚠️     | New installations and updates come from Netgate servers; current versions have no offline installer |

## Counterarguments

| Claim | Challenge | Resolution |
|-------|-----------|------------|
| Recoverability ✅ | Restoring after a hardware failure needs a fresh install, and that needs Netgate's online installer | The configuration restores without Netgate. Getting the system itself back depends on Netgate's servers; that is why External Dependencies is ⚠️ and the trajectory is closing. If Netgate stopped serving CE, recovery of current versions would fail. |
| D1 not counted | Every update check sends a unique device ID that Netgate logs for a year | Under the criteria a version check without usage data is not D1. The persistent ID is still a vendor-favouring default and is described above so the reader can switch the check off. |
| Trajectory: closing | The online installer is a packaging change, not a restriction | It removed the ability to install current versions without contacting the vendor, which is what the Self-hosting signal measures. |

## Configuration (Minimal)

pfSense is installed on hardware or a virtual machine; there is no container image. After installation, keep a copy of the configuration:

- Diagnostics > Backup & Restore > Download configuration as XML
- System > Update > Update Settings: disable the dashboard update check if you do not want regular contact with Netgate

## Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [OPNsense](opnsense.md) | A3 / T2 | Fork of pfSense from 2015; BSD-2-Clause; offline installation images; two community releases a year |
| OpenWrt | A3 / T2 | Linux router distribution; strongest on consumer routers |

---

## Trajectory

**Direction: closing**

Inside the 3-year window Netgate replaced the downloadable CE installation images with the Netgate Installer (public beta announced February 2024), which requires an internet connection. CE 2.8.0 and 2.8.1 have no offline installer. The end of free pfSense Plus Home+Lab (October 2023) falls just outside the window and concerns Plus only.

**Signal assessment:**

| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | Apache-2.0; unchanged |
| Feature gating | ➖ | New features appear in Plus first, but no dated move of an existing CE feature to Plus inside the window |
| Self-hosting | ⚠️ | Since 2024 a fresh installation requires Netgate's online installer; no offline image for 2.8.x |
| Governance | ➖ | Netgate controls the project; unchanged |

---

## Sources

- **Website:** https://www.pfsense.org
- **Documentation:** https://docs.netgate.com/pfsense/en/latest/
- **Repository:** https://github.com/pfsense/pfsense
- **Netgate Installer public beta (February 2024):** https://www.netgate.com/blog/public-beta-of-new-installer-for-pfsense-software
- **Installer needs an internet connection (Netgate newsletter, June 2024):** https://info.netgate.com/netgate-newsletter-june-2024
- **Contact with Netgate servers (Device ID, retention):** https://docs.netgate.com/pfsense/en/latest/general/netgate-servers.html
- **End of free Plus Home+Lab:** https://www.netgate.com/blog/addressing-changes-to-pfsense-plus-homelab
- **CE 2.8.1 release:** https://www.netgate.com/blog/netgate-releases-pfsense-community-edition-version-2.8.1
