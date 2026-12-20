# Database design and performance — [shared | detailed | free] [B-K]

- When to read: when designing tables, queries, or migrations.

## Rules

1. Model entities and constraints in the database, not only in app code; use foreign keys and unique constraints.
2. Index for real query patterns and verify with EXPLAIN; watch for N+1 queries in list screens.
3. Migrations are reversible or have a written rollback; never edit a shipped migration.
4. Money as integer minor units or Decimal; time stored in UTC with explicit timezone display.

## Forbidden

- Float money, unindexed full scans on hot paths, or destructive migrations without backup and rollback.

## Verify before done

- [ ] EXPLAIN shows index use on hot queries and the migration rollback is written and tested.

- Source note: Original skill informed by general database practice; no copied text.
