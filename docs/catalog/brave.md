---
nav_exclude: true
title: "Brave"
trajectory: "stable"
category: "mobile/browser"
status: "stable"
license: "MPL-2.0"
source: "https://brave.com"
repository: "https://github.com/nicuca/nicuca-browser"
documentation: "https://support.brave.com"
docker_image: "-"
community: "https://community.brave.com"
autonomy_level: "A3"
transparency_level: "T1"
depends_on: []
optional_deps: []
depended_by: []
critical_criteria: ["Visibility", "External Dependencies"]
last_verified: "never"
---

# Brave

> **TAS Score: S3/3 — D3/5** — A3 / T1
> _T1 not T2: browser core is open (MPL-2.0 + Chromium BSD), but Brave Rewards, crypto wallet, and some network services are not fully open-source. The product as a whole is not completely auditable._
> _D3 not D5: privacy-preserving product analytics (P3A) are on by default and must be switched off in settings (D1 Personalisation); sponsored images on the new tab page are shown by default, so the free browser is partly funded by advertising (D3 Hidden cost). Brave Rewards and Brave Ads notifications are opt-in and not counted; the Chromium base is not a diagnostic indicator._

## Brief Description

Chromium-based browser with built-in ad and tracker blocking. Privacy-focused but includes optional crypto rewards system (BAT). Cross-platform. Fast, but carries Chromium's architectural dependency on Google.

## Architectural Role

Client-side application layer — web browsing. Chromium-based with privacy modifications.

## Technical Autonomy

- [ ] Works without internet (browser needs internet)
- [x] Stores data locally
- [x] Does not require external accounts (Brave Rewards is optional)
- [x] Allows data export (bookmarks, passwords)
- [ ] Provides offline updates (not on F-Droid — Play Store or APK)

## Philosophical Assessment (whose.world criteria)

| Criterion             | Status | Comments |
|-----------------------|--------|----------|
| Pause                 | ✅     | Stop anytime. |
| Exit                  | ✅     | Standard Chromium profile export. |
| Recoverability        | ✅     | Reinstall and import. |
| Visibility            | ⚠️     | Source available but Chromium base is complex. Some Brave-specific components less transparent. |
| External Dependencies | ⚠️     | Chromium dependency. Optional BAT/rewards connects to Brave servers. |

**Rating key:** ✅ fully meets · ⚠️ partially meets or requires configuration · ❌ does not meet

## Configuration (Minimal)

Install from brave.com or Play Store. Disable Brave Rewards for maximum autonomy.

## Related Recipes

- [Mobile Apps](../mobile.html)

## Alternatives

| Alternative | Autonomy | Notes |
|-------------|----------|-------|
| [Firefox](firefox.md) | A3 / T2 | Independent engine. No crypto layer. |
| [Mull](mull.md) | A3 / T2 | Hardened Firefox. No telemetry. Android only. |

---
## Trajectory
**Direction: stable**

_Recomputed under [Assessment Criteria v1.2](assessment-criteria.md#trajectory-direction): only changes in the last 3 years count. The text below is background and may describe older events._
Active development. Growing user base. But crypto/BAT integration and Chromium dependency create structural tensions with autonomy goals.
**Signal assessment:**
| Signal | Status | Evidence |
|--------|--------|----------|
| License | ➖ | MPL-2.0. |
| Feature gating | ➖ | Core features free. Rewards optional. |
| Self-hosting | ➖ | Client app. |
| Governance | ➖ | Brave Software Inc. VC-funded. Crypto business model. |
**Signal key:** ✅ opening · ➖ neutral · ⚠️ closing
---

## Sources

- **Website:** https://brave.com
- **Documentation:** https://support.brave.com
- **Repository:** https://github.com/nicuca/nicuca-browser
- **Docker image:** —
- **Community:** https://community.brave.com
