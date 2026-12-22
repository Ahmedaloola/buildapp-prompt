# Observability in production — [shared | detailed | free] [B-K]

- When to read: before launch and for every production change.

## Rules

1. Structured logs with correlation ids; never log secrets, tokens, or personal data.
2. Track latency, error rate, and saturation with alerts tied to user impact, not noise.
3. Health checks distinguish liveness from readiness; dashboards answer why, not only what.
4. Every incident gets a blameless note: timeline, cause, fix, and prevention task.

## Forbidden

- Silent production failures, alert spam nobody reads, or logs containing secrets.

## Verify before done

- [ ] A test alert fires end-to-end and a request can be traced by correlation id.

- Source note: Original skill informed by general SRE practice; no copied text.
