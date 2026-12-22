# CI/CD release safety — [shared | detailed | free] [B-K]

- When to read: when setting up pipelines or releasing.

## Rules

1. CI runs build, tests, lint, and secret scan on every change; red CI never merges.
2. Deploy small and often behind feature flags; every release has a one-step rollback.
3. Environments are isolated; production secrets live only in the platform secret store.
4. Release notes state what changed, what was tested, and known risks in plain language.

## Forbidden

- Manual untested deploys, shared production secrets in code, or releases with no rollback path.

## Verify before done

- [ ] A rehearsed rollback succeeds and CI gates are enforced on the main branch.

- Source note: Original skill informed by general DevOps practice; no copied text.
