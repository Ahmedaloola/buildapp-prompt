# Code review gate — [shared | detailed | free] [B-K]

- When to read: before merging any change, especially AI-written code.

## Rules

1. Review the diff, not the summary: correctness, auth checks, error paths, and data loss first.
2. Read AI-written code as untrusted: verify APIs exist, versions are real, and no invented functions remain.
3. Small diffs with one purpose; unrelated refactors go in a separate change.
4. Reviewer states what was checked and what was not checked; approval never implies untested areas passed.

## Forbidden

- Rubber-stamp approval, giant mixed diffs, or merging with failing or skipped checks unexplained.

## Verify before done

- [ ] The review note lists checked areas, risks, and test evidence before merge.

- Source note: Inspired by khasky/awesome-agent-skills code-review (MIT) themes; original text.
