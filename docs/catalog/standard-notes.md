---
parent: "Productivity"
grand_parent: "Technology Catalog"
title: "Standard Notes"
trajectory: "closing"
category: "applications/notes"
status: "stable"
license: "AGPL-3.0"
source: "https://standardnotes.com"
repository: "https://github.com/standardnotes"
documentation: "https://docs.standardnotes.com"
docker_image: "standardnotes/server"
community: "https://community.standardnotes.com"
autonomy_level: "A3"
transparency_level: "T2"
depends_on: []
optional_deps: ["docker"]
depended_by: []
critical_criteria: ["Exit", "Recoverability"]
last_verified: "never"
---

# Standard Notes

> **TAS Score: S3/3 · D4/5** · A3 / T2
> _(D4 not D5: acquired by Proton in 2024, a governance change inside the 3-year window (D5 Trajectory).)_
> **Critical criteria for this category:** Exit, Recoverability.

## Brief Description

End-to-end encrypted notes app. Cross-platform (Android, iOS, desktop, web). Self-hostable sync server. Plain text notes with optional rich editors. Longevity-focused: designed to last 100 years.

## Architectural Role

Application layer: notes and documents. E2E encrypted sync between devices.

## Technical Autonomy

- [x] Works without internet (local notes cached)
- [x] Stores data locally (on-device, encrypted)
- [x] Does not require external accounts (self-host option)
- [x] Allows data export (plain text, JSON, encrypted backup)
- [x] Provides offline updates (F-Droid, GitHub APK)

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ✅     | Notes stay on device. |
| Exit                  | ✅     | Export to plain text or JSON. |
| Recoverability        | ✅     | Encrypted backups. Version history. |
| Visibility            | ✅     | Fully open-source. |
| External Dependencies | ✅     | Self-hostable server. |

**Rating key:** ✅ fully meets · ⚠️ partially meets or requires configuration · ❌ does not meet

## Configuration (Minimal)

Client: install from F-Droid, App Store, or standardnotes.com.

Self-hosted server:
```yaml
services:
  standardnotes:
    image: standardnotes/server:latest
    ports:
      - "3000:3000"
    environment:
      - DB_HOST=db
```

## Related Recipes

- [Mobile Apps](../mobile.html)

## Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [Joplin](joplin.md) | A3 / T2 | Markdown notes. More features. Sync via Nextcloud/WebDAV. |
| [Obsidian](obsidian.md) | A3 / T1 | Knowledge graph. Proprietary but local-first. |

---
## Trajectory
**Direction: closing**

One signal changed in the last 3 years: Proton acquired Standard Notes in 2024, a closing governance signal. License (AGPL-3.0), features and self-hosting did not change; the self-hosted server still has all features.

Background: the project is funded by paid hosted plans, and all code is open source. Watch how Proton integrates it with its own services.

**Signal assessment:**
| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | AGPL-3.0, unchanged. |
| Feature gating | ➖ | Self-hosted has all features. |
| Self-hosting | ➖ | Server fully self-hostable. |
| Governance | ⚠️ | Acquired by Proton in 2024. |
**Signal key:** ✅ opening · ➖ neutral · ⚠️ closing
---

## Sources

- **Website:** https://standardnotes.com
- **Documentation:** https://docs.standardnotes.com
- **Repository:** https://github.com/standardnotes
- **Docker image:** standardnotes/server
- **Community:** https://community.standardnotes.com
