# Integration — integration

> Required classification: every unit here must be tagged in its title as [platform | level easy/detailed | free or paid], with no exceptions.
Connecting the database, the API, external services, and accounts.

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

## Offline-first sync queue — [shared | detailed | free]

The connection layer is asynchronous and offline-first: when the connection drops or the server is down, edits are stored locally in the project's own store and queued, then synced automatically when the connection returns, with conflict checks before applying. No data may be lost to a disconnect, and no shallow sync code. Source: Gemini, batch 02.

## Timeouts and circuit breaker — [shared | detailed | paid]

Every call from {project name} to an external or paid API gets an explicit timeout (for example 5–10 seconds) so threads never hang and drain resources. Retry only transient errors (`429`/`503`) with exponential backoff plus jitter, at most 3 attempts, and add a circuit breaker that pauses requests on repeated failure and shows the user a clear fallback state. Source: Gemini batch 03.

## Kill switch and feature flags — [shared | easy | free]

When launching a sensitive feature or a paid external service in {project name}, gate it behind a feature flag read from the server or remote config. The flag must disable the feature instantly on a discovered flaw, cost spike, or provider outage, without resubmitting the app to the store or waiting for review approval. Source: Gemini batch 04.

## Push notification hygiene — [shared | easy | free]

In {project name}, never put personal, medical, or financial data in push notification text, because it can appear on the lock screen; send a short generic notice and fetch details inside the app after session verification. Clean up expired or invalid device tokens automatically when the push provider errors, and let users control notification categories in settings. Source: Gemini batch 04.

## Forced-upgrade gate and retiring old versions — [shared | detailed | paid]

Using the `client_version` sent with {project name} requests, provide a server version check defining `min_supported_version` and `latest_version` per platform. On a security flaw or breaking contract change, return `HTTP 426 Upgrade Required` with a clear update screen and direct store link; for stable old versions, show a non-blocking update notice. This builds on the client_version field in the contract-first schema. Source: Gemini batch 05.

## Idempotency key against duplicate writes on weak networks — [shared | easy | free]

When submitting a sensitive form in {project name} (order, transfer, ticket, booking), generate a unique `idempotency_key` (UUID) on the client for each new submission attempt and send it in the request header. The server stores the key with its result and returns the same response if the same request arrives again due to a disconnect or retry. This complements the offline-first sync queue above. Source: Gemini batch 06.

## Proactive monitoring and critical alerts — [shared | detailed | paid]

Connect {project name} production to crash tracking and instant alerts (such as Sentry or the hosting provider) with at least three rules: 5xx error rate above 1% for 5 minutes; repeated failure receiving payment or notification webhooks; and p95 response time crossing the approved threshold. Send alerts to a clear operational channel, not a neglected inbox. Source: Gemini batch 06.

## Per-user quota ledger for variable-cost features — [shared | detailed | paid]

When {project name} runs variable-cost features (AI calls, file conversion, SMS, maps), keep a quota ledger in the database that actually debits the balance on the server before executing the request and refunds the remainder on failure, with daily and monthly caps per account and per API key. Source: Gemini batch 08.

## Outbound email authentication (SPF / DKIM / DMARC) — [shared | detailed | paid]

Before sending verification, invoice, or notification mail from the {project name} domain, configure the official DNS records: `SPF` naming authorized servers, `DKIM` cryptographically signing messages, and `DMARC` starting in monitoring then moving to quarantine/reject, protecting users from impersonation and keeping mail out of spam. Source: Gemini batch 09.

## Generate API clients from one contract (OpenAPI Codegen) — [shared | detailed | paid]

When {project name} runs on more than one platform (Web, iOS, Android), generate data models and API call functions for each platform automatically from one contract file (`openapi.yaml` or `api-contract.json`) inside the build pipeline. This prevents field name and type drift between teams and surfaces errors at compile time, not in production. Source: Gemini batch 10.

## Transactional outbox pattern — [shared | detailed | free]

In {project name}, when one action must update the database and send an event to an external service (mail, notification, accounting, sync), write the event into an `outbox` table inside the same database transaction that updates the record. A background worker processes the table and sends events, guaranteeing none is lost if the network fails at save time. Source: Gemini batch 11.

## Distributed tracing with OpenTelemetry — [shared | detailed | paid]

When {project name} has multiple services or depends on external APIs, pass one unified `trace_id` from the frontend through the API to the database and background jobs (using OpenTelemetry or equivalent), cutting diagnosis time for failures and slowness instead of searching disconnected logs blindly. Source: Gemini batch 11.

## Payments: general idea and worldwide providers — [shared | detailed | paid]

Explain payments in {project name} as a general idea first: checkout, payment provider, webhook confirmation on the server, refunds, and subscriptions, using the famous payment services used across countries (such as Stripe, PayPal, Adyen, Checkout.com, and wallet payments like Apple Pay and Google Pay) as the general options. Availability and conditions differ from country to country — a provider may be addable in one country while another country has its own conditions — so the user's AI researches the conditions of the user's country at build time instead of assuming one country's setup applies everywhere. Source: Ahmed's rule, batch 11 session.

## Heavy report queries separated from the transactional database — [shared | detailed | paid] [B-L]

Route admin reports, analytics, and large exports in {project name} to a separate read replica or a scheduled aggregated query instead of running them on the primary write database. Verify by inspecting the reporting connection settings and confirming they use the separate read connection without affecting critical request latency. Source: Gemini batch 14.

## External subscription revocation and integration cleanup on disconnect — [shared | detailed | free] [B-L]

Implement a disconnect-integration flow in {project name} that calls the official token revocation endpoint and deletes webhook subscriptions when an external account is disconnected or the user account is deleted. Verify by disconnecting a test integration and confirming new webhook events stop and link keys are wiped from the database. Source: Gemini batch 14.

## Analytical CDC/ETL pipeline with personal-data masking — [shared | detailed | paid] [B-L]

Feed the {project name} analytics warehouse with a paid managed CDC or ETL service (pricing `[verify live at build time]`) that moves changes periodically from the production database while stripping or hashing personal columns (PII masking) before they enter the warehouse. Verify by inspecting sample warehouse rows and confirming they contain no plain email, passwords, or ID numbers. Source: Gemini batch 14.

## Search index consistency on edit or delete — [shared | detailed | free] [B-L]

Update or delete the search document in {project name} through an asynchronous event tied to the database transaction, with a periodic reconciliation job that cleans orphaned or stale entries. Verify by deleting a record from the database, searching for it, and confirming it disappears from results with no dead links or deleted data returned. Source: Gemini batch 14.

## Graceful degradation on service failure or session expiry — [shared | detailed | free] [B-L]

- **Goal:** local reading stays available and writes defer safely without losing user intent.
- **Prompt:** When a downstream service fails or a token expires in {project name}, keep local reading available and defer writes in a safe queue preserving user intent, never exposing another account's data or writing with an expired session. Verify by disabling a downstream service during an active session and confirming intent is preserved and applied after recovery and session renewal.
- **Source:** Gemini batch 16.
