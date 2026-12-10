---
title: "Assessment Criteria (Formal)"
parent: Technology Catalog
nav_order: 2
---

# Assessment Criteria — Formal Specification

This document defines the **testable criteria** behind every TAS score. Two independent evaluators following this checklist should arrive at the same rating.

If they don't — the checklist needs fixing, not the evaluators.

---

## What TAS Measures

TAS measures **autonomy** — how much you control your data and infrastructure. Not quality. Not security. Not usability. A tool can be excellent and score A0 (Gmail). A tool can be maximally secure and score A0 (Briar — no export by design). A low score is not a criticism. It is a measurement of one specific thing: can you stop it, leave with your data, and roll back?

---

## Design Principles

1. Every criterion is a **yes/no question about an observable fact**, not an opinion.
2. "Partial" is not a judgment call — it is a **defined list of specific cases**.
3. The aggregation table is **mechanical** — no overrides, no "but in context…".
4. Every assessment declares its **evaluation context** — results are only comparable within the same context.
5. **A0 is not "bad"** — it means the tool does not give you control over your data portability. This may be an intentional design choice.

---

## Evaluation Context (Required)

Every assessment MUST declare its context. Assessments are only comparable within the same context.

```
Context:
  deployment: self-hosted / managed-hosted / SaaS
  scale: single-user / team / enterprise
  platform: Docker / bare metal / mobile app / desktop app
```

**Default context** (used when not specified): `self-hosted · single-user · Docker`.

A technology may have different ratings under different contexts. For example, Nextcloud self-hosted is A3; Nextcloud via a hosting provider may be A2 or A1 depending on what the provider controls.

---

## Autonomy Level (A0–A3)

### S1: Pause

> If you stop the software right now, is your data intact and the service resumable?

| # | Test | Yes | No |
|---|------|-----|----|
| 1a | Can you stop the process without a special shutdown procedure? | `Ctrl+C`, `docker stop`, close app — works cleanly | Requires multi-step graceful shutdown or data is corrupted |
| 1b | After stopping, is all user data still on disk? | Data persists in files or database on local storage | Data exists only in memory, or only on a remote server you don't control |
| 1c | Can you restart and continue with the same data? | Restart → same state, no re-registration, no re-download | Requires re-registration, re-authentication with external service, or data is gone |

**Scoring:**

| Result | When |
|--------|------|
| **Yes** | All three (1a, 1b, 1c) pass |
| **Partial-P1**: restart requires re-sync | 1a and 1b pass, but 1c requires re-syncing data from peers/server (data is not lost, but not immediately available) |
| **Partial-P2**: restart requires re-authentication | 1a and 1b pass, but 1c requires re-login to a local account (not an external service) |
| **No** | 1a fails (stopping corrupts data), OR 1b fails (data not on local disk) |

### S2: Exit

> Can you leave this service and take all your data with you?

