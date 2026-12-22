# Skills Loading Index — CART.md

This is a classified index of project files, not a shopping cart and not a step the user goes through. The main Skill in [SKILL.md](SKILL.md) reads this index and loads from it what the user's project needs; security alone is always mandatory, as in its section below.

Priority order on any conflict: security > accuracy and no invention > completeness of scope > brevity and presentation. The index is a stage-based loader: activate only your current stage's rules plus the core security rules.

## Getting started

1. Download the full project: Code button, then Download ZIP, or clone it.
2. Copy `CART.md` as your own copy and work on the copy; keep the original clean.
3. Choose your platforms and enable only their keys:
   - [ ] `LINK_WEB` — your project is a website.
   - [ ] `LINK_APPLE` — your project is an Apple app.
   - [ ] `LINK_ANDROID` — your project is an Android app.
   - [ ] `FUTURE_PLATFORM` — you plan to add a platform later; prepare the database and API for expansion from the start.
4. Mark your files from the platform sections below.
5. Create a Private repository for your project; your code, keys, and data never go in a public repository.
6. Copy the selection into your private repository, and have the AI read the selected files, the `skills/` files, the matching `lifecycle/` stage, and the security section before executing.

## Web — LINK_WEB

- [ ] [web/easy-free.md](web/easy-free.md) — easy, free
- [ ] [web/easy-paid.md](web/easy-paid.md) — easy, paid
- [ ] [web/detailed-free.md](web/detailed-free.md) — detailed, free
- [ ] [web/detailed-paid.md](web/detailed-paid.md) — detailed, paid

## Apple — LINK_APPLE

- [ ] [apple/easy-free.md](apple/easy-free.md) — easy, free
- [ ] [apple/easy-paid.md](apple/easy-paid.md) — easy, paid
- [ ] [apple/detailed-free.md](apple/detailed-free.md) — detailed, free
- [ ] [apple/detailed-paid.md](apple/detailed-paid.md) — detailed, paid

## Android — LINK_ANDROID

- [ ] [android/easy-free.md](android/easy-free.md) — easy, free
- [ ] [android/easy-paid.md](android/easy-paid.md) — easy, paid
- [ ] [android/detailed-free.md](android/detailed-free.md) — detailed, free
- [ ] [android/detailed-paid.md](android/detailed-paid.md) — detailed, paid

## Security — always mandatory

This section cannot be cancelled and needs no selection: it activates automatically with any cart selection, and is only questioned when genuinely necessary, such as a conflict or a product decision.

