# Changelog

All notable changes to MORNDEL are documented in this file.

## [12.2.1] - 2026-12-20

### Added
* **Unified Multi-Platform Release (HTML · PWA · Android Universal APK · GitHub CI/CD):** Promoted the complete hardened codebase to **MORNDEL v12.2.1** with byte-for-byte parity across `standalone/MORNDEL-v12.2.1-Standalone.html`, `MORNDEL-Android-Studio-Project/app/src/main/assets/index.html`, and the `public/` PWA web root.
* **Native Android Universal APK Project (`uk.morndel.app`, API 21–35, `versionCode = 1221`):** Complete Kotlin/Gradle 8.9 project implementing all 17 `MorndelAndroid` `@JavascriptInterface` bridge methods (`onAppReady`/`reportFullyDrawn`, `syncThemeChrome`, `isPowerSaveMode`, `performHaptic`, `getHardwareDeviceId`, `setScreenPrivacyFlag`, `setKeepScreenOn`, `getFrameMetricsSummary`, `updateAudioService`, `syncExactAlarms`, `getWakeAutomationStatus`, `openAndroidPermission`, `syncWakeRoutines`, `runWakeRoutineNow`, `restoreWakeAudioAndDnd`, `fetchIcyMetadata`, `fetchOfficialData`), `AlarmReceiver`, `BootReceiver`, `AudioForegroundService`, custom branded mipmap icons (`mdpi`–`xxxhdpi`), R8 ProGuard keep rules, and `StartupBenchmark.kt`.
* **4 GitHub Actions Workflows:** `ci.yml` (security/SRI/CSP/parity gate), `deploy-pages.yml` (automated subpath-safe GitHub Pages PWA), `build-apk.yml` (automated JDK 17 + Gradle 8.9 R8 Release APK artifact), and `lighthouse-ci.yml` + `lighthouserc.json`.

## [12.1.0] - 2026-12-20

### Added
* **Dedicated Accessibility Statement (`/accessibility.html`):** Formal WCAG 2.2 Level AA, EU Accessibility Act (Directive (EU) 2019/882), EN 301 549, and UK Equality Act 2010 conformance page with transparent known limitations, feedback process, and review dates.
* **Zero-Loss Multi-Store Persistence & Exact Session Resume:** Unified `normalizeLoadedState()` across all 6 load/import/sync paths; monotonic `_saveSeq`/`_savedAt` + FNV-1a checksum multi-slot recovery; IndexedDB newest-snapshot reconciliation on boot; `QuotaExceededError` sketch spillover protection; synchronous flush on `pagehide`, `beforeunload`, `freeze`, and `visibilitychange`; exact restoration of active workspace, sub-views, scroll position, live timers/stopwatches, focused inputs, and active puzzle boards.
* **Custom Brand Emblem & PWA Media Suite:** Branded app bar emblem, favicons (32/64), Apple touch icon (180), maskable & standard PWA icons (192/512), Open Graph social card, and desktop/mobile manifest screenshots.
* **One-Time iOS Safari Permanence Tip:** Non-intrusive toast guiding non-standalone iOS Safari users to Add to Home Screen to avoid WebKit 7-day ITP storage eviction.

### Changed
* **100% Optional, Once-Per-Device Quick Setup:** Removed all required fields and modal locks from initial profile setup; added `morndel_device_opened_v1` guard across `localStorage` and `IndexedDB` so returning devices are never re-prompted.
* **No Silent Profile Lockout:** Stopped automatically setting `configLocked = true` during initial setup while preserving non-extractable `HMAC-SHA-256` device sealing.
* **RFC 9116 `security.txt`:** Updated contact to live HTTPS disclosure endpoint `https://morndel.netlify.app/privacy.html#security` and added in-app links inside the Legal & Accessibility modal.
* **Encrypted Vault Deferred Boot:** Fixed deferred service startup (`startDeferredBootServices()`) so AES-256-GCM at-rest vault users receive identical alarms, sync, swipe, and self-update parity after passphrase unlock.
