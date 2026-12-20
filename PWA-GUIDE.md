# MORNDEL v12.2.1 — Progressive Web App (PWA) Deployment & Install Guide

## What Is Included in This PWA Build

* **Full Offline App Shell (`sw.js`, cache `morndel-v1210-pwa-0a1260cb`):** Precaches all core HTML, CSS, JS, manifest, and icons with a **2.5-second lie-fi network timeout** and `ignoreSearch` offline fallback so `/?source=pwa`, app shortcuts (`/?space=calendar`, etc.), and shared items open instantaneously offline.
* **Complete W3C Manifest (`manifest.webmanifest`):**
  * `any` + `maskable` icons at both `192x192` and `512x512` plus `180x180` Apple Touch Icon
  * Wide desktop (`1280x720`) & narrow mobile (`720x1280`) install-sheet screenshots
  * 4 OS App Shortcuts (Today, Alarms, Money, Radio)
  * `launch_handler: focus-existing` (prevents duplicate app windows)
  * **Web Share Target (`share_target`):** Share text or URLs from Android/Desktop directly into a new local MORNDEL Notepad entry
* **Zero-Cloud On-Device Persistence:** Each installed device keeps its own clean slate and zero-loss local storage (`localStorage` + `IndexedDB v2` + optional `AES-256-GCM` vault).

## How to Deploy

Unzip `MORNDEL-v12.2.1-PWA-Production.zip` and drop the folder into **Netlify → morndel → Deploys** (or publish to Cloudflare Pages / Vercel / any HTTPS host).

## How Users Install MORNDEL

* **Android (Chrome / Edge / Brave):** Tap the **📲** button in MORNDEL's top bar, or tap browser menu (`⋮`) → **Install app**.
* **iPhone & iPad (Safari):** Tap **Share (`↑`)** → **Add to Home Screen** (also exempts MORNDEL from Safari's 7-day ITP storage eviction).
* **Windows / macOS / Linux (Chrome / Edge):** Click the **Install** icon in the address bar or the **📲** button in MORNDEL's top bar.
* **Google Play / Microsoft Store Packaging:** Point [PWABuilder](https://www.pwabuilder.com/) or Bubblewrap at `https://morndel.netlify.app` once deployed; `manifest.webmanifest`, maskable icons, screenshots, and Service Worker satisfy store packaging checks out of the box.
