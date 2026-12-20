# System design gate — [shared | detailed | free] [B-K]

- When to read: before building any feature with data, users, or scale.

## Rules

1. Write the data model, service boundaries, and API contract before code; record trade-offs in a short ADR.
2. Start with the simplest architecture that fits; add cache, queue, or replicas only against a measured bottleneck.
3. Name failure modes per boundary: timeout, retry with backoff, idempotency, and what the user sees.
4. Estimate load with numbers (users, requests, data size) and mark estimates as estimates.

## Forbidden

- Microservices, queues, or caching added by fashion without a measured need.

## Verify before done

- [ ] An ADR exists with boundaries, contract, failure modes, and the simplest-fit justification.

- Source note: Inspired by public system-design practice in obra/superpowers (MIT) themes; original text.
