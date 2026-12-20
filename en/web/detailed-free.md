# Web — Websites — Detailed Free

Detailed step-by-step prompts using free tools.

> Status: Awaiting the first batch. Only Web (websites) prompts in the “Detailed Free” category belong here, and each prompt must be in its own section.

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

### Asset caching and load performance — [web | detailed | free]

- **Goal:** instant repeat loads without stale pages or layout shift.
- **Prompt:** In {project name}, serve hashed static assets (JS/CSS) with `Cache-Control: public, max-age=31536000, immutable`, and HTML with revalidation (`no-cache` or `must-revalidate`) so updates land immediately. Fix image `width`/`height` to prevent layout shift (CLS), and defer below-the-fold images and elements with `loading="lazy"`.
- Batch 16 update: for cacheable data use stale-while-revalidate with selective version-key invalidation, and never store account-private data in shared cache. Verify by updating the data and measuring cache-hit rate and version consistency after revalidation.
- **Source:** Gemini batches 03 and 16.

### Open redirect prevention — [web | detailed | free]

- **Goal:** login return paths cannot bounce users to attacker sites.
- **Prompt:** In {project name} sign-in and return routes (such as `?next=` or `?redirect=`), never pass the value straight to `window.location` or `res.redirect`. Validate on the server that the destination is an internal relative path starting with a single `/` (not `//`, no external protocol) or matches an explicit domain allowlist, and reject anything else back to the home page.
- **Source:** Gemini batch 04.

### Subresource Integrity for external resources — [web | detailed | free]

- **Goal:** a tampered CDN file never runs on the site.
- **Prompt:** If {project name} must load JavaScript or CSS from an external CDN (self-hosting is preferred), add `integrity="sha384-..."` with `crossorigin="anonymous"` to the `<script>` or `<link>` tag. The browser verifies the cryptographic hash and refuses to run the file if it was tampered with or the supply chain was compromised.
- **Source:** Gemini batch 05; MDN Web Docs — https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Subresource_Integrity

### Admin routes isolated and guarded on the server — [web | detailed | free]

- **Goal:** hiding admin buttons is never the protection.
- **Prompt:** In {project name}, never rely on hiding admin panel buttons in the frontend or putting them behind a secret URL; check the `admin` role on the server for every admin API and route before returning a single byte. Where possible, separate the admin panel onto its own subdomain with shorter-lived sessions and stricter rate limits.
- **Source:** Gemini batch 06.

### WCAG 2.2 AA accessibility compliance — [web | detailed | free]

- **Goal:** web interfaces usable by everyone, verified against a real standard.
- **Prompt:** When building and reviewing {project name} web interfaces, follow W3C WCAG 2.2 level AA across its four principles (perceivable, operable, understandable, robust), especially never hiding the focused element behind fixed bars, allowing authentication without complex cognitive tests where possible, and providing clear text alternatives for images and media.
- **Source:** Gemini batch 07; W3C WCAG 2.2 — https://www.w3.org/TR/WCAG22/

### Safe cross-window postMessage communication — [web | detailed | free]

- **Goal:** window messaging never leaks data to or accepts commands from the wrong origin.
- **Prompt:** If {project name} uses `window.postMessage` between a window and an `<iframe>`, always set the explicit target origin when sending instead of `'*'` for any non-public data. In the `message` listener, first verify `event.origin` matches the allowlist exactly, then validate the data structure before acting on it.
- **Source:** Gemini batch 08.

### DOM security for user-supplied links — [web | detailed | free]

- **Goal:** injected `javascript:` or `data:` links never execute in the page.
- **Prompt:** In {project name} web interfaces, before passing any link from users or the database into `href` or `src`, verify the protocol is `https:`, `http:`, or a relative path only, and reject dangerous `javascript:` and `data:` protocols that run scripts on click.
- **Source:** Gemini batch 09.

### OWASP Top 10 web risk review — [web | detailed | free]

- **Goal:** every relevant web risk becomes a real test, not a theory list.
- **Prompt:** Before launching the {project name} website or web app, review it against the current OWASP Top 10 (2025) risk categories — broken access control, cryptographic failures, injection, insecure design, and security misconfiguration among them — and turn each relevant risk into an actual test case.
- **Source:** Gemini batch 10; OWASP Top 10 — https://owasp.org/projects/top-ten

### Cross-Origin-Embedder-Policy isolation — [web | detailed | free]

- **Goal:** page isolation for advanced features without breaking embedded resources.
- **Prompt:** When {project name} needs page isolation (such as features requiring `crossOriginIsolated`), send `Cross-Origin-Embedder-Policy: require-corp` only after confirming every embedded external resource sends a `CORP` header or is requested with CORS (`crossorigin`). Trial it first as `Cross-Origin-Embedder-Policy-Report-Only` so external images and fonts do not break.
- **Source:** Gemini batch 10; MDN Web Docs — https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Embedder-Policy

### SVG upload XSS guard — [web | detailed | free]

- **Goal:** user-uploaded SVG never executes script inside the site origin.
- **Prompt:** Never render user-uploaded `SVG` files directly inside an `<iframe>`, `<object>`, or inline `<svg>` in {project name}, because SVG can execute JavaScript. Convert uploaded images to a safe raster format (`WebP`/`PNG`), or serve SVG through an `<img>` tag from a separate domain with `Content-Disposition: attachment` on direct download.
- **Source:** Gemini batch 11.

### Structured local storage and indexing with IndexedDB — [web | detailed | free] [B-W]

- **Goal:** large structured data locally, without blocking the interface or surviving sign-out.
- **Prompt:** Store large structured data in the {project name} browser with `IndexedDB` using asynchronous transactions, `IDBIndex` indexes, and explicit schema-upgrade handling inside `onupgradeneeded`, deleting private data stores on sign-out. Verify by opening a new schema version over old data and confirming data integrity with no interface-thread blocking.
- **Source:** Gemini batch 14; MDN Web Docs — https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API

### Security values generated only through the Web Crypto API — [web | detailed | free] [A-W]

- **Goal:** real cryptographic randomness, never `Math.random()` in any security path.
- **Prompt:** Create every random token, nonce, or cryptographic challenge in the {project name} browser with `window.crypto.getRandomValues()` and `SubtleCrypto` in an HTTPS context only, instead of insecure `Math.random()`. Verify by searching frontend code and confirming `Math.random()` is absent from every authentication or security path.
- **Source:** Gemini batch 15; MDN Web Docs — https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API

### Heavy processing off the main thread with Web Workers — [web | detailed | free] [B-W]

- **Goal:** large payloads never freeze the interface or delay input.
- **Prompt:** Move heavy processing in {project name} into `Web Workers` with an isolated interface context, passing large data by ownership transfer (Transferable Objects) instead of repeated copying. Verify by measuring Long Tasks and input response time while processing a large payload [live check at build time].
- **Source:** Gemini batch 16; MDN Web Docs — https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API
