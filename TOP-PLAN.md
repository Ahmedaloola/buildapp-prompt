# Top Plan — BuildApp Prompt

Goal: become the first open-source reference for making prompts that build websites and apps, English-only repository, client conversation in the client language.

## Phases
1. **Proven quality**: 10 before/after examples (weak request, then index output), each measured for security errors, completeness, time, and correction rounds. No claim without measurement.
2. **Ease**: five-minute start from phone or computer, one index, ready examples, and a README that shows the payoff on the first screen.
3. **Models in order**: burn each free model with batches until it repeats or hallucinates, then move to the next. Muse audits, rejects duplicates, and files.
4. **Community and stars**: numbered releases, suggestion issues, attributed contributions, published measurement examples, and a star request only after real value.

## Free models from a phone, in order
1. **Gemini** — web search and official docs. Mission: Batch 16: performance, reliability, deep native platform experience. Suggested batch: 16 units. Prompt: `docs/model-prompts/gemini.md`
2. **ChatGPT** — general reasoning, writing, critical review. Mission: critique the core prompt, UX gaps, measurement. Suggested batch: 14 units. Prompt: `docs/model-prompts/chatgpt.md`
3. **Claude** — long code, careful review, long context. Mission: security, code, tests, maintainability review. Suggested batch: 12 units. Prompt: `docs/model-prompts/claude.md`
4. **DeepSeek** — deep reasoning, logic, algorithms. Mission: edge cases, data logic, algorithmic performance. Suggested batch: 16 units. Prompt: `docs/model-prompts/deepseek.md`
5. **Qwen** — multilingual code and web. Mission: frontends, TypeScript, build and test tooling. Suggested batch: 16 units. Prompt: `docs/model-prompts/qwen.md`
6. **Kimi** — long context and file reading. Mission: duplication and contradiction audit across the repo. Suggested batch: 12 units. Prompt: `docs/model-prompts/kimi.md`
7. **Grok** — real-time search and trends. Mission: fresh sources and platform trends with live verification. Suggested batch: 10 units. Prompt: `docs/model-prompts/grok.md`
8. **Manus** — multi-step task execution and research. Mission: one complete measurable before/after example. Suggested batch: 6 units. Prompt: `docs/model-prompts/manus.md`
9. **Replit** — actually building and publishing an app. Mission: test the index in practice, build a sample site, measure the result. Suggested batch: 6 units. Prompt: `docs/model-prompts/replit.md`
10. **Perplexity** — sourced research with links. Mission: verify claims against fresh official sources. Suggested batch: 10 units. Prompt: `docs/model-prompts/perplexity.md`

Note: free tiers have changing limits; if a model asks for payment, stop and move to the next one. Never pay.
