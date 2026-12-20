# Testing strategy — [shared | detailed | free] [B-K]

- When to read: before and during implementation of any feature.

## Rules

1. Test behavior, not implementation: unit for logic, integration for boundaries, E2E for critical journeys only.
2. Every bug fix ships with a regression test that fails before the fix and passes after.
3. Deterministic tests: no real network, clock, or randomness without control; flaky tests are fixed or removed.
4. Cover auth, money, and data-loss paths first; coverage percentage never replaces meaningful assertions.

## Forbidden

- Snapshot-only tests, mocked-everything tests that assert nothing, or deleting a failing test to go green.

## Verify before done

- [ ] The critical journeys, auth, and money paths have passing deterministic tests in CI.

- Source note: Inspired by obra/superpowers test-driven-development (MIT) and anthropics/skills webapp-testing (Apache-2.0) themes; original text.
