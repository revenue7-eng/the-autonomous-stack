---
parent: "Storage"
grand_parent: "Technology Catalog"
trajectory: "stable"
title: "Elasticsearch"
category: "storage/database"
status: "stable"
license: "AGPL-3.0 / SSPL-1.0 / ELv2"
source: "https://www.elastic.co/elasticsearch"
repository: "https://github.com/elastic/elasticsearch"
documentation: "https://www.elastic.co/docs"
docker_image: "docker.elastic.co/elasticsearch/elasticsearch"
community: "https://discuss.elastic.co"
autonomy_level: "A3"
transparency_level: "T2"
depends_on: ["docker"]
optional_deps: []
depended_by: []
critical_criteria: ["Exit", "Recoverability"]
last_verified: "2026-12-10"
---

# Elasticsearch

> **TAS Score: S3/3 · D4/5 · A3 / T2**
> _(A3: Pause, Exit and Recoverability all pass. T2: since 2024 the source of Elasticsearch and Kibana can be used under AGPL-3.0, an OSI-approved license, as one of three options. D4 not D5: Kibana sends usage statistics to Elastic by default and they must be switched off (D1 Personalisation).)_
> **Critical criteria for this category:** Exit, Recoverability.

## Brief Description

Distributed search and analytics engine, usually run with Kibana as its interface. Elasticsearch was Apache-2.0 until 2021, when Elastic moved it to a choice of SSPL and the Elastic License (version 7.11). In August 2024 Elastic announced AGPL-3.0 as a third option for the source code, effective from version 8.16. The binaries and container images Elastic publishes remain under the Elastic License 2.0; AGPL applies to the source.

The 2021 change led AWS to fork version 7.10 as [OpenSearch](opensearch.md).

## Architectural Role

Storage layer: full-text search, log and metrics storage, vector search. Often the backend of a logging stack (with Logstash or Beats and Kibana) or the search index of an application.

## Telemetry

Kibana collects usage statistics and sends them to Elastic (`telemetry.elastic.co`) by default. If the server cannot reach the endpoint, Kibana falls back to sending from the user's browser. To turn it off, set `telemetry.optIn: false` in `kibana.yml`; to stop users from turning it back on, also set `telemetry.allowChangingOptInStatus: false`.

## Technical Autonomy

- [x] Works without internet
- [x] Stores data locally
- [x] Does not require external accounts (the free tier runs without registration)
- [x] Allows data export (documents as JSON through the search APIs; Kibana objects as NDJSON)
- [x] Provides offline updates (packages and images can be mirrored)

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ✅     | Clean stop; cluster recovers on restart |
| Exit                  | ✅     | Every document can be read out as JSON (point-in-time search with `search_after`); mappings and Kibana saved objects export too |
| Recoverability        | ✅     | Snapshot and restore to a filesystem or S3-compatible repository |
| Visibility            | ✅     | Source public; AGPL-3.0 option since 2024 |
| External Dependencies | ✅     | Runs self-contained. Kibana reports usage to Elastic by default; without network access the report fails and Kibana keeps working |

## Counterarguments

| Claim | Challenge | Resolution |
|-------|-----------|------------|
| T2 | The binaries and images almost everyone installs are under the Elastic License 2.0, not AGPL | T measures whether the source is available under an OSI-approved license, and it is. Whoever needs AGPL terms can build from source. The same rule gives [Redis](redis.md) T2. The gap between source and binary license is noted here so the reader knows what they actually download. |
| Exit ✅ | Snapshots can only be restored into Elasticsearch, and OpenSearch cannot restore snapshots from current Elasticsearch versions | Snapshots are the recovery path. The exit path is the documents themselves, which leave as JSON and can be indexed by OpenSearch or any other engine. |
| Trajectory: stable, not opening | Returning to an OSI license is a clear opening move | One opening signal is not enough for `opening`, which needs two (see the asymmetric thresholds in the criteria). The License signal is ✅. |

## Configuration (Minimal)

```yaml
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:9.4.2
    environment:
      - discovery.type=single-node
      - ELASTIC_PASSWORD=change-me
    volumes:
      - es_data:/usr/share/elasticsearch/data
    ports:
      - "9200:9200"

volumes:
  es_data:
```

In `kibana.yml`:

```yaml
telemetry.optIn: false
telemetry.allowChangingOptInStatus: false
```

## Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [OpenSearch](opensearch.md) | A3 / T2 | Apache-2.0 fork of 7.10; Linux Foundation since September 2024 |
| [Loki](loki.md) | A3 / T2 | For logs only; indexes labels, not content, so it is much lighter |
| Meilisearch | A3 / T2 | Application search; MIT core |

---

## Trajectory

**Direction: stable**

In August 2024, inside the 3-year window, Elastic added AGPL-3.0 as a license option for the source, three years after leaving Apache-2.0. That is one opening signal. Elastic still controls the project and its distributions, and nothing moved between the free and paid tiers in a way that can be dated.

**Signal assessment:**

| Signal | Status | Evidence |
|--------|--------|----------|
| License | ✅ | SSPL-1.0 / ELv2 only → AGPL-3.0 added as a third option (announced 29 August 2024, effective from 8.16) |
| Feature gating | ➖ | Paid features (machine learning, advanced security) were gated before the window; no dated movement inside it |
| Self-hosting | ➖ | Self-hosting works as before |
| Governance | ➖ | Elastic controls the project; unchanged |

---

## Sources

- **Website:** https://www.elastic.co/elasticsearch
- **Documentation:** https://www.elastic.co/docs
- **Repository:** https://github.com/elastic/elasticsearch
- **Docker image:** docker.elastic.co/elasticsearch/elasticsearch
- **Licensing FAQ:** https://www.elastic.co/pricing/faq/licensing
- **AGPL announcement (Business Wire, 29 August 2024):** https://www.businesswire.com/news/home/20240829537786/en/Elastic-Announces-Open-Source-License-for-Elasticsearch-and-Kibana-Source-Code
- **Binaries stay under ELv2 (Elastic staff answer):** https://discuss.elastic.co/t/elasticsearch-binaries-and-images-be-coverd-by-the-agpl-license/367084
- **Kibana telemetry settings:** https://www.elastic.co/docs/reference/kibana/configuration-reference/telemetry-settings
