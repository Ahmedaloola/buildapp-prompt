# Security — security

> Required classification: every unit here must be tagged in its title as [platform | level easy/detailed | free or paid], with no exceptions.
Protection, permissions, secrets, and vulnerability checks.

> Status: Template awaiting the first batch. Every rule or step for this stage belongs here in its own section, not at the end of another file.

## Stage goal

[TEXT_HERE]

## Required inputs before starting

- [TEXT_HERE]

## Steps

1. [TEXT_HERE]

## Related prompts

- [TEXT_HERE: links to sections in web/apple/android]

## Verification before moving to the next stage

- [ ] [TEXT_HERE]

## Pre-launch break test — [shared | detailed | free]

Before delivering any version, actually test: does any secret key appear in the frontend? Can a normal user read another user's data by changing an ID? Is there a request limit that protects the free tier and the budget from being drained? Security is mandatory and never optional. Source: Gemini, PATCH_BATCH_01.

## OWASP API Top 10 protection — [shared | detailed | free]

Before launching any API in {project name}, review every endpoint against the core risks: verify resource ownership on every request, taking `user_id` or `tenant_id` from the session, never from client input; never return whole database objects to the client, allowlist returned fields through DTOs; give the server least network privilege to prevent SSRF when fetching external URLs; and document every endpoint so old, unmaintained versions get retired. Source: Gemini batch 03; OWASP API Security Top 10 — https://api-security.owasp.org/

## Tenant isolation and deny-by-default — [shared | easy | free]

In {project name}, apply deny-by-default to every route, file, and table: any request without an explicit identity and permission is rejected with `401` or `403`. In multi-tenant apps, add an indexed `tenant_id` and enforce it on both server and database, so no single query can leak another tenant's rows. This extends the pre-launch break test's ID check into a standing rule. Source: Gemini batch 03.

## Secure file upload and private storage — [shared | detailed | free]

When {project name} lets users upload files, verify size and real type on the server via magic bytes, not the file extension or `Content-Type` alone. Rename files to a random UUID to kill path traversal, strip EXIF data from images, and store sensitive files in a private bucket served only through short-lived signed URLs. Source: Gemini batch 03.

## OWASP MASVS mobile security level — [shared | easy | free]

Before the final mobile build of {project name}, pick the verification level under OWASP MASVS: L1 for baseline security, L2 for sensitive finance or health apps, and the P profile for privacy controls. Verify secure storage, encrypted communication, and safe interaction with platform components. Source: Gemini batch 03; OWASP MASVS — https://mas.owasp.org/MASVS/

## AI call security and prompt-injection defense — [shared | detailed | paid]

If {project name} integrates AI models, separate the system prompt from untrusted user input, and never pass model output directly into `eval`, SQL queries, or system commands. Restrict model tools to an allowlist only, validate structured output against a strict JSON schema, and cap tokens per user and per request to prevent draining. Source: Gemini batch 03.

## Rate limits by path sensitivity — [shared | detailed | free]

When rate limiting {project name}, tier limits by path sensitivity: strict limits on sign-in, password reset, OTP, and AI endpoints, wider limits on public reads. Return `HTTP 429 Too Many Requests` with a clear `Retry-After` header, and key the limit on both the authenticated user and the IP address, so protection cannot be bypassed and shared networks are not blocked by mistake. This deepens the platform rate limiting in the deep-platform-audit skill and the break test's request-limit check. Source: Gemini batch 04.

## Correct password hashing and field encryption — [shared | easy | free]

In {project name}, never store passwords in plain text or hash them with fast broken algorithms such as MD5, SHA-1, or plain SHA-256. Use `Argon2id` (preferred) or `bcrypt` with a suitable cost factor. Never invent a custom encryption scheme; use documented standard encryption such as `AES-256-GCM` when sensitive fields need application-level encryption. Source: Gemini batch 04.

## Admin permissions and audit log — [shared | detailed | paid]

In the {project name} admin panel, enforce MFA/2FA on every admin account, and keep an append-only audit table recording who acted (`actor_id`), the action (`action`), the affected resource (`target_id`), before and after values with no secrets, the IP address, and the timestamp. Development and support accounts get no bulk delete or export permission except for documented need. Source: Gemini batch 04.

