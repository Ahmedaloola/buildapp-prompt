# Classification Letters — skills/classification-letters.md

[shared | detailed | free]

Every unit gets a two-letter code so anything in the project can be found by importance first, then by category. Search the code (for example `A-S`) to pull every critical security unit at once, or one letter alone to pull a whole importance tier or category.

## The code

Format: `<importance>-<category>`, written at the start of the unit next to its classification tag, for example `[free | shared | easy] [A-S] Password hashing: ...`.

### First letter — importance

- `A` — critical/killer: security and anything whose absence breaks the product or leaks data. Never skipped, never removed from the index.
- `B` — core: needed for a working, shippable product.
- `C` — improvement: quality, speed, polish; added after A and B are in place.

### Second letter — category

- `S` — security.
- `W` — web.
- `I` — Apple (iOS).
- `D` — Android.
- `L` — lifecycle stage (planning, design-ui, code, integration, testing, publishing).
- `K` — skill in `skills/`.

## Rules

- [shared | detailed | free] Every new unit takes its letter code when filed; no unit enters the index without one.
- [shared | detailed | free] Importance is judged by damage if missing, not by topic: a web unit that prevents data leaks is `A-W`, not `C-W`.
- [shared | detailed | free] One code per unit, matching the single place it lives; shared units keep their category letter, not one code per platform.
- [shared | detailed | free] Searching: `A-` finds everything critical, `-S` finds all security, `A-S` finds critical security. The index loader reads A units first, then B, then C.
