---
nav_exclude: false
trajectory: "closing"
parent: "Technology Catalog"
nav_order: 99
title: "Netdata"
category: "observability/monitoring"
status: "stable"
license: "GPL-3.0"
source: "https://github.com/netdata/netdata"
repository: "https://github.com/netdata/netdata"
documentation: "https://learn.netdata.cloud"
docker_image: "netdata/netdata"
community: "https://community.netdata.cloud"
autonomy_level: "A3"
transparency_level: "T2"
depends_on: ["docker"]
optional_deps: ["prometheus", "grafana"]
depended_by: []
critical_criteria: ["External Dependencies"]
last_verified: "never"
---

# Netdata

> **TAS Score: S3/3 — D2/5 · A3 / T2**
> _(D2 not D5: three concerns. D1 Personalisation: anonymous usage statistics are collected by default, and the dashboard loads PostHog, Google Tag Manager, Reo.dev and Sentry unless you opt out. D4 Transparency fragility: defaults favour the vendor, with telemetry on and the dashboard signing in through Netdata Cloud. D5 Trajectory: since v2.0 (2024) the local dashboard is limited to 5 nodes.)_

## Brief Description

Real-time performance monitoring with zero configuration. Auto-detects hundreds of applications and services. 1-second granularity. Built-in dashboards, ML-based anomaly detection. Lightweight agent runs on any Linux system.

## Architectural Role

Observability layer. Real-time monitoring focused on individual nodes. Can run standalone (per-node dashboard) or feed into Prometheus/Grafana for fleet-wide visibility.

## Technical Autonomy

- [x] Works without internet
- [x] Stores data locally
- [x] Does not require external accounts
- [x] Allows data export (Prometheus endpoint, OpenMetrics)
- [ ] Provides offline updates

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ✅     | Clean stop, no permanent damage |
| Exit                  | ✅     | Prometheus endpoint; data exportable |
| Recoverability        | ✅     | Agent is stateless; config-as-code |
| Visibility            | ✅     | GPL-3.0, fully auditable |
| External Dependencies | ⚠️     | Cloud connectivity and telemetry enabled by default; requires explicit opt-out |

## Configuration (Minimal)

```yaml
services:
  netdata:
    image: netdata/netdata:latest
    pid: host
    network_mode: host
    cap_add:
      - SYS_PTRACE
      - SYS_ADMIN
    security_opt:
      - apparmor:unconfined
    volumes:
      - ./netdataconfig:/etc/netdata
      - netdatalib:/var/lib/netdata
      - netdatacache:/var/cache/netdata
      - /:/host/root:ro,rslave
      - /etc/passwd:/host/etc/passwd:ro
      - /etc/group:/host/etc/group:ro
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
    environment:
      - DO_NOT_TRACK=1  # disable telemetry

volumes:
  netdatalib:
  netdatacache:
```

## Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [Prometheus](prometheus.md) | A3 / T2 | Pull-based metrics, better for fleet monitoring |
| [Zabbix](zabbix.md) | A3 / T2 | Enterprise-grade, heavier, more configurable |
| [Uptime Kuma](uptime-kuma.md) | A3 / T2 | Simpler — uptime/availability only |

---

## Trajectory

**Direction: closing**

_Recomputed under [Assessment Criteria v1.2](assessment-criteria.md#trajectory-direction): only changes in the last 3 years count. The text below is background and may describe older events._

Netdata launched Netdata Cloud in 2020 and has been increasingly integrating the agent with cloud features. Since 2022, the agent ships with cloud connectivity and telemetry enabled by default — requiring explicit opt-out. New features (alert notification routing, dashboards) are being developed cloud-first. The GPL-3.0 core remains open, but the default experience is pushing toward cloud dependency.

**Signal assessment:**

| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | GPL-3.0; no changes |
| Feature gating | ⚠️ | Since v2.0 (2024) the local Agent dashboard is limited to 5 nodes, the same limit as the Netdata Cloud Community plan. |
| Self-hosting | ⚠️ | Since v2.0 (2024) the default dashboard requires sign-in through Netdata Cloud; the unauthenticated older dashboard remains only as a fallback. |
| Governance | ➖ | VC-backed; commercial focus on Netdata Cloud growing |

---

## Sources

- **Website:** https://www.netdata.cloud
- **Documentation:** https://learn.netdata.cloud/docs/netdata-agent
- **Repository:** https://github.com/netdata/netdata
- **Docker image:** netdata/netdata
- **Community:** https://community.netdata.cloud