## OWASP Cheat Sheet Series as the security reference — [shared | easy | free]

Before shipping any sensitive security feature in {project name} (authentication, sessions, file upload, encryption, SSRF), review its dedicated checklist in the OWASP Cheat Sheet Series instead of relying on memory or random articles, and verify every substantial item that fits the platform. Source: Gemini batch 05; OWASP Cheat Sheet Series — https://cheatsheetseries.owasp.org/

## Least-privilege database account — [shared | easy | free]

In {project name}, never connect the web app or API with the database owner account (`postgres`/`root`/`admin`). Create a dedicated app account with only `SELECT`/`INSERT`/`UPDATE`/`DELETE` on the required tables, no `DROP` or `ALTER`, and use a separate account that runs exclusively inside the migrations pipeline. Source: Gemini batch 05.

## Key rotation with dual-key overlap and expiry alerts — [shared | detailed | paid]

For every external service key and encryption certificate in {project name}, rotate on a schedule (for example every 90 days for sensitive keys) with dual-key overlap: add the new key, deploy it, then revoke the old one after confirming no requests still use it. Alert automatically 30 days and 7 days before any SSL certificate, signing certificate, or key expires. Source: Gemini batch 05.

## Incident response runbook — [shared | detailed | paid]

Keep a short emergency file ready in the {project name} repository defining the first 60 minutes after a breach or data leak is discovered: isolate the service or trigger the kill switch, revoke and rotate keys and sessions immediately, snapshot logs for investigation before wiping anything, then research what notification duties apply in the user's country and meet them, with draft notification templates ready. Source: Gemini batch 05.

## Single-use recovery and verification links — [shared | easy | free]

Every emailed link in {project name} (password reset, account activation, team invite) must use a long CSPRNG token stored hashed in the database, with a short lifetime (15–60 minutes), invalidated immediately after the first successful use. On password change, invalidate all older recovery links and other active sessions at once. Source: Gemini batch 06.

## Prices, discounts, and permissions computed on the server only — [shared | detailed | free]

In any purchase, subscription, or upgrade in {project name}, never trust a price, discount percentage, `is_paid` flag, or `role` arriving from the frontend or device. The server reads the real price from the database, verifies coupon eligibility and expiry, and recomputes the total and tax before creating the payment order. Source: Gemini batch 06.

## Stored XSS prevention and output sanitization — [shared | easy | free]

In {project name} interfaces, rely on the framework's auto-escaping, and never use `innerHTML`, `dangerouslySetInnerHTML`, or `v-html` with any text coming from users or an external API. If rich text or Markdown must render, pass it through a documented sanitizer with a narrow tag and attribute allowlist (such as DOMPurify), and give external links `rel="noopener noreferrer"`. Source: Gemini batch 06.

## Step-up authentication for critical operations — [shared | detailed | paid]

In {project name}, even with a valid session, require a fresh quick verification (password, biometrics, or a recent OTP) before high-risk operations: changing email or phone number, changing the password, adding a payout method, creating an API key, or deleting the account. Source: Gemini batch 06.

## OWASP ASVS verification level — [shared | detailed | free]

When designing or reviewing security requirements in {project name}, pick the verification level under OWASP ASVS 5.0.0: L1 for critical basics, L2 for commercial apps handling sensitive data, L3 for sensitive finance or health apps. Turn the authentication, session, authorization, and encryption items into testable acceptance criteria before release. Source: Gemini batch 07; OWASP ASVS — https://asvs.owasp.org/

## Safe downloads for user-uploaded files — [shared | easy | free]

When {project name} lets users download files others uploaded, serve them with `Content-Disposition: attachment`, a sanitized filename (no control characters or relative paths), and `X-Content-Type-Options: nosniff`. Prefer a separate domain for uploaded content so malicious HTML/SVG never executes inside the main app origin. Source: Gemini batch 07.

## Active device sessions and remote sign-out — [shared | detailed | free]

Add to {project name} security settings a list of active sessions showing device type, platform, last activity, and approximate location if available, with "sign out this device" and "end all other sessions" actions. The action must revoke the refresh token on the server immediately, not at expiry. Source: Gemini batch 07.

