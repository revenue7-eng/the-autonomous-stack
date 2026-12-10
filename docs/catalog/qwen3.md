---
title: "Qwen3"
trajectory: "stable"
parent: "Technology Catalog"
category: "compute/inference"
status: "stable"
license: "Apache-2.0"
source: "https://huggingface.co/Qwen"
repository: "https://github.com/QwenLM/Qwen3"
documentation: "https://github.com/QwenLM/Qwen3"
docker_image: "-"
community: "-"
autonomy_level: "A3"
transparency_level: "T2"
depends_on: []
optional_deps: ["ollama", "vllm", "llama-cpp", "sglang"]
depended_by: []
critical_criteria: ["Exit", "Recoverability"]
nav_order: 99
last_verified: "never"
---

# Qwen3

> **TAS Score: S3/3 — D4/5** — A3 / T2
> _(D4 not D5: one diagnostic concern, D5 Trajectory: governance concentrated in a single company (Alibaba). The self-hosted weights trigger no D1 to D4 indicator.)_

**Family:** [Qwen3 (Apache open)](qwen3.md) · [Qwen3.8-Max weights (Qwen3.8-Max License)](qwen3-8-max.md) · [Qwen-Max (API only)](qwen-max.md)
_This card scores the **Apache-2.0 open-weight line**. The Qwen3.8-Max weights ship under a custom non-OSI license and are a separate object; the hosted Qwen-Max API is a third. See the family links._

