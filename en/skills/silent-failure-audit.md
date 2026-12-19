# Silent failure audit before delivery — [shared | detailed | free] [B-K]

- When to read: before closing any coding task in {project name} that touches network, database, or files.
- Rule: inspect the code for empty `catch` blocks, misleading default values on failure, and unhandled promises.
- Forbidden: swallowing an error without explicit handling or internal logging and a clear failure state.
- Verify: every error path shows explicit handling or internal logging and returns a clear failure state.
- Source: Gemini batch 15.
