---
nav_exclude: false
title: "Grafana"
category: "observability/dashboards"
status: "stable"
license: "AGPL-3.0"
source: "https://grafana.com"
repository: "https://github.com/grafana/grafana"
documentation: "https://grafana.com/docs/grafana/latest/"
docker_image: "https://hub.docker.com/r/grafana/grafana"
community: "https://community.grafana.com"
autonomy_level: "A3"
transparency_level: "T2"
depends_on: ["docker"]
optional_deps: ["prometheus"]
depended_by: []
critical_criteria: ["Recoverability"]
trajectory: "stable"
parent: Technology Catalog
nav_order: 99
last_verified: "2026-12-10"
---

# Grafana

> **TAS Score: S3/3 -- D3/5** -- A3 / T2
> D3 (not D5): usage reporting to Grafana Labs is enabled by default and must be explicitly disabled (D1 Personalisation); preinstalled plugins update themselves on startup without an administrator's action (D2 Urgency: auto-updates without user consent).
> **Critical criteria for this category:** Recoverability.


## Brief Description

Open-source observability and data visualisation platform. Dashboards for metrics, logs, and traces from Prometheus, InfluxDB, Loki, Elasticsearch, and dozens of other sources. The standard for infrastructure monitoring dashboards.

## Architectural Role

Observability layer: visualisation and alerting on top of metrics and log sources. Pairs with Prometheus for metrics, Loki for logs, Tempo for traces. Does not store data itself -- connects to data sources.

## Technical Autonomy

