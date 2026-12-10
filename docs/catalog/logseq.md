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
> **Critical criteria for this category:** Exit, Recoverability.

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

No signal changed in the last 3 years according to the trajectory signals; the DB version is recorded there as neutral.

Background: in 2023 and 2024 Logseq announced a DB version that stores notes in a database instead of plain Markdown files. Its sync backend is not self-hostable, and the change split the community. The file-based version remains AGPL-3.0; the two versions are being merged into one open-source app.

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
