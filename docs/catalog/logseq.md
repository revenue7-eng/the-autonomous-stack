---
nav_exclude: false
trajectory: "stable"
parent: "Technology Catalog"
nav_order: 99
title: "Logseq"
category: "applications/notes"
status: "experimental"
license: "AGPL-3.0"
source: "https://github.com/logseq/logseq"
repository: "https://github.com/logseq/logseq"
documentation: "https://docs.logseq.com"
docker_image: "-"
community: "https://discuss.logseq.com"
autonomy_level: "A3"
transparency_level: "T2"
depends_on: []
optional_deps: ["syncthing"]
depended_by: []
critical_criteria: ["Exit", "Recoverability"]
last_verified: "never"
---

# Logseq

> **TAS Score: S3/3 — D4/5 · A3 / T2**
> _(D4 not D5: community split over direction creates migration uncertainty (D3 Hidden cost). The closed sync backend of the DB version is recorded in the trajectory signals as neutral, so it does not count in D5.)_

## Brief Description

Local-first outliner and knowledge graph. Bidirectional links, Markdown files, graph visualization. No server required — works entirely on local files. Strong community plugin ecosystem.

## Architectural Role

Applications layer. Personal knowledge management with graph structure. Fully local — no Docker, no server. Files stored as plain Markdown/EDN — readable without Logseq itself.

## Technical Autonomy

- [x] Works without internet
- [x] Stores data locally
- [x] Does not require external accounts
- [x] Allows data export (Markdown files, direct filesystem access)
- [ ] Provides offline updates

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ✅     | Desktop app — no server, stop anytime |
| Exit                  | ✅     | Plain Markdown files on disk; readable without Logseq |
| Recoverability        | ✅     | Files are the backup; standard filesystem backup applies |
| Visibility            | ✅     | AGPL-3.0, fully auditable |
| External Dependencies | ✅     | Fully offline; sync via any file sync tool |

## Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [Joplin](joplin.md) | A3 / T2 | More traditional notes, self-hosted sync server |
| [Obsidian](obsidian.md) | A2 / T0 | Proprietary but local-first; larger plugin ecosystem |

---

## Trajectory

**Direction: stable**

_Recomputed under [Assessment Criteria v1.2](assessment-criteria.md#trajectory-direction): only changes in the last 3 years count. The text below is background and may describe older events._

In 2023–2024 Logseq announced a major architectural shift — a new "DB version" moving from plain Markdown files to a proprietary database format. This split the community: the DB version offers better performance but breaks the plain-file philosophy that made Logseq attractive. The sync backend for DB version is not self-hostable. The current file-based version remains AGPL-3.0 and functional, but its long-term maintenance status is uncertain as development focus shifts to DB.

**Signal assessment:**

| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | AGPL-3.0; no changes to current version |
| Feature gating | ➖ | New paid sync for the DB version; the open core keeps all existing features. |
| Self-hosting | ➖ | Current file version: fully self-hosted. DB version sync: not self-hostable |
| Governance | ➖ | VC-backed (Logseq Inc.). DB and Markdown versions are being merged into one open-source app. |

---

## Sources

- **Website:** https://logseq.com
- **Documentation:** https://docs.logseq.com
- **Repository:** https://github.com/logseq/logseq
- **Docker image:** — (desktop app only)
- **Community:** https://discuss.logseq.com
