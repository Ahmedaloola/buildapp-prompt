# Web — Websites — Easy Paid

Short, ready-to-use prompts using paid tools or services.

> Status: Awaiting the first batch. Only Web (websites) prompts in the “Easy Paid” category belong here, and each prompt must be in its own section.

## Template for adding a prompt

Copy this template for each new prompt, and do not stack prompts one after another without sections:

### [TEXT_HERE: prompt name]

- **Required classification:** platform | level (easy/detailed) | type (free/paid)
- **Goal:** [TEXT_HERE]
- **When to use it:** [TEXT_HERE]
- **Required tools:** [TEXT_HERE]
- **Variables:** [TEXT_HERE]

**Prompt:**

```text
[TEXT_HERE]
```

- **Notes:** [TEXT_HERE]
- **Source / contributor:** [TEXT_HERE]

## Prompts


### Isolated preview environments per pull request — [web | easy | paid] [B-W]

- **Goal:** every change is reviewed on a live isolated URL before it reaches production.
- **Prompt:** Enable an automatic preview environment for every pull request in {project name} using the hosting provider's Preview feature (plan limits `[verify live at build time]`), lock it behind authentication or a password, and connect it to a staging database, never production. Verify by opening the preview URL in a private browser window and confirming it asks for sign-in and cannot reach production data.
- **Source:** Gemini batch 12.

### Conversion measurement with privacy-respecting analytics — [web | easy | paid] [B-W]

- **Goal:** clear conversion funnels without cross-site tracking cookies.
- **Prompt:** Track visits and conversion funnels in {project name} with a paid analytics tool that uses no cross-site tracking cookies (plans and limits `[verify live at build time]`) and IP anonymization enabled. Verify in the browser Network tab that no third-party tracking cookies are set and that core conversion events reach the dashboard.
- **Source:** Gemini batch 13.

### A/B tests for landing pages and call-to-action buttons — [web | easy | paid] [C-W]

- **Goal:** headline and button decisions made by numbers, not taste.
- **Prompt:** Run a comparison experiment on the headline or main call-to-action in {project name} with a paid A/B testing platform (plans `[verify live at build time]`), pinning each visitor to one variant to avoid interface flicker. Verify by visiting from two browsers and confirming each session keeps its variant and conversions are recorded accurately.
- **Source:** Gemini batch 13.
