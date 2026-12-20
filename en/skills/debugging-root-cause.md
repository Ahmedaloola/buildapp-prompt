# Root-cause debugging — [shared | detailed | free] [B-K]

- When to read: when anything fails, flakes, or behaves unexpectedly.

## Rules

1. Reproduce first with the smallest case; record exact input, environment, and observed versus expected.
2. Form one hypothesis at a time and test it with evidence (logs, bisect, minimal change), not guesses.
3. Fix the root cause, then search for the same pattern elsewhere in the codebase.
4. Never silence an error to make it disappear; see silent-failure-audit.md.

## Forbidden

- Shotgun changes, fixing symptoms, or declaring fixed without re-running the reproduction.

## Verify before done

- [ ] The reproduction passes, a regression test exists, and the same-pattern search is documented.

- Source note: Inspired by obra/superpowers systematic-debugging (MIT) and khasky/awesome-agent-skills debugging (MIT) themes; original text.
