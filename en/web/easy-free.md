# Web — Websites — Easy Free

Short, ready-to-use prompts using free tools, for beginners or a quick start.

> Status: Awaiting the first batch. Only Web (websites) prompts in the “Easy Free” category belong here, and each prompt must be in its own section.

## Template for adding a prompt

Copy this template for each new prompt, and do not stack prompts one after another without sections:

### [TEXT_HERE: prompt name]

- **Required classification:** platform | level (easy/detailed) | type (free/paid)
- **Goal:** [TEXT_HERE]
- **When to use it:** [TEXT_HERE]
- **Required tools:** [TEXT_HERE]
- **Variables:** [TEXT_HERE]

**Prompt:**

```text
[TEXT_HERE]
```

- **Notes:** [TEXT_HERE]
- **Source / contributor:** [TEXT_HERE]

## Prompts

### Strict CORS on the server — [web | easy | free]

- **Goal:** no cross-origin hole in the web/API server.
- **Prompt:** In the web and API server of {project name}, never set `Access-Control-Allow-Origin: *` together with `Access-Control-Allow-Credentials: true`. Define an exact origin allowlist for production and development through environment variables, and reject unused headers and HTTP methods.
- **Source:** Gemini batch 03.

### HSTS and permanent HTTPS — [web | easy | free]

- **Goal:** browsers never fall back to plain HTTP on the production domain.
- **Prompt:** On the production domain of {project name}, permanently redirect HTTP to HTTPS with `301`, and send `Strict-Transport-Security: max-age=31536000; includeSubDomains` on HTTPS responses only, never on HTTP responses. Verify every subdomain supports HTTPS before enabling `includeSubDomains` or `preload`.
- **Source:** Gemini batch 04; MDN Web Docs — https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security

### Bundle budget and code splitting — [web | easy | free]

- **Goal:** the first page stays light and fast.
- **Prompt:** In the {project name} web app, cap the initial JavaScript loaded on the home page (for example 200KB gzipped as a starting limit), and lazy-load secondary routes, admin panels, and heavy charts with dynamic imports. Never add a whole library just to call one function that can be imported alone or written locally.
- Batch 16 update: adapt loading to network speed and device capability, deferring non-critical parts until first interaction completes without layout shift. Verify by measuring bundle size and CLS on a slow network and weak device.
- **Source:** Gemini batches 05 and 16.

### Permissions-Policy browser capability lockdown — [web | easy | free]

- **Goal:** embedded scripts and iframes cannot request device permissions behind the user.
- **Prompt:** On the {project name} site, send a `Permissions-Policy` header disabling unneeded browser capabilities by default (for example `microphone=(), camera=(), geolocation=()`). If a feature is required, scope it to your own origin only `(self)` or to explicitly trusted origins.
- **Source:** Gemini batch 06; MDN Web Docs — https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy

### Build bundle scan for leaked secret env vars — [web | easy | free]

- **Goal:** no secret key ever ships to the browser.
- **Prompt:** In modern {project name} web projects, never put a secret key behind client-exposed prefixes such as `NEXT_PUBLIC_`, `VITE_`, or `REACT_APP_`. Add an automated post-build step that scans the output files (`dist/` or `.next/static/`) for secret key patterns and fails the deploy pipeline on any match.
- **Source:** Gemini batch 07.

### Cross-Origin-Opener-Policy window isolation — [web | easy | free]

- **Goal:** external pages cannot reach your app window through `window.opener`.
- **Prompt:** In {project name} responses, send `Cross-Origin-Opener-Policy: same-origin` to stop external pages accessing your window via `window.opener`. If the site relies on popups for payment or external sign-in (OAuth), use `same-origin-allow-popups` as the balanced alternative.
- **Source:** Gemini batch 08; MDN Web Docs — https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Opener-Policy

### Standard autocomplete attributes in account forms — [web | easy | free]

- **Goal:** password managers fill credentials safely and users are never blocked from pasting.
- **Prompt:** In {project name} account forms, add standard `autocomplete` attributes (`email`, `username`, `current-password`, `new-password`, `one-time-code`) so password managers and browsers autofill safely, and never block pasting a password (`onPaste`) in sign-in fields.
- **Source:** Gemini batch 08.

### Cross-Origin-Resource-Policy for private resources — [web | easy | free]

- **Goal:** external sites cannot load your sensitive resources in `no-cors` mode.
- **Prompt:** In {project name} API and private-file responses, send `Cross-Origin-Resource-Policy: same-origin` (or `same-site` only for resources shared across your own subdomains) to stop external sites loading sensitive resources and reduce XS-Leaks/XSSI risk.
- **Source:** Gemini batch 09; MDN Web Docs — https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Resource-Policy

### Self-hosted fonts without text flash — [web | easy | free]

- **Goal:** text appears instantly and no third-party font host sees your visitors.
- **Prompt:** In {project name}, prefer self-hosting `WOFF2` font files instead of external providers that reduce privacy and add a DNS lookup. Set `font-display: swap` and preload only the core fonts so text shows immediately without delay.
- **Source:** Gemini batch 10.

### Protected cookie prefixes (__Host- and __Secure-) — [web | easy | free]

- **Goal:** session cookies a subdomain cannot overwrite or read.
- **Prompt:** In {project name}, harden sensitive session cookies with the `__Host-` name prefix, which forces the browser to require `Secure`, `Path=/`, and no `Domain` attribute so subdomains cannot replace or read the cookie; use `__Secure-` to bind to HTTPS only when a specific subdomain is needed.
- **Source:** Gemini batch 11; MDN Web Docs — https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie

### Scheduled maintenance mode with 503 and Retry-After — [web | easy | free] [B-W]

- **Goal:** users and search engines see a planned temporary stop, not a permanent failure.
- **Prompt:** During upgrades of {project name} that require downtime, serve a temporary maintenance page with HTTP `503`, a `Retry-After` header (seconds or an HTTP date), and `Cache-Control: no-store` so the maintenance page is never cached. Verify while maintenance is on by checking the domain with `curl -I` and confirming `503`, `Retry-After`, and no caching.
- **Source:** Gemini batch 12; MDN Web Docs — https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/503 and https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Retry-After

### Native sharing with the Web Share API — [web | easy | free] [C-W]

- **Goal:** one-tap sharing through the system sheet, with a fallback that always works.
- **Prompt:** Implement page and product sharing in {project name} with `navigator.canShare()` and `navigator.share()` in an HTTPS context on user tap, plus an automatic fallback that copies the link to the clipboard in unsupported browsers. Verify by tapping the button on a supporting phone and seeing the system sheet, and on a desktop browser seeing the link copied with a confirmation message.
- **Source:** Gemini batch 13; MDN Web Docs — https://developer.mozilla.org/en-US/docs/Web/API/Web_Share_API
