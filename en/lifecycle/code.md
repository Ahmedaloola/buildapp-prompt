# Code — code

> Required classification: every unit here must be tagged in its title as [platform | level easy/detailed | free or paid], with no exceptions.
Building the project and writing code to clear standards.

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

## Cursor pagination, never pull a whole table — [shared | detailed | free]

In every list and search endpoint of {project name}, never return a whole table at once (`SELECT *` with no limit). Enforce a strict maximum page size (for example 50 or 100 items), and paginate by cursor over an indexed column such as `created_at` plus `id` instead of a large `OFFSET`, keeping performance stable and memory bounded. Source: Gemini batch 04.

## Environment isolation: dev, staging, production — [shared | easy | free]

Separate {project name} data, keys, and domains into three fully independent environments (local/dev, staging, production). A developer machine or test environment must never connect to the production database or use real payment keys outside production. Keep runtime and database engine versions identical between staging and production to avoid surprise deploy failures. Source: Gemini batch 04.

## Error boundaries and no internal detail leaks — [shared | easy | free]

Wrap main screens and modules in {project name} in error boundaries that show a clear message and a retry button instead of a full crash. On the server, never send stack traces, table names, SQL queries, or library versions in production error responses; return a generic message with a `request_id` and log the details internally only. Source: Gemini batch 04.

## Soft delete versus hard delete policy — [shared | detailed | free]

Before building user and transaction tables in {project name}, decide explicitly per table: soft delete (`deleted_at`) or hard delete. Hard-delete authentication and personal content on account deletion, or anonymize identifiers for financial records that must legally be kept. Where `deleted_at` is used, add a data-layer rule that excludes deleted rows from every read query automatically. This completes the account-deletion rule in lifecycle/publishing. Source: Gemini batch 04.

## Race conditions and optimistic locking — [shared | detailed | free]

In operations that deduct balance, reserve stock, or consume a coupon in {project name}, verify and deduct inside one database transaction using optimistic locking (a `version` column confirming the row did not change) or a unique constraint. The read-then-check-in-code-then-write pattern is forbidden, because concurrent requests can overdraw the balance. Source: Gemini batch 05.

## Separate business logic from transport and UI layers — [shared | detailed | free]

In the {project name} architecture, keep three clear layers: controllers/routes receive the request and verify identity and inputs only; services hold business rules, calculations, and permission checks; repositories talk to the database. Payment or permission rules must never be written inside UI components or route files directly. Source: Gemini batch 06.

## Money as integers or Decimal — [shared | easy | free]

In the database and server calculations of {project name}, never store prices, balances, or taxes in floating point (`float`/`double`) because of binary rounding errors. Use the smallest currency unit as an integer (`BIGINT`, such as cents) with an ISO-4217 `currency` column, or an exact `NUMERIC`/`DECIMAL` type. Source: Gemini batch 07.

## ETag/If-Match against silent overwrites — [shared | detailed | free]

In shared or sensitive edit forms in {project name}, return a version token (`ETag` or numeric `version`) with the response. On `PUT`/`PATCH` the server verifies the version (`If-Match` or `version`) and rejects conflicting edits with `HTTP 409 Conflict`, offering the user a refresh instead of silently erasing someone else's changes. Source: Gemini batch 07.

## Unified API error code structure — [shared | easy | free]

Design {project name} error responses in one fixed shape across every endpoint: a stable programmable `code` string (such as `AUTH_TOKEN_EXPIRED` or `QUOTA_EXCEEDED`), a short `message` translated to the user's language, and a `request_id` for tracing. The client must never match human message text to make logic decisions. Source: Gemini batch 08.

## Strip debug logs from production builds — [shared | easy | free]

Configure the {project name} build to remove or disable development `console.log`, `print`, and `Log.d` statements in production builds, and never print tokens, auth responses, or personal data even in shared development environments. Source: Gemini batch 08.

## Clear API versions and unified field naming — [shared | easy | free]

In the {project name} API, prefix every route with a clear version (`/v1/...`), unify field naming across all responses (`snake_case` or `camelCase`, never mixed), and never change the meaning of an existing field without a new version (`/v2/`) so older platforms keep working. Source: Gemini batch 09.

## Connection pooling without leaks — [shared | easy | free]

In the {project name} API server, reuse a fixed connection pool for the database and HTTP clients instead of opening a new connection per request. Cap pool size to match the database plan, and close resources and files inside `finally`/`using`/`defer` blocks so the service never collapses under load from connection exhaustion. Source: Gemini batch 10.

## Unicode normalization and control-character cleanup — [shared | easy | free]

When storing usernames, titles, or text identifiers in {project name}, normalize text encoding (`NFC`) and strip invisible control characters and misleading bidi override characters before storage and comparison, preventing name impersonation and broken records or display. Source: Gemini batch 11.

## Backward-compatible data contract (additive-only) — [shared | detailed | paid]

Before shipping any server update in {project name}, apply an additive-only rule for new fields within the same version (`/v1/`): never remove a field, change its type, or suddenly make it required. Test new server responses against the latest published web, Apple, and Android apps so users who have not updated yet do not break. Source: Gemini batch 11.
