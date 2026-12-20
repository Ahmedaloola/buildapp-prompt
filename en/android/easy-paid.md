# Android — Easy Paid

Short, ready-to-use prompts using paid tools or services.

> Status: Awaiting the first batch. Only Android prompts in the “Easy Paid” category belong here, and each prompt must be in its own section.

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


### Paid acquisition campaign measurement on Android — [android | easy | paid] [B-D]

- **Goal:** each download campaign is measured with only the events it needs.
- **Prompt:** Track paid download campaign effectiveness for {project name} on Android with a paid MMP attribution platform or advanced analytics plan (plans and pricing `[verify live at build time]`), sending only the necessary activation and conversion events. Verify by inspecting activation event network payloads and confirming they contain no secrets or unnecessary personal text.
- **Source:** Gemini batch 13.

### Triaging and answering Google Play reviews through a paid platform — [android | easy | paid] [C-D]

- **Goal:** each release's complaints arrive classified and get fast replies, without giving support publishing rights.
- **Prompt:** Monitor ratings and user comments for {project name} on Google Play with a paid support or review-management tool connected to the Play Reviews API, tagging each new release's complaints and answering them quickly. Verify that a new review lands in the classified ticket queue and can be answered from there without granting support staff full publishing permissions.
- **Source:** Gemini batch 13.
