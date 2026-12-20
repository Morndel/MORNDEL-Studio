# Contributing to MORNDEL

Thank you for helping keep MORNDEL calm, private, accessible, and offline-first.

## Core Engineering Principles

1. **Zero Cloud & Zero Tracking:** Never add analytics, ad SDKs, telemetry beacons, or mandatory accounts.
2. **Clean Slate by Default:** Every fresh device must boot with empty user data and store all personalisation strictly on-device.
3. **Strict Security Hygiene:** Keep zero inline `on*` handlers, zero `eval()`, zero `'unsafe-inline'` in `script-src`, and route every external network call through `secureEgressFetch()`.
4. **Universal Accessibility:** Maintain parity across **Full Mode** and **Lite Easy Mode**, keyboard navigation, ARIA announcements, RTL scripts, and Safe Glow (`<3 Hz`).

## Local Development

```bash
# Run the zero-dependency local preview server (http://127.0.0.1:4173)
npm run dev

# Run the full security, SRI, CSP, and integrity verification gate
npm run verify
```

## Updating Assets

Whenever `public/assets/*.js` or `public/assets/*.css` changes:

1. Update the content hash filename in `public/assets/`.
2. Update the SHA-384 SRI hashes in `public/index.html` and `public/version.json`.
3. Bump `CACHE_NAME` and `PRECACHE_URLS` in `public/sw.js`.
4. Run `npm run verify` until it exits `0`.
