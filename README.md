# MORNDEL v12.2.1 — HTML · PWA · Android Universal APK · GitHub Deployment

**The Calm, Private Personal OS You Own.**

[![Version](https://img.shields.io/badge/version-12.2.1-0d6b63)](#)
[![PWA](https://img.shields.io/badge/PWA-Offline--First%20%7C%20Installable%20%7C%20Share%20Target-0369a1)](PWA-GUIDE.md)
[![Android](https://img.shields.io/badge/Android-uk.morndel.app%20%7C%20API%2021--35%20%7C%20R8%20APK-046c4e)](#native-android-universal-apk-ukmorndelapp)
[![Accessibility](https://img.shields.io/badge/accessibility-WCAG%202.2%20AA%20%7C%2045%20Languages%20%7C%20Lite%20Mode-3730a3)](public/accessibility.html)

MORNDEL v12.2.1 unites **Time, Money, Mind, and Sound** in a single calm, zero-cloud, offline-first Personal OS—ready to ship simultaneously as a **Standalone Single-File HTML**, an **Installable HTTPS PWA** (GitHub Pages & Netlify), and a **Native Universal Android APK (`uk.morndel.app`)**.

---

## Repository Structure

```text
morndel/
├── .github/
│   ├── ISSUE_TEMPLATE/               # Bug, WCAG/EAA Accessibility, and Feature forms
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/
│       ├── ci.yml                    # Security, SHA-384 SRI, strict CSP & byte-parity gate
│       ├── deploy-pages.yml          # Auto-deploy HTTPS PWA to GitHub Pages (root or subpath)
│       ├── build-apk.yml             # Auto-build R8 Universal Release APK (uk.morndel.app)
│       └── lighthouse-ci.yml         # Automated Lighthouse performance & accessibility audit
├── public/                           # Production PWA & Netlify web root
│   ├── .nojekyll                     # Ensures /.well-known/security.txt is served on GitHub Pages
│   ├── .well-known/security.txt      # RFC 9116 vulnerability disclosure policy
│   ├── assets/                       # Content-hashed CSS/JS bundles, OG card & PWA screenshots
│   ├── icons/                        # Branded favicons, Apple touch, 192/512 any & maskable icons
│   ├── index.html                    # Main PWA entry (SHA-384 SRI, strict CSP)
│   ├── privacy.html                  # Privacy Policy & Responsible Disclosure
│   ├── accessibility.html            # WCAG 2.2 AA / EAA / EN 301 549 Accessibility Statement
│   ├── 404.html                      # Offline-safe 404 page
│   ├── manifest.webmanifest          # Full W3C manifest (icons, shortcuts, launch_handler, share_target)
│   ├── sw.js                         # Offline shell Service Worker (2.5s lie-fi fallback)
│   ├── version.json                  # Release manifest & SHA-384 SRI checksums
│   ├── _headers & _redirects         # Netlify strict security headers & clean routes
│   └── robots.txt & sitemap.xml
├── standalone/
│   └── MORNDEL-v12.2.1-Standalone.html   # Single-file offline HTML (strict SHA-256 CSP)
├── MORNDEL-Android-Studio-Project/   # Complete Kotlin + Gradle 8.9 Android APK project (API 21–35)
│   ├── app/src/main/assets/index.html      # Byte-identical to standalone/MORNDEL-v12.2.1-Standalone.html
│   ├── app/src/main/java/uk/morndel/app/   # MainActivity, AlarmReceiver, BootReceiver, AudioForegroundService
│   ├── app/src/main/res/                   # Branded mipmap icons (mdpi–xxxhdpi), styles, network config
│   ├── app/build.gradle.kts & proguard-rules.pro
│   └── macrobenchmark/                     # StartupBenchmark.kt (Cold/Warm startup + frame timing)
├── scripts/
│   ├── verify-netlify-build.mjs      # Zero-dependency forensic gate (Web + PWA + Standalone + Android)
│   ├── prepare-gh-pages.mjs          # GitHub Pages subpath PWA builder (preserves SHA-384 SRI)
│   └── dev-server.mjs                # Zero-dependency local preview server (http://127.0.0.1:4173)
├── netlify.toml                      # Netlify Continuous Deployment config (publish = "public")
├── lighthouserc.json                 # Lighthouse CI thresholds
└── package.json                      # Zero external npm dependencies (Node 20+)
```

---

## 1. GitHub Deployment (PWA + Automated APK CI)

```bash
cd morndel
npm run verify
git init -b main
git add .
git commit -m "release: MORNDEL v12.2.1 (HTML, PWA, Android APK & GitHub CI)"
git remote add origin https://github.com/<your-username>/morndel.git
git push -u origin main
```

1. **Enable GitHub Pages PWA:** Open **GitHub → Settings → Pages → Source** and choose **GitHub Actions**. Workflow `deploy-pages.yml` automatically adapts `manifest.webmanifest`, `sw.js`, and HTML links to your repo's `base_path` while preserving every SHA-384 SRI hash.
2. **Download Universal Android APK from CI:** Open **GitHub → Actions → Build MORNDEL v12.2.1 Universal Android APK** and download the `MORNDEL-v12.2.1-Universal-APK` artifact. To sign releases with your own keystore, add repository secrets `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, and `KEY_PASSWORD`.
3. **Optional Netlify Continuous Deployment:** Connect this GitHub repo in Netlify; `netlify.toml` automatically runs `npm run verify` and publishes `public/`.

---

## 2. Native Android Universal APK (`uk.morndel.app`)

* **Compatibility:** Android 5.0 Lollipop (`minSdk = 21`) through Android 15/16 (`compileSdk / targetSdk = 35`), Universal ABIs (`armeabi-v7a`, `arm64-v8a`, `x86`, `x86_64`), `versionCode = 1221`, `versionName = "12.2.1"`.
* **Complete 17-Method `MorndelAndroid` JS Bridge:** Native `reportFullyDrawn()`, edge-to-edge status/nav bar theme sync, `FLAG_SECURE` screen privacy, `FrameMetricsAggregator`, native haptics, exact alarm & countdown scheduling (`AlarmReceiver` + `BootReceiver`), foreground media playback service (`AudioForegroundService`), Bedtime/Wake DND & system volume routines, Android Share Sheet intake into Notepad, and native HTTPS/ICY metadata helpers.
* **Local Build:** Open `MORNDEL-Android-Studio-Project/` in Android Studio or run:
  ```bash
  cd MORNDEL-Android-Studio-Project
  gradle :app:assembleRelease
  ```

---

## 3. Standalone Single-File HTML

Double-click `standalone/MORNDEL-v12.2.1-Standalone.html` in any modern browser to run MORNDEL 100% offline with zero server required.

---

## 4. Build Integrity (`v12.2.1`)

* **PWA JS Bundle:** `/assets/morndel.70cc4ba13d.js` (`669,547` B gzip · `sha384-cThThrqCO6Zlqpl8jvNAMN2csPAnYsk5gCzjybX1cOyGKV8ud72UlzK9V2zTZhPM`)
* **PWA CSS Bundle:** `/assets/morndel.409613ef91.css` (`31,457` B gzip · `sha384-ao73e8rnU8EUfm2CpvyOMPn05bjXxOn8SjgeGEIWDzs+NmjH2WFem0lG3fmlfwFJ`)
* **Service Worker Cache:** `morndel-v1221-pwa-a5521263`
* **Standalone & Android Asset SHA-256:** `4a90c34ed34ae8e109020c4ddaeeffd0370159c498aa854c6418558d75056943`
* **Standalone Strict CSP Hash:** `'sha256-kXNYZH+8f8dgIh3/eVsdTwaqSzYvxU1OFgexRscwrj4='`