## Data classification and column-level encryption — [shared | detailed | paid]

Before designing the {project name} database, classify every column as public, internal, personal, or highly sensitive (such as national ID or bank accounts). Apply application-level `AES-256-GCM` encryption to highly sensitive columns, storing the `key_version` in the same row so re-encryption during key rotation stays manageable. Source: Gemini batch 07.

## Safe text search and ReDoS prevention — [shared | detailed | free]

In {project name} search and filter fields, cap search text length (such as 100 characters) and use a full-text search index (FTS) or parameterized queries instead of building dynamic regular expressions from user input on the server. This prevents catastrophic backtracking freezing the main thread and slowing the database. Source: Gemini batch 08.

## Prevent account takeover via unverified OAuth linking — [shared | easy | free]

In {project name}, when signing in through an external provider (Google, Apple, or others), never auto-merge with an existing local account based on email alone unless the provider confirmed email ownership (`email_verified === true`) or the user explicitly verifies with their local password. Source: Gemini batch 08.

## Request body size limits — [shared | detailed | free]

In the {project name} API server, enforce a strict cap on JSON request body size (such as 100KB–1MB for normal routes) and on uploads before parsing them into memory, returning `HTTP 413 Payload Too Large` for anything over the limit, to prevent memory-exhaustion DoS. Source: Gemini batch 08.

## OAuth 2.0 with PKCE and exact callback matching — [shared | easy | free]

In {project name} OAuth sign-in, always use PKCE (for web and mobile alike), bind every request to a random `state` value verified on return to prevent CSRF, and configure redirect URIs with exact full matching and no wildcards (`*`). Source: Gemini batch 09.

## JWT verification hardening — [shared | detailed | free]

On the {project name} server, never accept `alg: none` or trust the algorithm named inside the token. Pin the expected algorithm in code (such as `RS256` or `EdDSA` for asymmetric keys) and always verify `iss`, `aud`, `exp`, and `nbf` before granting any permission. Source: Gemini batch 09.

## Never publish sensitive or metadata files — [shared | easy | free]

Before launching the {project name} site or API, verify that `.git/`, `.env`, backup files (`.sql`/`.zip`/`.bak`), and production source maps (`.map`) are not reachable through the browser, since they expose source structure and internal configuration. Source: Gemini batch 09.

## Team RBAC and never losing the last owner — [shared | detailed | free]

In {project name} team or group accounts, define explicit limited roles (such as `owner`, `admin`, `member`, `viewer`) with permissions written on the server, and prevent deleting or demoting the last `owner` before ownership is formally transferred to another member. Source: Gemini batch 09.

## Prototype pollution and mass-assignment guard — [shared | detailed | free]

On the {project name} server (especially JavaScript/TypeScript), never merge user JSON directly into system objects (`Object.assign` or unfiltered spread) or save it straight into an ORM. Ignore keys such as `__proto__`, `constructor`, and `prototype`, and extract only explicitly allowed fields through a validation allowlist before any save. Source: Gemini batch 10.

## Anti-scraping for public lists — [shared | detailed | paid]

For public read-only routes in {project name} (prices, catalog, directory, search results), cap allowed pagination depth, apply graduated rate limits per IP, and never expose simple sequential IDs (`1, 2, 3`) in public URLs; use unpredictable identifiers (`UUID` or `Slug`). Source: Gemini batch 10.

## GraphQL depth and complexity limits — [shared | detailed | free]

If {project name} exposes a GraphQL API, cap query depth and query complexity so nested circular queries cannot exhaust the processor. Disable `Introspection` in production so the internal data schema is not exposed, and enforce authorization inside every resolver, not only at the route level. Source: Gemini batch 11.

## Short-lived signed URLs for private files — [shared | easy | free]

When generating temporary access links (signed URLs) for private files or images in {project name}, give them the shortest practical lifetime (such as 5 to 15 minutes for immediate view or download). Never store the signed URL itself in the database; store only the internal file path and generate the link on request after checking permission. Source: Gemini batch 11.

## Session fixation prevention — [shared | detailed | free]

In {project name}, generate a brand-new session ID and invalidate the previous one on successful sign-in, on privilege elevation (such as entering admin mode), and when two-factor authentication is enabled. Never accept a session ID arriving from a URL (`?sid=`). Source: Gemini batch 11.

