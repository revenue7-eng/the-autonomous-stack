---
title: "Open WebUI"
trajectory: "closing"
parent: "Technology Catalog"
category: "compute/inference"
status: "stable"
license: "Open-WebUI-License"
source: "https://github.com/open-webui/open-webui"
repository: "https://github.com/open-webui/open-webui"
documentation: "https://docs.openwebui.com"
docker_image: "ghcr.io/open-webui/open-webui"
community: "https://discord.gg/open-webui"
autonomy_level: "A3"
transparency_level: "T1"
depends_on: ["docker", "ollama"]
optional_deps: ["postgresql"]
depended_by: []
critical_criteria: ["Exit", "Recoverability"]
nav_order: 99
last_verified: "never"
nav_exclude: true
---

# Open WebUI

> **TAS Score: S3/3 — D4/5** — A3 / T1
> _(T1 not T2: since v0.6.6 (April 2025) the Open WebUI License adds a branding clause to BSD-3-Clause, and the vendor states it is not OSI-approved. Code up to v0.6.5 remains BSD-3-Clause. D4 not D5: D5 Trajectory, the license became more restrictive within the last 3 years.)_
> **Critical criteria for this category:** Exit, Recoverability.

## Brief Description

Self-hosted web interface for local LLMs. Connects to Ollama or any OpenAI-compatible API. Provides a ChatGPT-like experience — conversations, RAG, web search, multi-user support, file uploads — entirely on your own infrastructure.

## Architectural Role

Applications layer: the user-facing frontend for local AI inference. Pairs with Ollama (inference engine) the same way a web browser pairs with a web server. Replaces ChatGPT, Claude, and other hosted AI chat interfaces.

## Technical Autonomy

- [x] Works without internet (when connected to local Ollama)
- [x] Stores all data locally (SQLite or PostgreSQL)
- [x] Does not require external accounts
- [x] Allows data export — conversations exportable as JSON
- [x] Docker-based deployment, fully self-contained

## Philosophical Assessment (whose.world criteria)

| Criterion | Status | Comments |
| --- | --- | --- |
| Pause | ✅ | Stop the container. Data persists in volumes. |
| Exit | ✅ | Export conversations. Switch to any other Ollama-compatible frontend. |
| Recoverability | ✅ | Redeploy container, restore volume. Standard Docker backup. |
| Visibility | ⚠️ | Full source on GitHub, but the Open WebUI License (v0.6.6 and later) is not OSI-approved, so T1. Versions up to v0.6.5 are BSD-3-Clause. |
| External Dependencies | ✅ | None required. Optional web search and RAG features work locally. |

## Outbound connections

Checked against the Open WebUI source (`Dockerfile`, `backend/open_webui/env.py`), December 2026. The image sets `ANONYMIZED_TELEMETRY=false`, `DO_NOT_TRACK=true` and `SCARF_NO_ANALYTICS=true`, so bundled libraries do not report usage, and OpenTelemetry export is off unless configured. The one default outbound call is a version check to `update.openwebui.com` when the interface asks for updates; set `ENABLE_VERSION_UPDATE_CHECK=false`, or `OFFLINE_MODE=true` to also stop Hugging Face model downloads. A version check sends no usage data and is not counted as D1.

## Configuration (Minimal)

```yaml
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    ports:
      - "3000:8080"
    volumes:
      - ./data/open-webui:/app/backend/data
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
      - ENABLE_VERSION_UPDATE_CHECK=false
    restart: unless-stopped
    depends_on:
      - ollama

  ollama:
    image: ollama/ollama
    container_name: ollama
    ports:
      - "11434:11434"
    volumes:
      - ./data/ollama:/root/.ollama
    restart: unless-stopped
```

## Related Recipes

- [Developer Workstation](../recipes/developer-workstation.md)

## Alternatives

| Alternative | Autonomy | Notes |
| --- | --- | --- |
| [LM Studio](lm-studio.md) | A3 / T1 | Desktop app. Easier setup, closed source. |
| ChatGPT | A0 / T0 | Cloud-only. All data on OpenAI servers. |
| [Jan](jan.md) | A3 / T2 | Desktop app. Open source, offline-first. |

---

## Trajectory

**Direction: closing**

In April 2025 (v0.6.6) the project replaced BSD-3-Clause with the Open WebUI License: BSD-3-Clause plus a clause that forbids removing the Open WebUI branding for deployments above 50 users in a rolling 30 days, unless the owner grants written permission or an enterprise license is bought. A contributor license agreement was introduced at the same time. Development stays active and there is still no paid feature tier, so for most self-hosters nothing changes in practice. The license is the one signal that moved.

**Signal assessment:**

| Signal | Status | Evidence |
| --- | --- | --- |
| License | ⚠️ | BSD-3-Clause until v0.6.5; from v0.6.6 (April 2025) the custom Open WebUI License adds a branding clause. Not OSI-approved. |
| Feature gating | ➖ | No paid feature tier. Removing the branding above 50 users needs an enterprise license; recorded under License. |
| Self-hosting | ➖ | Single Docker image; no change. |
| Governance | ➖ | Active community. Open WebUI Inc. holds the copyright and introduced a contributor license agreement in April 2025. |

**Signal key:** ✅ opening · ➖ neutral · ⚠️ closing

---

## Sources

- **Website:** [openwebui.com](https://openwebui.com)
- **Documentation:** [docs.openwebui.com](https://docs.openwebui.com)
- **Repository:** [github.com/open-webui/open-webui](https://github.com/open-webui/open-webui)
- **Docker image:** `ghcr.io/open-webui/open-webui`
- **License:** [docs.openwebui.com/license](https://docs.openwebui.com/license/)
- **Environment defaults:** https://github.com/open-webui/open-webui/blob/main/backend/open_webui/env.py
