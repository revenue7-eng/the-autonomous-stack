---
parent: "Storage"
grand_parent: "Technology Catalog"
trajectory: "mixed"
title: "Redis"
category: "storage/cache"
status: "stable"
license: "AGPL-3.0 / RSALv2 / SSPLv1"
source: "https://github.com/redis/redis"
repository: "https://github.com/redis/redis"
documentation: "https://redis.io/docs"
docker_image: "redis"
community: "https://discord.gg/redis"
autonomy_level: "A3"
transparency_level: "T2"
depends_on: ["docker"]
optional_deps: ["prometheus"]
depended_by: []
critical_criteria: ["Exit", "Recoverability"]
last_verified: "never"
---

# Redis

> **TAS Score: S3/3 · D4/5 · A3 / T2**
> _(T2: since Redis 8 (May 2025) Redis Open Source can be used under AGPL-3.0, an OSI-approved license, as one of three license options. A3: Pause, Exit and Recoverability all pass; the earlier A2 lowered autonomy because of the license, which belongs on the T axis. D4 not D5: D5 Trajectory, the license became more restrictive in March 2024, inside the last 3 years.)_
> **Critical criteria for this category:** Exit, Recoverability.

## Why the score changed

Redis was BSD-3-Clause until March 2024, when Redis Ltd. moved it to RSALv2 / SSPLv1. Neither is OSI-approved, so Redis dropped to T1, and the community forked it as Valkey (Linux Foundation, BSD-3-Clause).

In May 2025 Redis 8 added AGPL-3.0 as a third license option and moved the Redis Stack features (JSON, time series, query engine) into the open core. With an OSI-approved option available, Redis is T2 again.

The autonomy level was also corrected, from A2 to A3. All three structural tests pass, and under the mechanical aggregation table that is A3 with no exceptions. The license affects the T level, not the A level.

## Brief Description

In-memory data structure store. Used as cache, message broker, and session store. Extremely fast. Since Redis 8 (May 2025), Redis Open Source is available under AGPL-3.0, alongside RSALv2 and SSPLv1. **Valkey**, the Linux Foundation fork from 2024, remains BSD-3-Clause.

## Architectural Role

Storage layer. In-memory cache and message broker. Used by many applications for session storage, rate limiting, pub/sub. Often a dependency rather than a standalone service.

## Technical Autonomy

- [x] Works without internet
- [x] Stores data locally (optional persistence)
- [x] Does not require external accounts
- [x] Allows data export (RDB snapshot, AOF log)
- [ ] Provides offline updates

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ✅     | Clean stop; optional persistence |
| Exit                  | ✅     | RDB/AOF export; data can be copied key by key with any Redis client. RDB files from Redis 7.4 and later do not load into Valkey |
| Recoverability        | ✅     | RDB snapshot backup |
| Visibility            | ✅     | Full source; AGPL-3.0 option since Redis 8 |
| External Dependencies | ✅     | Runs fully self-contained |

## Autonomous Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [Valkey](valkey.md) | A3 / T2 | Linux Foundation fork; BSD-3-Clause; same wire protocol, shares RDB/AOF formats up to Redis 7.2 |
| KeyDB | A3 / T2 | BSD-3-Clause fork; multithreaded |

---

## Trajectory

**Direction: mixed**

Both movements fall inside the last 3 years. In March 2024 the license left OSI and the community forked the project as Valkey. In May 2025 Redis 8 returned to an OSI-approved option and moved the Stack features into the open core. Across the window the license is OSI-approved at both ends, so License is neutral; the feature move counts as opening and the forced fork as closing. Valkey remains a BSD-licensed, wire-compatible alternative.

**Signal assessment:**

| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | BSD-3-Clause → RSALv2/SSPLv1 in March 2024; AGPL-3.0 added as an option from Redis 8 (May 2025). OSI-approved at both ends of the window. |
| Feature gating | ✅ | Redis Stack features (JSON, time series, query engine) moved into the AGPL core in Redis 8 (May 2025). |
| Self-hosting | ➖ | Self-hosting works as before; no cloud dependency added. |
| Governance | ⚠️ | Community fork Valkey (March 2024), forced by Redis Ltd.'s license change; Redis Ltd. still controls direction |

---

## Sources

- **Website:** https://redis.io
- **Documentation:** https://redis.io/docs
- **Repository:** https://github.com/redis/redis
- **Docker image:** redis
- **Valkey fork:** https://github.com/valkey-io/valkey
- **Licenses:** https://redis.io/community/licenses/
- **AGPL announcement:** https://redis.io/blog/agplv3/
