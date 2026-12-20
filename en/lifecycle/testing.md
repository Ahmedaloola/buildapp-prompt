# Testing — testing

> Required classification: every unit here must be tagged in its title as [platform | level easy/detailed | free or paid], with no exceptions.
Testing every button, page, and state before publishing.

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

## Deterministic verification on every code slice — [shared | easy+detailed | free]

No file is delivered without deterministic checks on the generated code slice: the build passes, access permissions are verified, and no placeholder comments or fake code stand in for real behavior. Secret-leak and double-click checks already live in lifecycle/security and lifecycle/design-ui and are not repeated here. Source: Gemini, batch 02.

## E2E smoke suite for critical journeys — [shared | detailed | paid]

Before merging any major change in {project name}, run a light automated suite covering at least 4 critical paths: sign-in and session renewal; the core operation (write and read); blocking one user from another user's data (`403`/`404`); and sign-out with session invalidation. Block merge and production deploy if any of the four fails. This builds on the deterministic verification rule above without repeating it. Source: Gemini batch 03.

## Load testing gate before launch — [shared | detailed | paid]

Before launch or paid marketing campaigns for {project name}, run a load test (such as k6 or Artillery) on staging at 2x to 3x expected peak traffic across the top 3 read and write paths. Record p95 and p99 latency, error rate, and database consumption, and stop the launch to fix index or connection-pooling bottlenecks if errors exceed 1%. Source: Gemini batch 04.

## Automated test pyramid in CI — [shared | detailed | paid]

Add three automated test layers to {project name} running in CI before merge: unit tests for calculations, business rules, and discounts; integration tests verifying permission rules against a real test database; and contract tests guaranteeing API responses match the agreed schema so older mobile apps never break. This builds on the E2E smoke suite above. Source: Gemini batch 06.

## Automated authorization matrix tests — [shared | detailed | paid]

Create in the {project name} CI pipeline an automated test table that hits every sensitive endpoint with four identities: signed out, a normal user who does not own the resource, the resource owner, and an admin. The first two must always receive `401`/`403`/`404` without leaking a single field of the record. Source: Gemini batch 08.

## API contract drift and broken-link checks in CI — [shared | detailed | paid]

Add an automated check to the {project name} deployment pipeline comparing actual API response schemas against the documented contract (`api-contract.json` or OpenAPI) to catch any removed field or type change that could break mobile apps, plus an automated check of internal and legal links so none returns `404`. Source: Gemini batch 09.

## Mandatory regression test for every found bug — [shared | easy | free]

In the {project name} development workflow, every bug found in production or testing is closed only after adding an automated test that fails before the fix and passes after it, so the same bug cannot return during refactoring or library updates. Source: Gemini batch 11.