- [x] [skills/classification-letters.md](skills/classification-letters.md) — two-letter code per unit: importance first (A critical, B core, C improvement), then category (S security, W web, I Apple, D Android, L lifecycle, K skill), e.g. `A-S`; search by full code or one letter, and every new unit takes its code.
- [x] [skills/model-knowledge.md](skills/model-knowledge.md) — model knowledge from Step 2; mandatory: every AI reads the cart and this file before working, so the cart is never random or illogical, and it knows what is selected, what is mandatory, and what earlier models emptied.
- [x] [skills/question-bank.md](skills/question-bank.md) — Build Your App Question Bank: 107 detailed questions the AI asks before building, true/false and short options with a free-text field; leaving one blank means explain with an example or skip with a safe default. [shared | easy | free] [B-K]
- [x] [skills/skill-catalog.md](skills/skill-catalog.md) — App-Building Skills Catalog: 42 Skills across design, language, data, security, performance, testing, payment, notifications, maps, media, AI, and publishing, each a binding rule with a verification condition. [shared | detailed | free] [B-K]
- [x] [SKILL.md](SKILL.md) — The main Skill: the model confesses everything about itself first, loads the Skills, asks the user about their own idea, explains the forgotten plainly, researches multiple official sources, builds for every screen. [shared | easy | free] [B-K]
- [x] [skills/every-screen.md](skills/every-screen.md) — Every screen and device: phones, foldables, tablets, laptops, PCs, TV, gaming, watches, and keyboard screens, with official boundaries and a verification condition. [shared | detailed | free] [B-K]
- [x] [skills/teach-the-user.md](skills/teach-the-user.md) — Teach the user and explain the forgotten plainly with meaning and benefit, then ask whether to add it. [shared | easy | free] [B-K]
- [x] [skills/contribute-back.md](skills/contribute-back.md) — Contribute back: one approval question, approving once means permanent permission and refusing first means never asked again, and a complete improvement message the maintainer reviews. [shared | easy | free] [B-K]
- [x] [skills/feature-placement.md](skills/feature-placement.md) — Feature placement and strength: one correct home per feature, no advertising it on every page, strong and complete or nothing. [shared | easy | free] [B-K]
- [x] [skills/ai-mistakes.md](skills/ai-mistakes.md) — AI mistakes confession while building: 45 real mistakes with a preventing rule each, confessed before building. [shared | detailed | free] [A-K]
- [x] [skills/roadmap-gaps.md](skills/roadmap-gaps.md) — Project gaps and easiest-in-the-world plan: 32 items in priority batches, from environment doctor to AI contribution gate. [shared | detailed | free] [B-K]
- [x] [skills/batch-one.md](skills/batch-one.md) — Batch one practical implementation: environment doctor, ready seed, secret wall, closed permissions, smoke tests, sanitized failure bundle. [shared | detailed | free] [A-K]
- [x] [skills/batch-two.md](skills/batch-two.md) — Batch two practical implementation: tokens, screen responsiveness, five states, free budget, switchable provider, change impact map. [shared | detailed | free] [B-K]
- [x] [skills/batch-three.md](skills/batch-three.md) — Batch three practical implementation: store pack, rule from every correction, benchmark success measure, AI contribution gate. [shared | detailed | free] [B-K]
- [x] [skills/chatgpt-gaps.md](skills/chatgpt-gaps.md) — ChatGPT gaps: top 20 priorities and open-standard file structure, remaining 250 ideas as candidates reviewed before entering. [shared | detailed | free] [B-K]
- [x] [skills/chatgpt-units.md](skills/chatgpt-units.md) — ChatGPT nine units: execution proof, memory, handover, capabilities, intent, adaptive questions, requirement-test linking, library and result hallucination prevention. [shared | detailed | free] [B-K]
- [x] [skills/perplexity-gaps.md](skills/perplexity-gaps.md) — Perplexity gaps: question-bank regression, Skill safety, pre-publish list, weak devices, diagnose before editing, versioning, cost. [shared | detailed | free] [B-K]
- [x] [skills/github-ideas.md](skills/github-ideas.md) — GitHub project and skill ideas in our wording: final matching, work weight, change card, evaluation matrix, Material, RLS, QA diagnosis. [shared | detailed | free] [B-K]
- [x] [skills/mistakes-round-two.md](skills/mistakes-round-two.md) — Mistakes round two, 41 mistakes with preventing rules: understanding, questions, design, data, security, publishing, cost. [shared | detailed | free] [A-K]
- [x] [skills/question-bank-two.md](skills/question-bank-two.md) — Question bank round two, 13 sections: money, notifications, maps, chats, media, owner, statistics, testing, accessibility, sync, backup, security, support. [shared | detailed | free] [B-K]
- [x] [skills/chatgpt-gaps-two.md](skills/chatgpt-gaps-two.md) — ChatGPT gaps round two: policy engine, state machine, intent translator, independent audit, real non-programmer testing. [shared | detailed | free] [B-K]
- [x] [skills/skill-catalog-two.md](skills/skill-catalog-two.md) — Skill catalog round two, 26 skills: router, translator, platforms, layout, navigation, sync, payments, chats, maps, owner, performance. [shared | detailed | free] [B-K]
- [x] [skills/mistakes-round-three.md](skills/mistakes-round-three.md) — Mistakes round three, 384 candidates across thirty fields and a mother rule: ID, severity, detection, safe action, measurable verification. [shared | detailed | free] [A-K]
- [x] [skills/gemini-gaps-two.md](skills/gemini-gaps-two.md) — Gemini gaps round two, 25 gaps: governance, licenses, screen simulation, visual regression, migration, widgets, signing keys. [shared | detailed | free] [B-K]
- [x] [skills/question-bank-three.md](skills/question-bank-three.md) — Question bank round three, 600 candidates across sixty sections, mother rule and internal question fields. [shared | detailed | free] [B-K]
- [x] [skills/open-skills-sources.md](skills/open-skills-sources.md) — Open-source Skills and models documented with links and licenses, without copying protected content. [shared | detailed | free] [B-K]
- [x] [skills/build-and-secure.md](skills/build-and-secure.md) — Start, build, publish, and secure: creating an app, publishing Web, Apple, and Android, sign-in and Passkeys, and database security from multiple official sources. [shared | detailed | free] [A-K]
- [x] [skills/README.md](skills/README.md) — mandatory skills before execution.
- [x] [skills/skill-router-balance.md](skills/skill-router-balance.md) — load only stage skills plus core security; precedence on conflict. [shared | detailed | free] [B-K]
- [x] [threat-modeling-gate.md](skills/threat-modeling-gate.md) — threat modeling and trust boundaries before any sensitive feature. [shared | detailed | free] [A-K]
- [x] [dependency-license-gate.md](skills/dependency-license-gate.md) — license, maintenance, and standard-library check before any new package. [shared | detailed | free] [B-K]
- [x] [silent-failure-audit.md](skills/silent-failure-audit.md) — empty catch blocks, misleading defaults, unhandled promises before delivery. [shared | detailed | free] [B-K]
- [x] [public-repo-hygiene.md](skills/public-repo-hygiene.md) — files, history, images, and links scanned before a repository goes public. [shared | detailed | free] [A-K]
- [x] [lifecycle/security.md](lifecycle/security.md) — the security stage.
- [x] Secret rules: no API keys, passwords, or user data in a public repository; secrets live only in your private repository and its environment settings.
- [x] [legal-sources/README.md](legal-sources/README.md) — general published rules and the rule to research your own country's law when building, with no country-specific law.