| # | Test | Yes | No |
|---|------|-----|----|
| 2a | Is there a documented export mechanism? | CLI command, API endpoint, or "copy the files" — documented | No export exists, or only "contact support" |
| 2b | Does the export include ALL user-generated data? | Messages, files, settings, history, media — everything the user created | Some user data is not exportable (e.g., messages exist but can't be exported) |
| 2c | Is the export format documented and non-proprietary? | JSON, CSV, SQL, standard media formats (JPEG, MP4), open standards (CalDAV, VCF, OPML) | Proprietary binary format, or encrypted format only this software can read |
| 2d | Can at least one other tool consume the export? | Another tool/service can import or read the exported data | Export exists but no other tool can use it |

**Scoring:**

| Result | When |
|--------|------|
| **Yes** | All four (2a, 2b, 2c, 2d) pass |
| **Partial-E1**: export exists but format is proprietary | 2a passes, 2b passes, but 2c fails — export is in a format only this software reads |
| **Partial-E2**: export exists but incomplete | 2a passes, but 2b fails — some user data cannot be exported |
| **Partial-E3**: export format is open but no importer exists | 2a, 2b, 2c pass, but 2d fails — format is standard but no alternative tool actually imports it yet |
| **No** | 2a fails — no export mechanism exists |

### S3: Recoverability

> If something goes wrong, can you go back to a previous state?

| # | Test | Yes | No |
|---|------|-----|----|
| 3a | Can the data be backed up with built-in tools or standard file copy? | Built-in backup command, or data is plain files that `cp`/`rsync` can copy | No backup mechanism; requires vendor; data is in opaque internal format |
| 3b | Can you restore from backup to a fully working state? | Documented restore procedure; tested and produces working instance | Backup exists but restore is undocumented, untested, or fails |
| 3c | Does restore give back ALL user data? | All data, settings, configuration. Sessions/tokens regenerated (expected and acceptable). | Some user-created data permanently lost after restore |

**Scoring:**

| Result | When |
|--------|------|
| **Yes** | All three (3a, 3b, 3c) pass |
| **Partial-R1**: backup works but restore loses some settings | 3a passes, 3b passes, but 3c fails — user data is intact but some configuration must be manually recreated |
| **Partial-R2**: backup requires downtime or special mode | 3a requires stopping the service first (not hot-backupable), 3b and 3c pass |
| **No** | 3a fails — no way to back up the data |

---

### Autonomy Level — Aggregation Table

This table is **mechanical**. No overrides. No judgment notes. No "but in context…".

| S1 Pause | S2 Exit | S3 Recovery | Level |
|----------|---------|-------------|-------|
| Yes | Yes | Yes | **A3** |
| Yes | Yes | Partial-R* | **A2** |
| Yes | Partial-E3 | Yes | **A3** |
| Yes | Partial-E3 | Partial-R* | **A2** |
| Yes | Partial-E1 | any | **A2** |
| Yes | Partial-E2 | any | **A2** |
| Partial-P* | Yes | Yes | **A2** |
| Partial-P* | Yes | Partial-R* | **A1** |
| Partial-P* | Partial-E* | any | **A1** |
| No | any | any | **A0** |
| any | No | any | **A0** |

**Reading the table:**

- `Partial-E3` (format is open but no importer) is the mildest Exit limitation — it preserves A3 when combined with Yes on the others, because the data is portable even if no tool imports it yet.
- `Partial-E1` (proprietary format) and `Partial-E2` (incomplete export) are harder limitations — they cap at A2.
- `No` on any criterion is A0. No exceptions.

---

## Transparency Level (T0–T2)

| Test | T2 | T1 | T0 |
|------|----|----|-----|
| Is the source code publicly available? | Yes | No | No |
| Is the license OSI-approved? (MIT, Apache-2.0, GPL, AGPL, MPL) | Yes | N/A | N/A |
| Is the architecture publicly documented? | Yes | Yes | No |

**T2** = source code public + OSI-approved license.
**T1** = architecture documented but code closed, OR code available under non-OSI license (BSL, SSPL, Sustainable Use).
**T0** = neither code nor architecture publicly documented.

**Edge cases:**

- BSL-1.1 → **T1** (not OSI-approved)
- SSPL → **T1**
- Source-available with "no production use" clause → **T1**
- AGPL-3.0 → **T2** (it IS OSI-approved)

---

## Diagnostic Score (D1–D5)

Each diagnostic question has **specific observable indicators**. Answer ⚠️ (concern) if ANY indicator in the list is present.

### D1: Personalisation

> Does this service build a behavioural model of you?

| ⚠️ Concern present if: | ✅ Clean if: |
|-------------------------|-------------|
| Collects usage analytics beyond crash reports | No analytics, or opt-in only with no default |
| Has recommendation engine based on behaviour | No recommendations, or purely local |
| Tracks browsing, reading, or viewing patterns | No tracking |
| Requires identity verification (phone number, ID) | Anonymous usage possible |

### D2: Urgency

> Does this service pressure you to act before you're ready?

| ⚠️ Concern present if: | ✅ Clean if: |
|-------------------------|-------------|
| Sends push notifications you didn't explicitly request | Silent by default |
| Has countdown timers or expiring offers | No time pressure |
| Auto-updates without user consent | User controls update timing |
| Requires action within a deadline or data is lost | No deadlines |

### D3: Hidden cost

> What do you pay besides money?

| ⚠️ Concern present if: | ✅ Clean if: |
|-------------------------|-------------|
| Free tier subsidized by advertising | No ads |
| Requires sharing data with third parties | No third-party data sharing |
| Lock-in via proprietary formats or protocols | Standard formats |
| Identity cost: requires real name, phone number, or credit card | Anonymous or pseudonymous use possible |

### D4: Transparency fragility

> Would you still use it if you saw exactly how it works?

| ⚠️ Concern present if: | ✅ Clean if: |
|-------------------------|-------------|
| Business model depends on user not understanding data collection | Business model transparent |
| Dark patterns in UI (e.g., hard-to-find unsubscribe) | UI is straightforward |
| Terms of service contain surprising clauses | ToS is readable and unsurprising |
| Default settings favour the vendor, not the user | Defaults favour user privacy |

### D5: Trajectory

> Is this project moving toward openness — or away from it?

| ⚠️ Concern present if: | ✅ Clean if: |
|-------------------------|-------------|
| License changed to more restrictive in last 3 years | License unchanged or became more permissive |
| Features moved from free to paid tier | All features remain available |
| Self-hosting became harder in recent versions | Self-hosting maintained or improved |
| Governance changed in the last 3 years: acquisition, maintainers leaving or the project abandoned, a fork forced by the owner's decisions | No such change |

### D-score calculation

Count the number of ⚠️ concerns across D1–D5:

| ⚠️ count | D-score |
|-----------|---------|
| 0 | **D5** |
| 1 | **D4** |
| 2 | **D3** |
| 3 | **D2** |
| 4–5 | **D1** |

---

## Trajectory Direction

> Is the project moving toward autonomy, or away from it?

Every card has a Trajectory section with four signals and an overall direction (`opening`, `stable`, `mixed`, `closing`). The direction is also stored in the card's `trajectory` frontmatter field, which the maps and graphs read. Both must match the result of this section.

### Signals measure change, not state

Each signal answers one question: **did this change in the 3 years before the assessment date?** The current state of a project is already measured by the A and T levels. Trajectory measures movement.

| Signal | ✅ Opening, if in the window | ⚠️ Closing, if in the window | ➖ Neutral |
|--------|------------------------------|------------------------------|-----------|
| **License** | Moved to an OSI-approved license, or a non-OSI license became more permissive | Moved to a non-OSI license, or a non-OSI license became more restrictive | No change, or a change between two OSI-approved licenses |
| **Feature gating** | An existing feature moved from a paid tier to the free or community edition | An existing feature moved to a paid tier, or the free or community edition lost a capability | No movement. A new feature launched as paid-only is not a movement |
| **Self-hosting** | Self-hosting became possible or easier: a new self-hosted option, a cloud dependency removed | A new cloud dependency, or the self-hosted option removed or degraded | No change |
| **Governance** | Control moved to a foundation or community; independent maintainers added | Acquisition, maintainers leaving or the project abandoned, a fork forced by the owner's decisions | No change. Concentration as such is a state: name it in the evidence, but it is not a signal and does not count in D5 |

### Evidence rules

1. **A change must be written down.** A ✅ or ⚠️ needs the change in the Evidence column: what changed, and when if known. If the Evidence column only describes the current state ("GPL-3.0", "standard formats", "no paid tier"), the signal is ➖.
2. **Dates decide the window.** The window is the 3 years up to the assessment date. A dated change outside it is ➖, even if it was important: its result is already in the A or T level. An undated change counts only if the evidence describes it as ongoing ("increasingly", "growing"); an undated past event is ➖.
3. **Net change across the window.** If a signal changed more than once inside the window, compare the state at the start of the window with the state now. A license that left OSI and returned to it is ➖ on License.
4. **A new product has no direction at launch.** A change needs an earlier state of the same product. A first release is ➖ on every signal; an existing product that gains, for example, downloadable weights is a change.
5. **Facts can be checked.** If public sources contradict the Evidence column, the sources win and the evidence is corrected.

### Direction: aggregation table

This table is **mechanical**, like the A-level table. Count the signals after applying the rules above.

| ✅ count | ⚠️ count | Direction |
|---------|----------|-----------|
| 1 or more | 1 or more | **mixed** |
| 0 | 1 or more | **closing** |
| 2 or more | 0 | **opening** |
| 0 or 1 | 0 | **stable** |

Read the rows from top to bottom. The first row that matches gives the direction.

### Why the thresholds are not symmetric

`closing` needs 1 signal, `opening` needs 2. This is deliberate: the two errors do not cost the same. TAS exists to protect the ability to leave. If a closing project is labelled `opening`, a reader builds on it and gets locked in: the exact harm TAS measures. If an opening project is labelled `closing`, the reader at worst picks another tool. When errors cost differently, the thresholds should differ too.

A single opening change is not lost: a license that becomes OSI-approved also raises the T level at once (Gemma 4: T1 → T2).

### Relation to D5

D5 (Trajectory) in the diagnostic score uses the same 3-year window and, like direction, counts only movement: a D5 concern needs at least one closing signal inside the window. D5 feeds the D-score; direction feeds the maps. A card with a closing signal has a D5 concern; a card without one does not.

A standing state, such as one company controlling a project, is not counted in D5. D5 asks whether a project is moving toward openness or away from it, and a state that holds for years does not answer that. The risk is real, but when it materialises it does so as a change (a license switch, features moved to a paid tier, an acquisition), and D5 counts that change. Counting the state as well would charge the same risk twice.

**Why not "can be relicensed by one party" instead (tested December 2026).** The sharper version of the same idea is that a project is at risk when one party can change its license alone. On 15 projects it did not separate better than "one company controls it":

- A CLA is not the mechanism. Of the three projects that closed their license (Redis, MinIO, Vault), only Vault had a CLA beforehand. Redis added its CLA in the same commit that changed the license; MinIO has none. Both relied on their permissive license (BSD-3, Apache-2.0), which already lets the owner release later versions under any terms.
- The working definition is therefore "one controlling party, and either a permissive license or a CLA". It fires on all three projects that closed and on none of the foundation or many-holder controls (PostgreSQL, Jenkins, Home Assistant, Nextcloud). But it also fires on every company-backed control that never relicensed (Traefik, authentik, Tailscale, Portainer, Bitwarden). It separates only the rare company project under copyleft without a CLA, so it measures nearly the same state.

The indicator is a true statement about a project, but not a diagnostic of direction. It may be shown on cards as information later; it does not enter the D-score.

---

## Counterarguments (Required)

Every card in the catalog MUST include a **Counterarguments** section listing known challenges to the assigned rating. This is not optional.

Format:

```
| Claim | Challenge | Resolution |
|-------|-----------|------------|
| A3 | Requires phone number → identity dependency | Does not affect S1/S2/S3. Captured in D3. |
```

If there are no counterarguments, the evaluator hasn't looked hard enough.

---

## Reproducibility Test

A TAS rating passes the reproducibility test if:

1. A second evaluator, using only this document and the technology's public documentation, arrives at the **same A-level and T-level**.
2. The D-score may differ by ±1 due to judgment calls on diagnostic indicators — this is acceptable.
3. If A or T differs, the difference **must be traceable to a specific test** (e.g., "I scored 2c as No because format X is undocumented; you scored it Yes because parser Y exists").

---

## Changelog

**v1.2.1** (2026-12)

- **D5 counts movement only.** v1.2 also counted a standing state in D5, governance concentrated in one company or one maintainer, and the catalog applied it both ways: 34 cards counted it although their direction had no closing signal, about 48 cards with the same situation did not. The clause is removed; a D5 concern now requires a closing signal inside the window, so D5 and direction can no longer disagree. A replacement indicator ("can be relicensed by one party") was tested on 15 projects first and rejected, see [Relation to D5](#relation-to-d5).
- **D5 recount.** 26 cards move from D4 to D5 (Bitwarden, Briar, CrowdSec, DeepSeek-R1, DeepSeek-R1-Distill-Qwen, Docmost, Gemma 4, Gitea, GrapheneOS, Jenkins, Joplin, Matrix, MiroThinker, Mistral, Mistral Medium, OpenBoard, OpenVPN, Phi, PhotoPrism, Plausible, Portainer, Qwen3, Qwen3.8-Max, Stalwart, Umami, Zabbix); MySQL D3 → D5; Logseq, Tailscale and DeepSeek-R1-Distill-Llama D3 → D4; Notion D1 → D2. Two cards had a closing signal without a D5 concern and move down: Llama D4 → D3 (EU exclusion in the 3.2 terms, September 2024), Standard Notes D5 → D4 (acquired by Proton, 2024). Gmail, Slack, Zapier, Google Drive and n8n keep their number with corrected reasons.
- **Diagnostic labels audited.** Score explanations name failing questions as D1–D5 and structural ones as S1–S3 instead of the old Q1–Q8 numbering. A check of the D number against the named concerns found 9 mismatches, resolved card by card against the indicators: Grafana D4 → D3 (plugin auto-update is a D2 concern), Ubuntu Server D3 → D2, Vault D3 → D4; Brave, Confluence, Telegram, Claude API and Google Analytics keep their number with corrected reasons. The generator now warns when a card's D number does not match the concerns its explanation names.

**v1.2** (2026-12)

- Added **Trajectory Direction**: signals are defined as change in the last 3 years, with five evidence rules and a mechanical aggregation table. The rule previously lived only as one line in CONTRIBUTING.md, without definitions or rationale.
- Lowered the thresholds from the old CONTRIBUTING rule (opening 3 signals, closing 2) to opening 2, closing 1. The old thresholds were set when signals were filled in as state; measured as change, they left almost every card `stable`. The asymmetry is kept and documented.
- Recount (2026-12): 604 signals re-read against this section, facts for the cards with recent changes checked against public sources. 509 signals changed, most from ✅ to ➖ because they described state, not change. 88 directions changed. Result: 140 `stable`, 8 `closing` (Confluence, Llama, MariaDB, MinIO, Netdata, Plex, Standard Notes, Vault), 1 `opening` (Qwen3.8-Max weights). Redis and Open WebUI are re-assessed separately, because their recent license changes also move the T level.
- Fixed the `trajectory` frontmatter field: 52 cards had no field and appeared as `stable` on every map regardless of their text (51 fixed here, Open WebUI with its re-assessment), and 10 had a field that contradicted their own text.

**v1.1** (2025-05)

- Added **Evaluation Context** requirement — every assessment must declare deployment, scale, platform.
- Replaced vague "Partial" with **named sub-cases** (Partial-P1, P2, E1, E2, E3, R1, R2) — each has a specific definition and a deterministic effect on A-level.
- Made aggregation table **mechanical** — removed ability to override with judgment notes. Signal drops from A3 to A2 under v1.1 (S2 = Partial-E1: proprietary backup format).
- Numbered all sub-tests (1a, 1b, 1c, 2a–2d, 3a–3c) for precise reference in disagreements.

**v1.0** (2025-05)

- Initial formal specification.
