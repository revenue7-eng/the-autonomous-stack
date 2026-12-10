---
parent: "Storage"
grand_parent: "Technology Catalog"
trajectory: "stable"
title: "OpenSearch"
category: "storage/database"
status: "stable"
license: "Apache-2.0"
source: "https://opensearch.org"
repository: "https://github.com/opensearch-project/OpenSearch"
documentation: "https://docs.opensearch.org"
docker_image: "opensearchproject/opensearch"
community: "https://forum.opensearch.org"
autonomy_level: "A3"
transparency_level: "T2"
depends_on: ["docker"]
optional_deps: []
depended_by: []
critical_criteria: ["Exit", "Recoverability"]
last_verified: "2026-12-10"
---

# OpenSearch

> **TAS Score: S3/3 · D5/5 · A3 / T2**
> _(A3: Pause, Exit and Recoverability all pass. T2: Apache-2.0, OSI-approved. D5: no usage reporting to a vendor, no closing signal.)_
> **Critical criteria for this category:** Exit, Recoverability.

## Brief Description

Distributed search and analytics engine with OpenSearch Dashboards as its interface. AWS forked it from Elasticsearch 7.10.2 in 2021, when Elastic left Apache-2.0, and kept it under Apache-2.0. On 16 September 2024 AWS transferred the project to the OpenSearch Software Foundation, hosted by the Linux Foundation, with AWS, SAP and Uber as premier members. The current major line is 3.x.

## Architectural Role

Storage layer: full-text search, log and metrics storage, vector search. Used as the backend of logging stacks (with Fluent Bit, Data Prepper or Logstash) and as an application search index.

## Telemetry

No usage reporting to AWS or the foundation is enabled by default. Search usage telemetry in Dashboards is off by default, and when switched on it is stored in your own cluster, not sent out.

## Technical Autonomy

- [x] Works without internet
- [x] Stores data locally
- [x] Does not require external accounts
- [x] Allows data export (documents as JSON through the search APIs; Dashboards objects as NDJSON)
- [x] Provides offline updates (packages and images can be mirrored)

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ✅     | Clean stop; cluster recovers on restart |
| Exit                  | ✅     | Every document can be read out as JSON; mappings and Dashboards saved objects export too |
| Recoverability        | ✅     | Snapshot and restore to a filesystem or S3-compatible repository |
| Visibility            | ✅     | Apache-2.0, fully auditable |
| External Dependencies | ✅     | Runs self-contained |

## Counterarguments

| Claim | Challenge | Resolution |
|-------|-----------|------------|
| Governance is neutral | AWS started the project and remains a premier member of the foundation | That concentration is a state, noted here. The change inside the window went toward a foundation, and the foundation holds the project. |
| T2 | A permissive license lets a future owner close later versions | The project now belongs to a Linux Foundation body, and no single company owns it. The risk is tracked by the Governance signal; nothing in the window points that way. |
| Trajectory: stable, not opening | Moving from AWS to a foundation is a clear opening move | One opening signal is not enough for `opening`, which needs two. The Governance signal is ✅. |

## Configuration (Minimal)

```yaml
services:
  opensearch:
    image: opensearchproject/opensearch:3
    environment:
      - discovery.type=single-node
      - OPENSEARCH_INITIAL_ADMIN_PASSWORD=Change-me-1!
    volumes:
      - os_data:/usr/share/opensearch/data
    ports:
      - "9200:9200"

volumes:
  os_data:
```

## Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [Elasticsearch](elasticsearch.md) | A3 / T2 | The original; AGPL-3.0 source option since 2024, binaries under the Elastic License |
| [Loki](loki.md) | A3 / T2 | For logs only; indexes labels, not content, so it is much lighter |
| Meilisearch | A3 / T2 | Application search; MIT core |

---

## Trajectory

**Direction: stable**

Inside the 3-year window AWS moved OpenSearch to a Linux Foundation body (September 2024). That is one opening signal; the license stayed Apache-2.0 and no features moved between tiers.

**Signal assessment:**

| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | Apache-2.0 since the fork; unchanged |
| Feature gating | ➖ | No paid tier in the project |
| Self-hosting | ➖ | Self-hosting works as before |
| Governance | ✅ | Control moved from AWS to the OpenSearch Software Foundation (Linux Foundation), 16 September 2024 |

---

## Sources

- **Website:** https://opensearch.org
- **Documentation:** https://docs.opensearch.org
- **Repository:** https://github.com/opensearch-project/OpenSearch
- **Docker image:** opensearchproject/opensearch
- **Foundation launch (Linux Foundation, 16 September 2024):** https://www.linuxfoundation.org/press/linux-foundation-announces-opensearch-software-foundation-to-foster-open-collaboration-in-search-and-analytics
- **Search telemetry (off by default):** https://opensearch.org/docs/dashboards/search-telemetry/