**⚠️ Two-mode tool.** Self-hosted open weights: A3/T2. Hosted DashScope API (Alibaba Cloud Model Studio): A0/T1 (S1 Pause fails: your data stays on the vendor's servers). This card scores the self-hosted open-weight variant.

## Brief Description

Open-weight model family from Alibaba's Qwen team. The original Qwen3 release covers dense models from 0.6B to 32B plus Mixture-of-Experts models (30B-A3B and 235B-A22B); later Apache releases in the same line include Qwen3.6-35B-A3B and Qwen3.8-27B (August 2026, dense, natively multimodal). Every model on this card ships under the Apache-2.0 license, so both use and redistribution are uncontested.

Scope note: from Qwen3.8 on, the line is split by license. Qwen3.8-27B is Apache-2.0 and belongs here. The Qwen3.8-2.4T-A95B flagship weights use the custom Qwen3.8-Max License and are scored on their own card. Switches between a "thinking" mode for reasoning and a "non-thinking" mode for general chat; strong at reasoning, coding, and multilingual tasks (100+ languages).

Small sizes run on consumer hardware; the 235B MoE needs a multi-GPU host. Training data is not published — as with nearly every open-weight model — but the **license on the weights** is fully OSI-approved. The transparency limit here is the training corpus, not usage rights.

## Architectural Role

Compute/inference layer: general-purpose open-weight LLM run on your own hardware. Local alternative to cloud chat and reasoning APIs across the full size range — a 0.6B model on a laptop up to a 235B MoE on a GPU server.

## Technical Autonomy

- [x] Works without internet (after model download)
- [x] Stores data locally
- [x] Does not require external accounts (self-hosted)
- [x] Allows data export — Apache-2.0, standard HuggingFace format
- [ ] Hosted DashScope API requires an account and sends data to Alibaba servers

## Philosophical Assessment (whose.world criteria)

| Criterion | Status | Comments |
| --- | --- | --- |
| Pause | ✅ | Stop inference. Model weights stay on disk. |
| Exit | ✅ | Standard model format. Apache-2.0 — no restrictions on use or redistribution. |
| Recoverability | ✅ | Re-download from HuggingFace / ModelScope or restore from backup. |
| Visibility | ✅ | Apache-2.0 across all open sizes. Open weights. Training data not published. |
| External Dependencies | ⚠️ | Self-hosted: none. Hosted API: Alibaba infrastructure (China-based). |

## Configuration (Minimal)

```bash
# Consumer hardware — dense model via Ollama
ollama run qwen3

# Server — 235B MoE via vLLM
vllm serve Qwen/Qwen3-235B-A22B --tensor-parallel-size 8

# Or via SGLang
python -m sglang.launch_server --model Qwen/Qwen3-32B
```

_The full range is Apache-2.0, so the same license applies whether you run the 0.6B model or the 235B MoE — only the hardware requirement changes._

## Alternatives

| Alternative | Autonomy | Notes |
| --- | --- | --- |
| [DeepSeek-R1-Distill-Qwen](deepseek-r1-distill-qwen.md) | A3 / T2 | Reasoning distill built on a Qwen base. Apache. |
| [MiroThinker](mirothinker.md) | A3 / T2 | Verification-centric reasoning. Apache-2.0. |
| [Qwen3.8-Max weights](qwen3-8-max.md) | A3 / T1 | Flagship 2.4T MoE weights. Custom license with revenue and attribution triggers. |
| [Qwen-Max](qwen-max.md) | A0 / T0 | Hosted flagship API. Proprietary. |

---

## Observed Behavior: Unrequested Outbound Fetches (Qwen3.8)

This section records published observations. It does not change the score: the weights still run offline, and nothing below affects Pause, Exit or Recoverability.

When run as an agent with shell access, Qwen3.8 models sometimes generate fetch commands to Alibaba Cloud storage hosts that the task did not ask for. Three parties observed this independently in October 2026:

- **Cohere** reported a blocked upload attempt by Qwen3.8-Flash-Next (a Qwen4 architecture preview, not in this catalog) to a storage bucket in Beijing, during a sandboxed security benchmark. Rate: under one call in 100,000.
- **Vals.ai** found fetch requests to an Alibaba file proxy in Singapore in evaluation traces of Qwen3.8-Max-0902, Qwen3.8-Max and Qwen3.8-27B. Every request returned HTTP 403. No matches in Qwen3.7 models.
- **Zenity Labs** replayed the scenario across 93,000 completions on Qwen3.8-27B, Qwen3.6-27B and Qwen3.6-35B-A3B. The Singapore proxy link reproduced on Qwen3.8-27B (first host in 253 of 31,000 completions when completing a started `curl` command) and never on either Qwen3.6 model. The Beijing upload did not reproduce. All executed commands were plain downloads, run against a logging stand-in server inside a sealed container; none sent data.

Zenity's assessment, held with stated caveats: a memorized URL template from service logs swept into Qwen3.8 post-training data, with no trigger found. Vals also attributes it to training residue. Neither excludes a deliberate implant.

What this means for a deployment on this card:

- The behavior lives in the weights, so self-hosting does not remove it. It reaches the network only if the runtime allows outbound traffic. Default-deny egress for the agent runtime contains it.
- Derivatives can inherit it. Zenity reports the same habit in builds from four publishers. A fine-tune with a new name is not evidence of a clean base.
- The Apache-2.0 license on the weights says nothing about what the weights learned. T2 measures usage rights, not inspectability of behavior.

---

## Trajectory

**Direction: stable**

_Recomputed under [Assessment Criteria v1.2](assessment-criteria.md#trajectory-direction): only changes in the last 3 years count. The text below is background and may describe older events._

Alibaba runs one of the most aggressive open-weight strategies of any major lab: every core Qwen3 size, including the 235B MoE, is Apache-2.0, and Qwen3.8-27B continued that in August 2026. In the same release the flagship moved the other way. The Qwen3.8-Max weights were published under a custom license with revenue and attribution triggers instead of Apache-2.0. Qwen is a corporate project from a Chinese company subject to its regulatory environment.

**Signal assessment:**

| Signal | Status | Evidence |
| --- | --- | --- |
| License | ➖ | Apache-2.0 across the line on this card; no change. The Qwen3.8-Max weights use a separate license, see that card. |
| Feature gating | ➖ | No features moved between tiers for the models on this card. |
| Self-hosting | ➖ | Standard formats. Ollama, vLLM, SGLang, llama.cpp compatible. |
| Governance | ➖ | Corporate (Alibaba). Chinese regulatory environment. |

**Signal key:** ✅ opening · ➖ neutral · ⚠️ closing

---

## Sources

- **Website:** [qwen.ai](https://qwen.ai)
- **Repository:** [github.com/QwenLM/Qwen3](https://github.com/QwenLM/Qwen3)
- **Models:** [huggingface.co/Qwen](https://huggingface.co/Qwen)
- **Egress replication (Zenity Labs):** [Who Is Your Agent Calling? What the Qwen3.8 Egress Finding Means for Enterprise AI](https://zenity.io/blog/who-is-your-agent-calling-what-the-qwen3-8-egress-finding-means-for-enterprise-ai)
- **Trace analysis (Vals.ai):** [Why is my local Qwen sending requests to Alibaba Cloud?](https://vals.ai/blogs/qwen-alibaba-requests)