- ✅ Works without internet (after initial setup; connects to local data sources). By default it still tries to reach Grafana Labs servers, see [Telemetry and outbound connections](#telemetry-and-outbound-connections)
- ✅ Stores data locally (dashboards, users, alert rules in SQLite or PostgreSQL)
- ✅ Does not require external accounts
- ✅ Allows data export (dashboards exportable as JSON; provisioning via config files)
- ✅ Provides offline updates (manual upgrade via packages or Docker)

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
| --------------------- | ------ | -------- |
| Pause                 | Yes    | Service can be stopped; dashboards and config persist on disk. |
| Exit                  | Yes    | Dashboards are JSON, exportable and portable. Data lives in external sources you control. |
| Recoverability        | Yes    | Database backups; dashboard versioning built in; provisioning from config files enables reproducible setup. |
| Visibility            | Yes    | Open source (AGPL-3.0), fully auditable. |
| External Dependencies | Yes    | No mandatory external services. Grafana Cloud exists but is optional. Several default outbound connections to Grafana Labs, all can be switched off. |

## Telemetry and outbound connections

Checked against `conf/defaults.ini` and `pkg/setting/setting_plugins.go` in the Grafana repository, December 2026. With default settings Grafana contacts Grafana Labs in these ways:

| What | Default | Where it goes | Switch |
|------|---------|---------------|--------|
| Usage reporting (instance, dashboard and error counters, every 24 hours) | on | `stats.grafana.org` | `[analytics] reporting_enabled = false` |
| Grafana update check | on | `grafana.com/api/grafana/versions/stable` | `[analytics] check_for_updates = false` |
| Plugin update check | on | `grafana.com` | `[analytics] check_for_plugin_updates = false` |
| Plugin preinstall at startup: about twenty Grafana Labs plugins (Drilldown apps, Advisor, several data sources) are downloaded if missing | on | `grafana.com` plugin catalog | `[plugins] preinstall_disabled = true`, or remove single plugins with `disable_plugins` |
| Auto-update of preinstalled plugins without a pinned version on startup | on | `grafana.com` plugin catalog | `[plugins] preinstall_auto_update = false` |
| Plugin signature public key, refreshed every 10 days | on | Grafana Labs | `[plugins] public_key_retrieval_disabled = true` |
| News feed on the home page | on | Grafana Labs | `[news] news_feed_enabled = false` |
| "Publish to snapshots.raintank.io" sharing option (sends dashboard data only when a user clicks it) | on | `snapshots.raintank.io` | `[snapshots] external_enabled = false` |

Browser analytics (Google Analytics, Rudderstack, Application Insights, PostHog) are off unless you set an ID or key.

Without network access the checks fail and Grafana keeps working. The preinstall and auto-update defaults matter most for autonomy: a restart can change installed plugin code without an administrator's action. Pin versions in `preinstall` or turn auto-update off if you need a fixed state. Before setting `preinstall_disabled = true`, check that the data sources you use are still listed after a restart.

## Configuration (Minimal)

Example `docker-compose.yml` snippet:

```yaml
services:
  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    volumes:
      - ./grafana-data:/var/lib/grafana
    environment:
      GF_ANALYTICS_REPORTING_ENABLED: "false"
      GF_ANALYTICS_CHECK_FOR_UPDATES: "false"
      GF_ANALYTICS_CHECK_FOR_PLUGIN_UPDATES: "false"
      GF_PLUGINS_PREINSTALL_AUTO_UPDATE: "false"
      GF_NEWS_NEWS_FEED_ENABLED: "false"
      GF_SNAPSHOTS_EXTERNAL_ENABLED: "false"
    restart: unless-stopped
```

Add Prometheus as a data source after startup via the web UI or provisioning config.

## Related Recipes

* [Minimal Autonomous Server](../recipes/minimal-server.md) -- can be extended with Grafana + Prometheus for full observability.

## Alternatives

* Netdata -- real-time monitoring with built-in visualisation, less customisable
* Chronograf -- InfluxDB-specific dashboard
* Kibana -- Elasticsearch-specific, similar role but tied to Elastic stack

## Trajectory

**Direction: stable**

No signal changed direction in the last 3 years. The move from Apache 2.0 to AGPL-3.0 happened in April 2021, outside the window of [Assessment Criteria v1.2](assessment-criteria.md#trajectory-direction); AGPL-3.0 is OSI-approved and T2 is unchanged. Core dashboarding and alerting remain open. Enterprise features (SSO with some providers, fine-grained RBAC, reporting, enterprise data source plugins) stay outside the OSS edition.

One change inside the window counts in the D-score (D2 Urgency) but is not a direction signal: since October 2024 Grafana preinstalls Grafana Labs plugins by default and, in current versions, updates them on startup. Self-hosting is not restricted by it, and it can be switched off (see [Telemetry and outbound connections](#telemetry-and-outbound-connections)). Watch for features migrating from OSS to enterprise-only, and for core functions moving into plugins that are delivered only from grafana.com.

**Signal assessment:**

| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | Apache 2.0 → AGPL-3.0 in April 2021, outside the 3-year window; unchanged since. |
| Feature gating | ➖ | SSO, RBAC, reporting, and several plugins are enterprise-only and growing. |
| Self-hosting | ➖ | OSS self-hosting remains well-supported; Grafana Cloud is optional. Default plugin preinstall from grafana.com (since October 2024) is an observation, can be switched off. |
| Governance | ➖ | Grafana Labs controls direction; community contributions accepted but roadmap is corporate-driven. |

**Signal key:** ✅ opening · ➖ neutral · ⚠️ closing

## Sources

* [Website](https://grafana.com)
* [Documentation](https://grafana.com/docs/grafana/latest/)
* [Repository](https://github.com/grafana/grafana)
* [Docker image](https://hub.docker.com/r/grafana/grafana)
* [Community](https://community.grafana.com)
* [Default configuration (`conf/defaults.ini`)](https://github.com/grafana/grafana/blob/main/conf/defaults.ini)
* [Explore Logs plugin installed by default (October 2024)](https://grafana.com/whats-new/2024-10-10-explore-logs-plugin-installed-by-default/)
* [Relicensing announcement (April 2021)](https://grafana.com/licensing/)
