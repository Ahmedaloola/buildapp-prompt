# Threat modeling gate before building — [shared | detailed | free] [A-K]

- When to read: before writing any sensitive screen or endpoint in {project name}.
- Rule: list data assets, entry points, and trust boundaries, then produce 5 plausible abuse scenarios with a clear technical control for each.
- Forbidden: starting code for a sensitive feature before the threat-and-control table is approved.
- Verify: the approved threat-and-control table exists before the feature's first line of code.
- Source: Gemini batch 15.