## Web development skills — balanced set

Load through the router by stage; never activate all at once.

- [ ] [skills/skill-router-balance.md](skills/skill-router-balance.md) — Skill router and balance: load only stage skills, precedence on conflict. [shared | detailed | free] [B-K]
- [ ] [skills/system-design-gate.md](skills/system-design-gate.md) — System design gate: boundaries, contracts, failure modes, simplest fit. [shared | detailed | free] [B-K]
- [ ] [skills/api-contract-design.md](skills/api-contract-design.md) — API contract design: errors, versioning, validation, authorization. [shared | detailed | free] [B-K]
- [ ] [skills/database-design-performance.md](skills/database-design-performance.md) — Database design and performance: constraints, indexes, migrations. [shared | detailed | free] [B-K]
- [ ] [skills/testing-strategy.md](skills/testing-strategy.md) — Testing strategy: behavior tests, regression tests, deterministic CI. [shared | detailed | free] [B-K]
- [ ] [skills/cart-quick-start.md](skills/cart-quick-start.md) — Five-minute cart quick start: starter template, mandatory dependencies, diff preview, readiness check. [shared | detailed | free] [B-K]
- [ ] [skills/prompt-quality-measurement.md](skills/prompt-quality-measurement.md) — Prompt quality measurement: before/after, ambiguity, consistency, conditional coverage. [shared | detailed | free] [B-K]
- [ ] [skills/prompt-critique.md](skills/prompt-critique.md) — Prompt critique before approval. [shared | detailed | free] [B-K]
- [ ] [examples/reference-examples.md](examples/reference-examples.md) — Reference examples from CART.md to a working product, with similar ones as variants. [shared | detailed | free] [B-K]
- [ ] [skills/debugging-root-cause.md](skills/debugging-root-cause.md) — Root-cause debugging: reproduce, hypothesize, fix the cause. [shared | detailed | free] [B-K]
- [ ] [skills/code-review-gate.md](skills/code-review-gate.md) — Code review gate: diff review, untrusted AI code, small changes. [shared | detailed | free] [B-K]
- [ ] [skills/refactoring-safety.md](skills/refactoring-safety.md) — Safe refactoring: characterization tests, small reversible steps. [shared | detailed | free] [C-K]
- [ ] [skills/frontend-state-forms.md](skills/frontend-state-forms.md) — Frontend state and forms: state separation, four screen states. [shared | detailed | free] [B-K]
- [ ] [skills/web-performance-budget.md](skills/web-performance-budget.md) — Web performance budget: bundle, LCP, CLS, INP on phone profile. [shared | detailed | free] [B-K]
- [ ] [skills/accessibility-audit.md](skills/accessibility-audit.md) — Accessibility audit: semantic HTML, keyboard, WCAG 2.2 AA. [shared | detailed | free] [B-K]
- [ ] [skills/seo-discoverability.md](skills/seo-discoverability.md) — SEO and discoverability: canonical, structured data, sitemap. [shared | detailed | free] [C-K]
- [ ] [skills/observability-production.md](skills/observability-production.md) — Observability: structured logs, alerts, correlation ids. [shared | detailed | free] [B-K]
- [ ] [skills/ci-cd-release-safety.md](skills/ci-cd-release-safety.md) — CI/CD release safety: gates, feature flags, rollback. [shared | detailed | free] [B-K]

## Cart rules

- A disabled platform key means no prompts from that platform, and security stays active regardless.
- Shared material is copied once, never duplicated per platform.
- What you do not mark does not enter your project; what is in the security section always enters.
