---
parent: "Mobile"
grand_parent: "Technology Catalog"
title: "OpenBoard"
trajectory: "stable"
category: "mobile/keyboard"
status: "stable"
license: "GPL-3.0"
source: "https://github.com/openboard-team/openboard"
repository: "https://github.com/openboard-team/openboard"
documentation: "-"
docker_image: "-"
community: "-"
autonomy_level: "A3"
transparency_level: "T2"
depends_on: []
optional_deps: []
depended_by: []
critical_criteria: ["Visibility", "External Dependencies"]
last_verified: "never"
---

# OpenBoard

> **TAS Score: S3/3 · D5/5** · A3 / T2
> **Critical criteria for this category:** Visibility, External Dependencies.

## Brief Description

Open-source Android keyboard based on AOSP keyboard. No internet permission, no data collection. Simple and lightweight. Largely superseded by HeliBoard, which continues active development.

## Architectural Role

Client-side input layer: keyboard. No network access.

## Technical Autonomy

- [x] Works without internet (no network permission)
- [x] Stores data locally
- [x] Does not require external accounts
- [x] Allows data export (settings)
- [x] Provides offline updates (F-Droid)

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ✅     | Switch anytime. |
| Exit                  | ✅     | Standard Android keyboard. |
| Recoverability        | ✅     | Reinstall from F-Droid. |
| Visibility            | ✅     | Fully open-source. |
| External Dependencies | ✅     | Zero. |

**Rating key:** ✅ fully meets · ⚠️ partially meets or requires configuration · ❌ does not meet

## Configuration (Minimal)

Install from F-Droid. Select as default keyboard. Consider migrating to HeliBoard for active development.

## Related Recipes

- [Mobile Apps](../mobile.html)

## Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [HeliBoard](heliboard.md) | A3 / T2 | Actively maintained fork. More features. Recommended. |

---
## Trajectory
**Direction: stable**

No signal changed in the last 3 years according to the trajectory signals.

Background: development has largely stopped, and HeliBoard has taken over as the maintained fork. Use HeliBoard for new installations.

**Signal assessment:**
| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | GPL-3.0. |
| Feature gating | ➖ | All features free. |
| Self-hosting | ➖ | Client app. |
| Governance | ➖ | Unmaintained. HeliBoard is the successor. |
**Signal key:** ✅ opening · ➖ neutral · ⚠️ closing
---

## Sources

- **Website:** https://github.com/openboard-team/openboard
- **Repository:** https://github.com/openboard-team/openboard
- **Docker image:** none
