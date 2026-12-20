# Security Policy

## Supported Versions

| Version | Supported |
|---|---|
| `12.2.x` | Yes |
| `< 12.2.1` | No |

## Architecture Scope

MORNDEL is deployed as a **zero-backend static web application** (Netlify CDN) and an offline **Standalone HTML** build. There are no central user databases, authentication servers, or tracking endpoints.

Key client-side security controls verified automatically in CI (`npm run verify`):

* Strict `Content-Security-Policy` with zero `'unsafe-inline'` in `script-src`, `object-src 'none'`, `frame-ancestors 'none'`, and `worker-src 'self' blob:`
* SHA-384 Subresource Integrity (`integrity`) on all first-party CSS/JS bundles and pinned `hls.js@1.7.4`
* Single egress firewall gateway (`secureEgressFetch`) with `credentials: 'omit'` and `referrerPolicy: 'no-referrer'`
* Optional true at-rest `AES-256-GCM` encryption (`PBKDF2-SHA256`, 210,000 iterations) for all on-device user data
* Non-extractable `HMAC-SHA-256` device configuration seal stored in IndexedDB

## Reporting a Vulnerability (RFC 9116)

Please **do not** disclose security vulnerabilities in public GitHub issues.

* Canonical disclosure metadata: `public/.well-known/security.txt` (`https://morndel.netlify.app/.well-known/security.txt`)
* Policy URL: `https://morndel.netlify.app/privacy.html#security`
* Use GitHub **Private Vulnerability Reporting** (Security Advisories) if enabled on your repository, or add a monitored `mailto:` address to `public/.well-known/security.txt` before launch.
