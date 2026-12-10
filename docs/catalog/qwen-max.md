---
title: "Qwen-Max"
trajectory: "stable"
parent: "Technology Catalog"
category: "compute/inference"
status: "stable"
license: "Proprietary"
source: "-"
repository: "-"
documentation: "https://www.alibabacloud.com/help/en/model-studio/"
docker_image: "-"
community: "-"
autonomy_level: "A0"
transparency_level: "T0"
depends_on: []
optional_deps: []
depended_by: []
critical_criteria: ["Pause", "Exit", "Recoverability"]
nav_order: 99
last_verified: "never"
---

# Qwen-Max

> **TAS Score: S0/3 — D1/5** — A0 / T0
> _(S0: Pause ❌ — Alibaba controls the service. Exit ❌ — no model export from the API; open weights exist only for Qwen3.8-Max, under a custom license and with fewer features. Recoverability ❌ — no rollback; the model changes without notice.)_
> _(D1: Personalisation ⚠️ account-bound API profiling. Urgency ⚠️ subscription/credit pressure. Hidden cost ⚠️ prompts processed on Alibaba servers. Transparency fragility ⚠️ proprietary, plus Chinese regulatory environment.)_

**Family:** [Qwen3 (Apache open)](qwen3.md) · [Qwen3.8-Max weights (Qwen3.8-Max License)](qwen3-8-max.md) · [Qwen-Max (API only)](qwen-max.md)
_This card scores the **hosted Qwen-Max API**. The Apache-2.0 open-weight line and the Qwen3.8-Max open weights are separate objects. See the family links._

## Brief Description

Alibaba's top-tier model as a hosted service through the Alibaba Cloud Model Studio / DashScope API, positioned above the open Qwen3 line (Qwen-Max, Qwen3-Max, Qwen3.8-Max).

Until August 2026 no Max-tier model had downloadable weights. Qwen3.8-Max changed that: its weights (Qwen3.8-2.4T-A95B) were published under the custom Qwen3.8-Max License and are scored on [their own card](qwen3-8-max.md). The hosted service remains the full product: the open weights are text-only with a shorter context, and earlier Max versions were never released.

## Why it's in the catalog

Qwen-Max shows the autonomy gap inside a single vendor: Alibaba publishes Qwen3 as open weights (A3/T2), publishes the Qwen3.8-Max weights under a non-OSI license (A3/T1), and keeps the full flagship behind its API. Same company, radically different autonomy — the exact contrast the catalog exists to make visible. This card is for comparison, not recommendation.

## Architectural Role

Cloud-hosted compute/inference. All processing on Alibaba Cloud infrastructure (China-based). Requires an Alibaba Cloud account and API credits. No local component.

## Technical Autonomy

- [ ] Works without internet — **no**
- [ ] Stores data locally — **no**
- [ ] Does not require external accounts — **requires Alibaba Cloud account**
- [ ] Allows data export — **no model export; limited data export**
- [ ] Provides offline updates — **no**

## Philosophical Assessment (whose.world criteria)

| Criterion | Status | Comments |
| --- | --- | --- |
| Pause | ❌ | Alibaba controls the service. |
| Exit | ❌ | Cannot export the model from the API. Qwen3.8-Max weights exist separately, with fewer features and a custom license. |
| Recoverability | ❌ | No rollback. Model changes without notice. |
| Visibility | ❌ | Proprietary service. No source; open weights only for Qwen3.8-Max, under a custom license. |
| External Dependencies | ❌ | Entirely Alibaba-dependent. China-based infrastructure. |

## Autonomous Alternatives

| Alternative | Autonomy | Notes |
| --- | --- | --- |
| [Qwen3](qwen3.md) (self-hosted) | A3 / T2 | Alibaba's own open-weight models. Apache-2.0. |
| [Qwen3.8-Max weights](qwen3-8-max.md) (self-hosted) | A3 / T1 | Same flagship generation as open weights. Custom license, text-only, multi-node hardware. |
| [Ollama](ollama.md) + [Open WebUI](open-webui.md) | A3 / T1 | Self-hosted chat. |
| [DeepSeek-R1](deepseek-r1.md) | A3 / T2 | Open-weight reasoning. |

---

## Trajectory

**Direction: stable**

_Recomputed under [Assessment Criteria v1.2](assessment-criteria.md#trajectory-direction): only changes in the last 3 years count. The text below is background and may describe older events._

The hosted Qwen-Max service is proprietary. Alibaba's open Qwen3 line is aggressively permissive, and the Qwen3.8-Max weights were the first Max-tier release outside the API. But those weights came under a custom license with fewer features than the hosted model, and newer Max tiers are subscription-gated: the capability ceiling stays behind the API.

**Signal assessment:**

| Signal | Status | Evidence |
| --- | --- | --- |
| License | ➖ | Proprietary service. Qwen3.8-Max weights under a custom non-OSI license. |
| Feature gating | ➖ | Top capability API-only; newest Max tiers subscription-gated. |
| Self-hosting | ➖ | Qwen3.8-Max weights are self-hostable with reduced features; earlier Max versions are not. |
| Governance | ➖ | Alibaba controls everything. Chinese regulatory environment. |

**Signal key:** ✅ opening · ➖ neutral · ⚠️ closing

---

## Sources

- **Website:** [qwen.ai](https://qwen.ai)
- **Documentation:** [alibabacloud.com/help/en/model-studio](https://www.alibabacloud.com/help/en/model-studio/)
