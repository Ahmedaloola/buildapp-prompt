# Safe refactoring — [shared | detailed | free] [C-K]

- When to read: when restructuring code without changing behavior.

## Rules

1. Characterization tests first: lock current behavior before moving code.
2. Refactor in small reversible steps; keep behavior changes in separate commits.
3. Delete dead code only after import and usage checks; report what was removed and why.
4. Prefer boring, readable structure over clever abstraction; abstract on the third real repetition.

## Forbidden

- Big-bang rewrites, mixing refactor with feature work, or abstracting for imagined futures.

## Verify before done

- [ ] Tests pass unchanged before and after each step, and the diff is behavior-neutral.

- Source note: Inspired by khasky/awesome-agent-skills refactoring (MIT) themes; original text.
