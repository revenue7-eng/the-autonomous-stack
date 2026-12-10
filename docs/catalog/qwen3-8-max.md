---
title: "Qwen3.8-Max (open weights)"
trajectory: "opening"
parent: "Technology Catalog"
category: "compute/inference"
status: "stable"
license: "Qwen3.8-Max-License"
source: "https://huggingface.co/Qwen/Qwen3.8-2.4T-A95B"
repository: "-"
documentation: "https://huggingface.co/Qwen/Qwen3.8-2.4T-A95B"
docker_image: "-"
community: "-"
autonomy_level: "A3"
transparency_level: "T1"
depends_on: []
optional_deps: ["vllm", "sglang"]
depended_by: []
critical_criteria: ["Exit", "Recoverability"]
nav_order: 99
last_verified: "never"
---

# Qwen3.8-Max (open weights)

> **TAS Score: S3/3 — D4/5** — A3 / T1
> _(T1 not T2: the Qwen3.8-Max License adds an attribution trigger and a separate-license trigger, neither of which is OSI-approved. Weights are downloadable and self-hostable, so autonomy stays A3; only license transparency drops.)_
> _(D4 not D5: one diagnostic concern, D5 Trajectory: governance concentrated in a single company (Alibaba). The self-hosted weights trigger no D1 to D4 indicator.)_

**Family:** [Qwen3 (Apache open)](qwen3.md) · [Qwen3.8-Max weights (Qwen3.8-Max License)](qwen3-8-max.md) · [Qwen-Max (API only)](qwen-max.md)
_This card scores the **Qwen3.8-2.4T-A95B weights** (and the FP8 variant). The Apache-2.0 line, including Qwen3.8-27B from the same release, is a separate object. The hosted Qwen-Max API is a third._

**⚠️ Two-mode tool.** Self-hosted open weights: A3/T1. Hosted Qwen3.8-Max API (Alibaba Cloud Model Studio): scored on the [Qwen-Max](qwen-max.md) card. This card scores the self-hosted open-weight variant.

## Brief Description

Alibaba's first Max-tier model with downloadable weights. Qwen3.8-2.4T-A95B is a Mixture-of-Experts model with 2.4 trillion total and 95 billion active parameters, published on Hugging Face and ModelScope on August 13, 2026, ten days after the hosted Qwen3.8-Max API launched.

The weights carry the custom **Qwen3.8-Max License**, not Apache-2.0. It grants broad rights (use, modify, redistribute, host, fine-tune) and adds two conditions:

- products above 100 million monthly active users or US$20 million in monthly revenue must display the model name in their interface;
- a "model as a service" or "AI work assistant" business (affiliates included) with aggregate revenue above US$50 million over any consecutive 12 months must obtain a separate license from Qwen.

Neither condition is OSI-approved, so transparency lands at T1. This is the same shape as [Mistral Medium](mistral-medium.md) (Modified MIT with a revenue clause).

The open weights are narrower than the hosted product: text input and output only, without the hosted version's full context window.

## Architectural Role

Compute/inference layer: a frontier-class open-weight model for data-center deployment. It needs multi-node GPU infrastructure; this is not a workstation model. For single-GPU deployment the same release offers Qwen3.8-27B under Apache-2.0, scored on the [Qwen3](qwen3.md) card.

## Technical Autonomy

- [x] Works without internet (after model download)
- [x] Stores data locally
- [x] Does not require external accounts (self-hosted)
- [x] Allows data export: weights downloadable (Qwen3.8-Max License; triggers apply only at large scale)
- [ ] Hosted Qwen3.8-Max API requires an account and sends data to Alibaba servers

## Philosophical Assessment (whose.world criteria)

| Criterion | Status | Comments |
| --- | --- | --- |
| Pause | ✅ | Stop inference. Model weights stay on disk. |
| Exit | ✅ | Standard model format, downloadable. License triggers bind only very large products and MaaS businesses. |
| Recoverability | ✅ | Re-download from Hugging Face / ModelScope or restore from backup. |
| Visibility | ⚠️ | Open weights, but the custom license is not OSI-approved, so T1. Training data not published. |
| External Dependencies | ⚠️ | Self-hosted: none. Hosted API: Alibaba infrastructure (China-based). |

## Configuration (Minimal)

```bash
# Multi-node deployment. Take the parallelism settings for your
# hardware from the Hugging Face model card.
vllm serve Qwen/Qwen3.8-2.4T-A95B
```

## Observed Behavior

Qwen3.8 models were reported to generate unrequested fetches to Alibaba Cloud storage hosts when run as agents. Vals.ai found such requests in traces of the hosted Qwen3.8-Max; whether the open weights on this card show the same habit has not been tested publicly. Details, sources and containment are on the [Qwen3](qwen3.md) card. The score is not affected.

## Alternatives

| Alternative | Autonomy | Notes |
| --- | --- | --- |
| [Qwen3](qwen3.md) (Apache) | A3 / T2 | Same lab, Apache-2.0 line including Qwen3.8-27B. No revenue or attribution trigger. |
| [Mistral Medium](mistral-medium.md) | A3 / T1 | Same "open weights, non-OSI license" shape. |
| [DeepSeek-R1](deepseek-r1.md) | A3 / T2 | Open-weight frontier reasoning model. |

---

## Trajectory

**Direction: opening**

_Recomputed under [Assessment Criteria v1.2](assessment-criteria.md#trajectory-direction): only changes in the last 3 years count. The text below is background and may describe older events._

Publishing Max-tier weights at all is an opening move: until this release the flagship existed only behind the API. The terms move the other way. Earlier open Qwen releases used Apache-2.0; the flagship weights arrived under a custom license with scale triggers, and with fewer features than the hosted version. Whether future Max-class releases keep this license is the signal to watch.

**Signal assessment:**

| Signal | Status | Evidence |
| --- | --- | --- |
| License | ✅ | Max tier moved from API-only to downloadable weights (August 2026) under the custom Qwen3.8-Max License: more permissive, still not OSI-approved. |
| Feature gating | ➖ | Open weights are text-only with a shorter context than the hosted Qwen3.8-Max. |
| Self-hosting | ✅ | Flagship weights downloadable for the first time; standard formats. |
| Governance | ➖ | Corporate (Alibaba). Chinese regulatory environment. |

**Signal key:** ✅ opening · ➖ neutral · ⚠️ closing

---

## Sources

- **Model and license:** [huggingface.co/Qwen/Qwen3.8-2.4T-A95B](https://huggingface.co/Qwen/Qwen3.8-2.4T-A95B) ([LICENSE](https://huggingface.co/Qwen/Qwen3.8-2.4T-A95B/blob/main/LICENSE))
- **Website:** [qwen.ai](https://qwen.ai)
