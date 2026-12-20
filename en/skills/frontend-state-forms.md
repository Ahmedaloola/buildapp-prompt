# Frontend state and forms — [shared | detailed | free] [B-K]

- When to read: when building screens, forms, or client state.

## Rules

1. Server state, URL state, and local UI state are separate; do not duplicate server data into local stores.
2. Forms validate on submit and on blur, show field errors inline, preserve input on failure, and prevent double submit.
3. Every screen has loading, empty, error, and success states designed before coding.
4. Components compose small and typed; props are explicit and side effects live at the edges.

## Forbidden

- Global stores for everything, forms that lose user input on error, or screens with no empty/error state.

## Verify before done

- [ ] Each screen demonstrates its four states and the form survives a failed submit with input intact.

- Source note: Inspired by addyosmani/agent-skills frontend-ui-engineering themes (MIT) and TheGoat395/Agent-Skills frontend collection (MIT); original text.
