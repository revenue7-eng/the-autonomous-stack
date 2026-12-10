---
nav_exclude: true
title: "n8n"
trajectory: "stable"
parent: "Technology Catalog"
nav_order: 99
category: "applications/automation"
status: "stable"
license: "Sustainable-Use-1.0"
source: "https://github.com/n8n-io/n8n"
repository: "https://github.com/n8n-io/n8n"
documentation: "https://docs.n8n.io"
docker_image: "n8nio/n8n"
community: "https://community.n8n.io"
autonomy_level: "A3"
transparency_level: "T1"
depends_on: ["docker"]
optional_deps: ["postgresql"]
depended_by: []
critical_criteria: ["Exit", "External Dependencies"]
last_verified: "never"
---

# n8n

> **TAS Score: S3/3 — D4/5** — A3 / T1
> D4 not D5: anonymous telemetry to n8n is enabled by default and must be switched off with `N8N_DIAGNOSTICS_ENABLED=false` (D1 Personalisation). The Sustainable Use License (source-available, not OSI-approved, since 2022) is reflected in T1, not in D. Self-hosting for personal/internal use is free.
> **Critical criteria for this category:** Exit, External Dependencies.

## Brief Description

Source-available workflow automation platform. Visual node-based editor with 400+ integrations. Selfhosted or cloud. Supports code nodes (JavaScript/Python) for custom logic. 106,000+ GitHub stars. Licensed under Sustainable Use License (free for personal and internal use).

## Architectural Role

Integration/automation layer: connects services, automates workflows, API orchestration. Direct alternative to Zapier with selfhosted option.

## Technical Autonomy

- [x] Works without internet — workflows execute locally; external integrations require internet
- [x] Stores data locally — SQLite or PostgreSQL, all on your server
- [x] Does not require external accounts
- [x] Allows data export — workflows exportable as JSON; fully portable between n8n instances
- [x] Provides offline updates — Docker image, updated manually

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ✅     | Stop the container. Workflows pause. Resume without loss. |
| Exit                  | ✅     | Workflows export as JSON. Credentials stored locally. Database is standard SQLite/PostgreSQL. |
| Recoverability        | ✅     | Database backup + workflow JSON export. Straightforward restore. |
| Visibility            | ✅     | Source code fully available on GitHub. Audit possible. |
| External Dependencies | ✅     | Requires only Node.js runtime. Optional: PostgreSQL. No mandatory external services. |

**Rating key:** ✅ fully meets · ⚠️ partially meets or requires configuration · ❌ does not meet

## Telemetry and outbound connections

By default a self-hosted n8n instance contacts n8n's servers in three ways, and n8n documents how to turn each off:

| What | Default | Switch |
|------|---------|--------|
| Anonymous telemetry: UI usage, diagnostics, version and selected settings | on | `N8N_DIAGNOSTICS_ENABLED=false` |
| New version notifications | on | `N8N_VERSION_NOTIFICATIONS_ENABLED=false` |
| Workflow templates (background calls to `api.n8n.io`) | on | `N8N_TEMPLATES_ENABLED=false` |

The telemetry counts as D1. For a fully isolated instance n8n also recommends leaving `N8N_DIAGNOSTICS_CONFIG_FRONTEND`, `N8N_DIAGNOSTICS_CONFIG_BACKEND` and `EXTERNAL_FRONTEND_HOOKS_URLS` empty.

## Configuration (Minimal)

```yaml
services:
  n8n:
    image: n8nio/n8n:latest
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=changeme
      - N8N_DIAGNOSTICS_ENABLED=false
      - N8N_VERSION_NOTIFICATIONS_ENABLED=false
      - N8N_TEMPLATES_ENABLED=false
    ports:
      - 5678:5678
    volumes:
      - ./n8n_data:/home/node/.n8n
    restart: unless-stopped
```

Runs on ~256 MB RAM for basic workflows. PostgreSQL recommended for production.

## Related Recipes

- [Developer Workstation](../recipes/developer-workstation.html)

## Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [Node-RED](node-red.html) | A3 / T2 | Apache-2.0, lighter, IoT-focused, fewer SaaS integrations |
| [Zapier](zapier.html) | A0 / T0 | No-code, 7000+ apps, fully proprietary, no export |

---

## Trajectory

**Direction: stable**

No signal changed in the last 3 years.

Background: n8n moved from Apache-2.0 to the Sustainable Use License in 2022, outside the window; the result is reflected in T1. The source stays available, self-hosting for personal and internal use is free, commercial self-hosting needs a paid license, and n8n Cloud is the paid SaaS. Development is very active.

**Signal assessment:**

| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | Changed from Apache-2.0 to Sustainable Use License (2022). Source-available but not OSI-approved. |
| Feature gating | ➖ | All features available in selfhosted. Cloud version is paid alternative, not gated features. |
| Self-hosting | ➖ | Selfhosting is fully supported and documented. Primary deployment model for community. |
| Governance | ➖ | VC-backed company (n8n GmbH, Berlin). Active community. License change was controversial but stable since. |

**Signal key:** ✅ opening · ➖ neutral · ⚠️ closing

---

## Sources

- **Website:** https://n8n.io
- **Documentation:** https://docs.n8n.io
- **Repository:** https://github.com/n8n-io/n8n
- **Docker image:** n8nio/n8n
- **Community:** https://community.n8n.io
- **Isolate n8n:** https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/configuration-examples/isolate-n8n
