---
parent: "Media & Content"
grand_parent: "Technology Catalog"
title: "Simple Gallery"
trajectory: "stable"
category: "applications/photos"
status: "stable"
license: "GPL-3.0"
source: "https://github.com/SimpleMobileTools/Simple-Gallery"
repository: "https://github.com/SimpleMobileTools/Simple-Gallery"
documentation: "-"
docker_image: "-"
community: "https://github.com/SimpleMobileTools/Simple-Gallery/discussions"
autonomy_level: "A3"
transparency_level: "T2"
depends_on: []
optional_deps: []
depended_by: []
critical_criteria: ["Exit", "Recoverability"]
last_verified: "never"
---

# Simple Gallery

> **TAS Score: S3/3 · D5/5** · A3 / T2
> **Critical criteria for this category:** Exit, Recoverability.

## Brief Description

Offline photo and video gallery for Android. No cloud, no tracking, no internet permission. Just view, organize, and edit your local media files. Part of the Simple Mobile Tools suite (now forked as Fossify after acquisition).

## Architectural Role

Client-side application layer: media viewer. Purely local, no network component.

## Technical Autonomy

- [x] Works without internet (no network access at all)
- [x] Stores data locally (views device storage only)
- [x] Does not require external accounts
- [x] Allows data export (standard file formats on device)
- [x] Provides offline updates (F-Droid)

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ✅     | Nothing to pause: purely local. |
| Exit                  | ✅     | Photos are standard files. No app lock-in. |
| Recoverability        | ✅     | Nothing stored in app: reads filesystem. |
| Visibility            | ✅     | Fully open-source. |
| External Dependencies | ✅     | Zero network dependencies. |

**Rating key:** ✅ fully meets · ⚠️ partially meets or requires configuration · ❌ does not meet

## Configuration (Minimal)

Install from F-Droid (search "Fossify Gallery": the maintained fork).

## Related Recipes

- [Mobile Apps](../mobile.html)

## Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [Ente Photos](ente-photos.md) | A3 / T2 | Adds encrypted cloud backup. |
| [Immich](immich.md) | A3 / T2 | Google Photos replacement with server. |

---
## Trajectory
**Direction: stable**

No signal changed in the last 3 years.

Background: the original Simple Mobile Tools was sold to ZipoApps in December 2023, just before the window, and the community forked it as Fossify. The Fossify fork scored here is GPL-3.0 and actively maintained.

**Signal assessment:**
| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | GPL-3.0. Fork preserved the license. |
| Feature gating | ➖ | All features free. |
| Self-hosting | ➖ | Client app, nothing to host. |
| Governance | ➖ | Original sold to ZipoApps in December 2023, just before the window; the Fossify fork scored here is community-governed. |
**Signal key:** ✅ opening · ➖ neutral · ⚠️ closing
---

## Sources

- **Website:** https://github.com/FossifyOrg/Gallery
- **Repository:** https://github.com/FossifyOrg/Gallery
- **Docker image:** none
- **Community:** https://github.com/FossifyOrg/Gallery/discussions
