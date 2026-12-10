---
title: TAS Roadmap
layout: default
---

**Version:** 3.0
**Date:** December 2026
**Status:** Active

---

## Where TAS stands now

TAS has 151 technology cards, 9 deployment recipes (each with a Failure Modes section), a formal assessment model ([Assessment Criteria v1.2.1](docs/catalog/assessment-criteria.md)), a 30-second public test (/test.html), four pilot validations with counterarguments, a dependency graph, an autonomy map, a card builder, and issue templates for disputing a rating or suggesting a technology.

The model is applied to itself. Signal went from A3 to A2 and Briar from A3 to A0 when the criteria were tightened. In December 2026 the whole catalog was recounted under v1.2: 509 of 604 trajectory signals changed, because most of them described the current state of a project, and a signal must record a change. The same pass corrected Redis from A2 to A3 (the license had been lowering the A level, which belongs to the T level) and moved Open WebUI from T2 to T1 after its license change.

The scoring is reproducible. That was the goal, and it still is.

---

## Principle: Core First, Scale Second

Features that make TAS bigger are only valuable if the core is trustworthy.

**Core = unassailable.** Every card has a complete TAS Score. Every assessment is reproducible. Every rule that decides a score is written down in the Assessment Criteria.

**Scale = multiplier.** Community contributions, external validations, distribution: these amplify a strong core. They cannot fix a weak one.

---

## What's done

| Item | Status | Notes |
|------|--------|-------|
| Catalog | ✅ Done | 151 cards; catalog index, autonomy map and counters agree |
| /test page | ✅ Done | 30 seconds, 3 questions, share button |
| Assessment Criteria | ✅ Done | v1.1: named sub-cases for partial answers, mechanical A-level table. v1.2: trajectory direction. v1.2.1: D5 counts movement only |
| Trajectory signals formalized | ✅ Done | v1.2: change in the last 3 years, evidence rules, mechanical aggregation |
| `trajectory` field in every card | ✅ Done | Maps and graphs now read the computed direction |
| `last_verified` field in every card | ✅ Done | Shown on the card and in the index; re-checks continue under 1.2 |
| Critical criteria per category | ✅ Done | One set per category, line in every card, generator check |
| Diagnostic labels and D-score check | ✅ Done | D1–D5 labels in every card instead of Q1–Q8; generator warns when the D number does not match the named concerns |
| Failure Modes in recipes | ✅ Done | 9 of 9 recipes |
| Dependency graph | ✅ Done | Auto-generated from frontmatter |
| Autonomy Map | ✅ Done | Interactive SVG, trajectory colors |
| Card Builder | ✅ Done | Community submissions without GitHub |
| Validate the Model page | ✅ Done | 4 pilot assessments, open invitation |
| Issue templates | ✅ Done | Dispute a rating, suggest a technology |
| Recommended Stack, Mobile Apps | ✅ Done | |

---

## Priority 1: Fix what's broken

*These create wrong impressions right now.*

### 1.1 Sidebar shows fewer cards than the catalog

**Problem:** The catalog index, the autonomy map and the counters all show 151. The sidebar lists 125, because the 26 mobile apps are hidden from it and shown on the Mobile Apps page instead. A reader who counts sees two numbers.

**Solution:** Collapse the Technology Catalog sidebar to a single link to the Catalog Index, or to category groups. Individual cards stay reachable through the index filters, the map and search.

**Effort:** Low.

**Status (December 2026): done, revised.** The first version took every card out of the sidebar and listed all 151 on the Technology Catalog page; readers could no longer browse from the sidebar. The sidebar now shows category groups (pages in `docs/catalog/groups/`), each with its cards: `parent` is the group, `grand_parent` is Technology Catalog. AI models have their own group so Compute stays short. Every card, including the mobile apps, appears exactly once, under its group. The generator checks that each card's group matches its category.

---

### 1.2 Stale facts in cards

**Problem:** The v1.2 recount found cards whose evidence no longer matched public sources: MinIO, Netdata, Open WebUI, Redis, Docker, ChatGPT. Only 3 cards carry a "Last verified" date.

**Solution:** A `last_verified` frontmatter field on every card, shown on the card and in the index. A periodic pass that re-checks the cards with the oldest dates against their sources first.

Telemetry needs the same pass. Cards describe it only when someone noticed it: Loki, for example, sends anonymous usage statistics to Grafana Labs by default, and its card does not say so.

**Status (December 2026):** the field is in every card and shown on the card and in the catalog index. Cards that have not been re-checked read `never` and go first in the pass. Re-checked so far: Loki (2026-12-10), plus KeePass, Nextcloud and Syncthing from 2025-05. The generator prints the count and the oldest dated cards on every run.

**Effort:** Medium. The field is cheap; the re-checks are the work.

---

### 1.3 Trajectory text written before v1.2

**Problem:** In 90 cards the direction changed in the recount, but the paragraph under it still explains the old reasoning. Each of these cards carries a note that the direction was recomputed and the text is background.

**Solution:** Rewrite those paragraphs card by card, starting with the cards that now read `closing`, `opening` or `mixed`.

**Status (December 2026): done.** All 90 paragraphs rewritten (Loki and Grafana earlier, 88 in one pass). Each now opens with what changed in the last 3 years according to the signal table, or says that nothing did, and labels older events and standing state as background. No new facts were added; the recompute note is gone from every card.

**Borderline, recorded for the next re-check:** Ente Photos (server fully open-sourced in 2024) and Phi (Phi-4 moved to MIT in 2025) describe an opening event inside the window that the signal table records as neutral. Neither would change the direction (opening needs two signals) or the D-score.

---

### 1.4 Critical criteria line