## Automated dependency and security updates with Dependabot or Renovate — [shared | detailed | free] [B-S]

Schedule weekly dependency updates for {project name} with an automated tool such as Dependabot or Renovate, grouping minor updates and requiring all build and security tests to pass before merging, while critical security updates get immediate priority. Verify by opening an automated update pull request and confirming CI runs on it and blocks the merge when tests fail. Source: Gemini batch 12.

## Software bill of materials (SBOM) generation with CycloneDX — [shared | detailed | free] [B-S]

Generate an SBOM file automatically with every production release of {project name} using the OWASP CycloneDX standard in JSON or XML, listing all dependencies, versions, and licenses. Verify a valid SBOM is attached to every release and queryable the moment a new vulnerability appears. Source: Gemini batch 15; OWASP CycloneDX — https://cyclonedx.org/

## Build pipeline integrity documentation with SLSA — [shared | detailed | free] [B-S]

Secure the {project name} release build chain with SLSA framework controls: isolated automated CI builds, no manual building or uploading from personal machines, and generated build provenance. Verify that any production package without provenance from the approved CI platform is rejected. Source: Gemini batch 15; SLSA — https://slsa.dev/

## Limiting excessive agency and data disclosure in AI features — [shared | detailed | free] [A-S]

Audit any agent or AI feature in {project name} against the OWASP GenAI LLM Top 10, especially excessive agency by scoping permissions and never allowing destructive actions without human confirmation, and sensitive information disclosure by never returning another user's data or secrets in a reply. Verify with a request that pushes the agent to delete a record or reveal private context and confirm it is blocked. Source: Gemini batch 15; OWASP — https://owasp.org/projects/top-10-for-large-language-model-applications

## Responsible disclosure file (security.txt) — [shared | detailed | free] [C-S]

Host a clear text file at `https://{domain}/.well-known/security.txt` for {project name} stating the official security contact channel, preferred languages, responsible-disclosure policy link, and the file expiry date (Expires). Verify by opening the path in a browser and confirming `HTTP 200` with a valid expiry date. Source: Gemini batch 15.

## Continuous automated SAST and DAST scanning in CI — [shared | detailed | paid] [A-S]

Scan {project name} code and running output automatically with paid SAST and DAST services (plans and limits `[verify live at build time]`), blocking merges when a critical or high vulnerability appears. Verify by running the scan on a test pull request containing a known vulnerability and confirming the merge is stopped automatically. Source: Gemini batch 15.

## Central secrets management through a managed vault — [shared | detailed | paid] [A-S]

Move all production keys and certificates in {project name} into a paid Secrets Manager or Vault service (pricing `[verify live at build time]`) that grants each service read access only to its own secrets and logs every read. Verify by removing static secrets from deployment configuration and reading them at runtime from the vault without appearing in logs. Source: Gemini batch 15.

## Constant-time comparison for security tokens and signatures — [shared | easy | free] [A-S]

Compare webhook signatures, API keys, and verification tokens on the {project name} server with a constant-time function such as `crypto.timingSafeEqual` or its language equivalent instead of ordinary equality, preventing timing attacks. Verify by code review and by testing that a correct signature is accepted and a wrong one rejected through the same path. Source: Gemini batch 15.

## Independent penetration test before wide or financial launch — [shared | detailed | paid] [B-S]

Run an external penetration test on {project name} with a paid specialist security firm (cost and scope `[verify live at build time]`) before opening a financial or wide-scale launch, requiring all critical and high vulnerabilities to be closed and retested. Verify with a retest report proving the critical items are closed. Source: Gemini batch 15.

## Response and archive integrity across platforms — [shared | detailed | free] [A-S]

- **Goal:** malformed inputs and nested paths never breach storage or explode on extraction.
- **Prompt:** Apply unified response and file integrity checks in {project name} across Web, Apple, and Android that prevent path manipulation and injection, enforcing strict limits on download size, extracted size, and file count before processing. Verify with malformed inputs, nested-path archives, and compression bombs, confirming safe rejection.
- **Source:** Gemini batch 16; OWASP — https://owasp.org/www-community/vulnerabilities/Path_Traversal
