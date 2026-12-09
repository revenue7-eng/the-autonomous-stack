---
nav_exclude: false
trajectory: "stable"
parent: "Technology Catalog"
nav_order: 99
title: "Loki"
category: "observability/logs"
status: "stable"
license: "AGPL-3.0"
source: "https://github.com/grafana/loki"
repository: "https://github.com/grafana/loki"
documentation: "https://grafana.com/docs/loki/latest"
docker_image: "grafana/loki"
community: "https://github.com/grafana/loki/discussions"
autonomy_level: "A3"
transparency_level: "T2"
depends_on: ["docker", "grafana"]
optional_deps: ["prometheus"]
depended_by: ["grafana"]
critical_criteria: ["Exit", "Recoverability"]
last_verified: "2026-12-10"
---

# Loki

> **TAS Score: S3/3 — D4/5 · A3 / T2**
> _(D4 not D5: anonymous usage statistics are sent to Grafana Labs by default and must be explicitly disabled (D1 Personalisation). The 2021 license change is older than the 3-year window and does not count.)_
> **Critical criteria for this category:** Exit, Recoverability.

## Brief Description

Log aggregation system by Grafana Labs. Designed to work alongside Prometheus — same labels, same query patterns. Indexes only metadata (labels), not log content — making it lightweight compared to Elasticsearch. Visualised through Grafana.

## Architectural Role

Observability layer. Log storage and querying. Part of the PLG stack (Prometheus + Loki + Grafana). Promtail or Alloy collect logs from containers and systems and ship them to Loki.

## Telemetry

Loki sends anonymous usage statistics to Grafana Labs (`https://stats.grafana.org/loki-usage-report`). Reporting is on by default. The report contains an anonymous cluster ID, version and runtime data, the configured target, storage settings and aggregate ingestion and query counts. According to the documentation it does not contain log lines, label values, tenant IDs or queries.

To turn it off, set `analytics.reporting_enabled: false` in the config file or start Loki with `-reporting.enabled=false`. The Helm chart uses `loki.analytics.reporting_enabled: false`. Alloy, the recommended collector, reports usage too; its switch is `--disable-reporting`.

## Technical Autonomy

- [x] Works without internet
- [x] Stores data locally (filesystem or S3-compatible)
- [x] Does not require external accounts
- [x] Allows data export (LogQL queries, direct filesystem access)
- [ ] Provides offline updates

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ✅     | Clean stop; no permanent damage |
| Exit                  | ✅     | Log chunks stored on filesystem; queryable directly |
| Recoverability        | ✅     | Filesystem backup; stateless query layer |
| Visibility            | ✅     | AGPL-3.0, fully auditable |
| External Dependencies | ✅     | Runs self-contained. By default it also reports anonymous usage statistics to `stats.grafana.org`; without network access the report fails and Loki keeps working |

## Configuration (Minimal)

```yaml
services:
  loki:
    image: grafana/loki:latest
    command: -config.file=/etc/loki/loki-config.yaml -reporting.enabled=false
    volumes:
      - ./loki-config.yaml:/etc/loki/loki-config.yaml
      - loki_data:/loki
    ports:
      - "3100:3100"

  promtail:
    image: grafana/promtail:latest
    command: -config.file=/etc/promtail/promtail-config.yaml
    volumes:
      - ./promtail-config.yaml:/etc/promtail/promtail-config.yaml
      - /var/log:/var/log:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro

volumes:
  loki_data:
```

## Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [Prometheus](prometheus.md) | A3 / T2 | Metrics not logs — complementary, not alternative |
| Elasticsearch | A3 / T1 | Full-text search, heavier, SSPL license (not OSI) |

---

## Trajectory

**Direction: stable**

No signal changed in the last 3 years. Grafana Labs moved Loki from Apache-2.0 to AGPL-3.0 in April 2021, together with Grafana and Tempo. That is outside the window of [Assessment Criteria v1.2](assessment-criteria.md#trajectory-direction), so it does not count. AGPL-3.0 is OSI-approved, and T2 is unchanged. The self-hosted version remains fully functional; enterprise features (multi-tenancy at scale, SSO) are in Grafana Enterprise Logs and Grafana Cloud. Watch for further migration of features to the enterprise tier, consistent with the broader Grafana Labs pattern.

**Signal assessment:**

| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | Apache-2.0 → AGPL-3.0 in April 2021, outside the 3-year window; unchanged since |
| Feature gating | ➖ | Core logging features remain open; enterprise = scale + SSO |
| Self-hosting | ➖ | Self-hosting well-supported; actively developed |
| Governance | ➖ | Grafana Labs controls direction; community contributions accepted |

---

## Sources

- **Website:** https://grafana.com/oss/loki
- **Documentation:** https://grafana.com/docs/loki/latest
- **Repository:** https://github.com/grafana/loki
- **Docker image:** grafana/loki
- **Community:** https://github.com/grafana/loki/discussions
- **Usage statistics:** https://grafana.com/docs/loki/latest/configure/usage-statistics/
- **Relicensing announcement:** https://grafana.com/blog/2021/04/20/grafana-loki-tempo-relicensing-to-agplv3/