**Problem:** The one-line "Critical criteria" context exists in 31 of 151 cards. The `critical_criteria` frontmatter field is filled in 149 cards, but it is not consistent: in 22 of 50 categories cards of the same category list different criteria, and some lists mix structural criteria (Pause, Exit, Recoverability, External Dependencies, Visibility) with diagnostic questions (Trajectory, Hidden cost).

**Solution:** First decide one set of critical criteria per category, from structural criteria only, and write it into the frontmatter. Then generate the line from the field, so the two cannot drift apart.

**Effort:** Low for the line, a short decision per category for the sets.

**Status (December 2026): done.** One set per category (50 categories), structural criteria only, kept in `CRITICAL_BY_CATEGORY` in the generator. All 151 cards carry the field and the line; the generator warns when a card's field differs from its category set or the line differs from the field. KeePass moved from `security/password-manager` to `security/passwords`. Homepage still sits in `applications/cloud`; a dashboards category is a separate decision.

---

## Priority 2: Strengthen the core

*These make TAS more credible.*

### 2.1 Unrequested network connections: decided, not added

**Case:** In October 2026 three independent parties reported that Qwen3.8 models, run as agents, generate fetches to vendor storage hosts that the task did not ask for. The Apache-licensed weights still score A3/T2, and no diagnostic indicator in v1.2 catches it.

**Decision (December 2026):** no new indicator for now. An impact check found that every other documented case in the catalog is telemetry, which D1 already counts; a broad indicator would count it twice. A narrow one would affect a single card. The behaviour stays recorded in the Qwen3 card, without a score change.

**Revisit when:** several independent cases of this kind exist across different cards.

---

### 2.2 D5 and single-company governance: resolved in v1.2.1

**Problem:** v1.2 counted "governance concentrated in one company" as a D5 concern, and the catalog applied it both ways (34 cards counted it, about 48 did not).

**Test:** would "can be relicensed by one party" separate projects better? On 15 projects, no. A CLA is not the mechanism (Redis and MinIO closed their license without one, relying on BSD-3 and Apache-2.0). The working definition, one controlling party plus a permissive license or a CLA, fires on every company-backed control that never relicensed, so it measures nearly the same state.

**Decision:** D5 counts movement only. Recount done: 31 cards up, 2 down, 5 with corrected reasons. Details in the Assessment Criteria changelog.

**Borderline, recorded for the next re-check:** OpenBoard (Governance "unmaintained" is marked neutral; if the abandonment falls inside the window it becomes a closing signal) and Logseq (the DB version's sync backend is not self-hostable; marked neutral because the file version keeps all features).

**Closed (December 2026):** 1Password, Proton Mail and Tuta checked against sources. 1Password D1 → D4 (usage data on by default in business accounts; 1PUX export is complete), Proton Mail D2 → D3 (usage statistics on by default; IMAP/SMTP only on paid plans), Tuta D3 → D4 (no IMAP/POP3/SMTP on any plan; no analytics) and T2 → T1 in its frontmatter, matching its own score line. The generator now reports no D mismatches.

---

### 2.3 Relicensing as card information (optional)

Whether one party can change a project's license alone is a true, checkable fact, even though it is not a direction signal. It could be shown on cards as a `relicensable` field with a one-line reason (permissive license, CLA, or neither), without entering the score. Each card needs its own check of license and contribution terms.

---

### 2.4 Trajectory history

**Mechanism:** a `trajectory_history` array in frontmatter: date, event, signal, direction. Now that direction is computed by a rule, the history shows how a project moved, and the recount itself becomes the first entry.

---

### 2.5 Wording on the AI tools page

Four sentences on docs/ai-tools.md still follow a pattern that reads as machine-written. They are being rewritten by hand.

---

## Priority 3: Community and peer review

*These matter once external attention arrives.*

### 3.1 First external validation

The Validate the Model page invites independent assessments. There have been no external submissions so far. The first one carries disproportionate weight, whether it agrees or not.

### 3.2 Review checklist for contributions

Card Builder and the issue templates are the entry points. Missing: a pull request template with the review checklist. Complete TAS Score? Four trajectory signals with dated evidence? Dependency fields? `last_verified`?

---

## Priority 4: Distribution

| Channel | Status | What we learned |
|---------|--------|-----------------|
| r/selfhosted | Posted March 2026; removed by Reddit's filters | Readers judged the text machine-written. The channel stays closed until the account is in good standing. |
| Hacker News | Show HN not possible yet (account standing) | Comments must be written by hand. A Show HN comes after real participation. |
| dev.to | Published | Little reach without an audience on the platform |
| LinkedIn | Published | |
| awesome-selfhosted | Not yet | Submit TAS as a meta-resource: the catalog evaluates what the list contains |
| Хабр | Not yet | Russian-language audience. Practical tone, no philosophy in the headline |

**Rules for every next post:** written by hand, in plain words; no TAS scores or terms in the text, because the audience does not know them; open with one concrete result that surprises; the framework comes later, if anyone asks.

**Material for the next post:** the v1.2 recount. A ruler that corrected itself by its own rule.

---

## What we are not building (now)

| Item | Why not now |
|------|------------|
| 1-click deploy | Recipes need a verified-date discipline first |
| API for catalog data | The schema is stable; the audience is not there yet |
| Localization (full RU) | After EN content is stable. A Хабр post can use existing material |
| Mobile app | Not in scope. Web-first |
| Economic model / monetization | Premature. Need users first |

---

## Definition of Done for Priority 1

- [x] Sidebar, catalog index, autonomy map and main page all show the same card count (sidebar lists every card once, under its category group; confirm on the live site after deploy)
- [x] Every card has `last_verified`
- [x] No trajectory paragraph contradicts its computed direction
- [x] Every card has a Critical criteria line

---

*The goal is not a bigger catalog. The goal is a more trustworthy one.*
