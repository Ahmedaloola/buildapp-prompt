# Web — Websites — Detailed Paid

Detailed step-by-step prompts using paid tools or services.

> Status: Awaiting the first batch. Only Web (websites) prompts in the “Detailed Paid” category belong here, and each prompt must be in its own section.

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

### Technical SEO and canonical readiness — [web | detailed | paid]

- **Goal:** public pages index once, cleanly, with shareable metadata.
- **Prompt:** For indexable public pages in {project name}, set an absolute `canonical` tag per page to avoid duplicate content, ship `robots.txt` blocking the admin panel and private routes, and auto-update `sitemap.xml`. Give every page unique `title`, `description`, and Open Graph tags, and make core content available in the returned HTML without depending entirely on late browser fetching.
- **Source:** Gemini batch 04.

### Healthchecks and graceful shutdown — [web | detailed | paid]

- **Goal:** deploys and restarts never drop in-flight requests.
- **Prompt:** In the {project name} server, expose two separate endpoints: `/healthz` proving the process is alive and responding immediately, and `/readyz` verifying the database and critical dependencies. Handle `SIGTERM` by stopping new requests, finishing in-flight ones, then closing database connections cleanly before restart during deploys.
- **Source:** Gemini batch 05.

### Safe Service Worker caching, no private data — [web | detailed | paid]

- **Goal:** offline speed without leaking one user's data to the next.
- **Prompt:** If the {project name} site uses a Service Worker for offline support or speed, cache only public static interface files (CSS/JS/public images). Never store account-private API responses or token-protected content in shared Cache Storage, and clear the cache on sign-out so a previous user's data never appears on a shared device.
- **Source:** Gemini batch 06.

### No-store caching for sensitive responses — [web | detailed | paid]

- **Goal:** private data never sits in browser or intermediary caches.
- **Prompt:** On the {project name} site, send `Cache-Control: no-store, private` on every API response carrying account, payment, token, or profile data, and on admin pages, so sensitive data is never kept in browser cache or CDN/proxy intermediaries on shared devices and networks.
- **Source:** Gemini batch 07.

### Core Web Vitals CI gate — [web | detailed | paid]

- **Goal:** main-page performance never regresses past the agreed threshold.
- **Prompt:** Before merging main interface changes in {project name}, run automated measurement (such as Lighthouse CI) on core pages for LCP, CLS, and INP, and block the merge when performance regresses past the agreed threshold.
- **Source:** Gemini batch 09.

### BREACH awareness for compressed responses — [web | detailed | paid]

- **Goal:** short secrets cannot be inferred from compression size differences.
- **Prompt:** In {project name}, never mix short secrets or static CSRF tokens into the same compressed (`Gzip`/`Brotli`) HTML/JSON response that reflects user-controlled input in the same request. Keep CSRF tokens in separate headers or cookies, or randomize the token per request (masking), so the secret cannot be inferred from compression size differences.
- **Source:** Gemini batch 11.

### External synthetic check after deployment — [web | detailed | paid] [B-W]

- **Goal:** deployment success is measured from outside the server, as users see it, not only inside the pipeline.
- **Prompt:** After every production deployment of {project name}, run an external automated check from CI or an outside monitoring service that visits the home page, tests a public read API endpoint, and validates the TLS certificate; block the success announcement if any step fails. Verify on staging by simulating a bad response or an expired certificate and confirming the pipeline stops automatically.
- **Source:** Gemini batch 12.

### Edge protection with a web application firewall (WAF) — [web | detailed | paid] [A-W]

- **Goal:** common attacks are stopped at the edge before reaching the server, without blocking legitimate customers.
- **Prompt:** Enable a WAF in front of {domain} for {project name} through a CDN/edge provider (pricing and plans `[verify live at build time]`), start rules in log/monitor mode to tune legitimate exceptions, then enforce blocking on admin paths and common injection attempts. Verify that normal customer traffic passes unblocked and that a test request carrying a known attack pattern is logged as blocked.
- **Source:** Gemini batch 12.

### Session replay with automatic personal-data masking — [web | detailed | paid] [C-W]

- **Goal:** see friction points without recording users' personal data.
- **Prompt:** Diagnose interface friction in {project name} on the web with a paid session replay service (limits and pricing `[verify live at build time]`) with default masking of all inputs and sensitive text enabled before data leaves the browser. Verify with a test recording of a sign-in page or form and confirm fields and personal data appear fully masked in the tool dashboard.
- **Source:** Gemini batch 13.

### Managed search engine sync with protected indexing keys — [web | detailed | paid] [B-W]

- **Goal:** fast search with a frontend key that cannot write or delete.
- **Prompt:** Implement fast search in {project name} with a paid managed search engine (plans and limits `[verify live at build time]`), pushing changes from the server only and giving the frontend a scoped search-only key. Verify by attempting to add or delete a record with the frontend key and confirming the engine rejects it.
- **Source:** Gemini batch 14.

### Image transformation and delivery through a managed media service — [web | detailed | paid] [B-W]

- **Goal:** only known image sizes exist, never endless variants draining quota.
- **Prompt:** Resize and convert user images in {project name} with a paid media processing service (cost by transformation and bandwidth `[verify live at build time]`) behind a strict allowlist of permitted sizes and formats. Verify by requesting a size not on the allowlist and confirming the transformation is rejected.
- **Source:** Gemini batch 14.

### Semantic search through a vector database — [web | detailed | paid] [C-W]

- **Goal:** meaning-based search that never leaks one user's snippets to another.
- **Prompt:** Implement meaning-based search over {project name} content with a paid text-embedding service and vector database (pricing `[verify live at build time]`), applying `tenant_id` or `user_id` permission filtering on the server before returning results. Verify by searching from another account and confirming no snippet it does not own appears.
- **Source:** Gemini batch 14.

### Internal panels and dev tools isolated behind a zero-trust proxy — [web | detailed | paid] [B-W]

- **Goal:** staging environments and internal tools never appear on the public internet at all.
- **Prompt:** Close {project name} staging environments and internal tools to the public internet with a paid zero-trust access proxy service (plans `[verify live at build time]`) requiring organizational identity and two-factor authentication before the sign-in page even appears. Verify by opening the staging URL from an unauthorized browser and confirming the protection layer intercepts it before it reaches the server.
- **Source:** Gemini batch 15.
