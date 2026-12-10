---
parent: "Storage"
grand_parent: "Technology Catalog"
trajectory: "stable"
title: "Valkey"
category: "storage/cache"
status: "stable"
license: "BSD-3-Clause"
source: "https://valkey.io"
repository: "https://github.com/valkey-io/valkey"
documentation: "https://valkey.io/docs/"
docker_image: "valkey/valkey"
community: "https://github.com/valkey-io/valkey/discussions"
autonomy_level: "A3"
transparency_level: "T2"
depends_on: ["docker"]
optional_deps: ["prometheus"]
depended_by: []
critical_criteria: ["Exit", "Recoverability"]
last_verified: "2026-12-10"
---

# Valkey

> **TAS Score: S3/3 · D5/5 · A3 / T2**
> _(A3: Pause, Exit and Recoverability all pass. T2: BSD-3-Clause, OSI-approved. D5: no usage reporting, no closing signal. Valkey was first released in 2024, so it has no direction of its own yet.)_
> **Critical criteria for this category:** Exit, Recoverability.

## Brief Description

In-memory key-value store: cache, session store, message broker. Valkey is the community fork of Redis 7.2.4, created in March 2024 under the Linux Foundation after Redis Ltd. moved Redis to RSALv2 / SSPLv1. It keeps the Redis wire protocol, so existing Redis clients connect unchanged. Backed by AWS, Google Cloud, Oracle, Ericsson and others; current major line is 9.x.

## Architectural Role

Storage layer. Drop-in replacement for [Redis](redis.md) in caching, rate limiting, pub/sub and queues. Usually a dependency of another application rather than a service people use directly.

## Telemetry

Valkey does not report usage to the project or to any vendor. It makes no outbound connections unless you configure replication or cluster peers.

## Technical Autonomy

- [x] Works without internet
- [x] Stores data locally (optional persistence)
- [x] Does not require external accounts
- [x] Allows data export (RDB snapshot, AOF log)
- [x] Provides offline updates (packages or container images can be mirrored)

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ✅     | Clean stop; persistence is optional |
| Exit                  | ✅     | RDB and AOF files compatible with Redis OSS 7.2 and earlier; data can also be copied key by key with any Redis client |
| Recoverability        | ✅     | Restore from an RDB snapshot or replay the AOF log |
| Visibility            | ✅     | BSD-3-Clause, fully auditable |
| External Dependencies | ✅     | Runs fully self-contained |

## Counterarguments

| Claim | Challenge | Resolution |
|-------|-----------|------------|
| Exit ✅ | RDB files written by Redis 7.4 and later do not load into Valkey, and Valkey's newer files are not guaranteed to load into Redis 8 | The shared baseline is Redis OSS 7.2. For newer versions, move data at the key level (any Redis client, or replication from a 7.2-compatible node). The data itself is never locked in a format only one vendor can read. |
| T2 | A permissive license lets a future owner close later versions, which is how Redis itself closed | Valkey is hosted by the Linux Foundation, not owned by one company. The risk exists for any permissively licensed project and is tracked by the Governance signal; nothing in the window points that way. |
| Trajectory: stable | The project is too young to have a direction | Correct, and that is what `stable` means here: a first release is ➖ on every signal (evidence rule 4). |

## Configuration (Minimal)

```yaml
services:
  valkey:
    image: valkey/valkey:9
    command: valkey-server --appendonly yes
    volumes:
      - valkey_data:/data
    ports:
      - "6379:6379"

volumes:
  valkey_data:
```

## Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [Redis](redis.md) | A3 / T2 | The original. AGPL-3.0 option since Redis 8 (May 2025), alongside RSALv2 and SSPLv1 |
| KeyDB | A3 / T2 | BSD-3-Clause fork; multithreaded |

---

## Trajectory

**Direction: stable**

Valkey's first release was in 2024, inside the 3-year window, so it has no earlier state to compare against (evidence rule 4). Since then the license has stayed BSD-3-Clause and governance has stayed with the Linux Foundation. The fork exists because of a closing move by Redis Ltd.; that move is counted on the [Redis](redis.md) card, not here.

**Signal assessment:**

| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | BSD-3-Clause since the first release (2024); unchanged |
| Feature gating | ➖ | No paid tier |
| Self-hosting | ➖ | Self-hosting is the only mode; unchanged |
| Governance | ➖ | Linux Foundation project since the fork (March 2024); unchanged |

---

## Sources

- **Website:** https://valkey.io
- **Documentation:** https://valkey.io/docs/
- **Repository:** https://github.com/valkey-io/valkey
- **Docker image:** valkey/valkey
- **Migration from Redis (compatibility matrix):** https://valkey.io/topics/migration/
- **Valkey 9.2 announcement (Linux Foundation, November 2026):** https://www.linuxfoundation.org/press/valkey-9.2-lowers-cost-of-ai-workloads-on-existing-infrastructure-alongside-new-distributed-kv-caching-capability
