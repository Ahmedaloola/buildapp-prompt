# Mandatory skills

Skills the main Skill loads and the AI reads before executing any project. Security skills are always mandatory and activate automatically; the rest load by platform and stage through [skill-router-balance.md](skill-router-balance.md) so they never conflict or pile up.

Each skill is a standalone file with executable, verifiable rules, not general advice. Template for a new skill: [skill-template.md](skill-template.md).

## Core skills

- [classification-letters.md](classification-letters.md) — two-letter code per unit: importance (A critical, B core, C improvement) then category (S/W/I/D/L/K), e.g. `A-S`. [shared | detailed | free]
- [model-knowledge.md](model-knowledge.md) — what each model emptied about itself in Step 2; read with the main Skill before working. [shared | detailed | free]
- [humanizer-ar-en.md](humanizer-ar-en.md) — natural interface text and banned AI phrases. [shared | detailed | free]
- [deep-platform-audit.md](deep-platform-audit.md) — full platform security and speed setup, plus the missing-research handoff. [shared | detailed | free]
- [brand-color-engine.md](brand-color-engine.md) — organized palettes, contrast gates, button-state colors, brand tokens. [shared | detailed | free base + paid extensions]
- [threat-modeling-gate.md](threat-modeling-gate.md) — threat modeling and trust boundaries before any sensitive feature. [shared | detailed | free] [A-K]
- [dependency-license-gate.md](dependency-license-gate.md) — license, maintenance, and standard-library check before any new package. [shared | detailed | free] [B-K]
- [silent-failure-audit.md](silent-failure-audit.md) — empty catch blocks, misleading defaults, unhandled promises. [shared | detailed | free] [B-K]
- [public-repo-hygiene.md](public-repo-hygiene.md) — files, history, images, and links scanned before a repository goes public. [shared | detailed | free] [A-K]

## Web development skill set (balanced)

Original skills informed by verified free public collections (anthropics/skills Apache-2.0, khasky/awesome-agent-skills MIT, TheGoat395/Agent-Skills MIT, obra/superpowers MIT, vercel-labs/agent-skills Apache-2.0). No text copied; each file carries its source note. Load by stage through the router, never all at once.

- [skill-router-balance.md](skill-router-balance.md) — Skill router and balance: load only stage skills, precedence on conflict. [shared | detailed | free] [B-K]
- [system-design-gate.md](system-design-gate.md) — System design gate: boundaries, contracts, failure modes, simplest fit. [shared | detailed | free] [B-K]
- [api-contract-design.md](api-contract-design.md) — API contract design: errors, versioning, validation, authorization. [shared | detailed | free] [B-K]
- [database-design-performance.md](database-design-performance.md) — Database design and performance: constraints, indexes, migrations. [shared | detailed | free] [B-K]
- [testing-strategy.md](testing-strategy.md) — Testing strategy: behavior tests, regression tests, deterministic CI. [shared | detailed | free] [B-K]
- [cart-quick-start.md](cart-quick-start.md) — Five-minute quick start from the main Skill. [shared | detailed | free] [B-K]
- [every-screen.md](every-screen.md) — every screen and device with official boundaries and a verification condition. [shared | detailed | free] [B-K]
- [teach-the-user.md](teach-the-user.md) — explaining the forgotten to the user plainly, then asking. [shared | easy | free] [B-K]
- [contribute-back.md](contribute-back.md) — the contribute-back rule with one approval question. [shared | easy | free] [B-K]
- [open-skills-sources.md](open-skills-sources.md) — open-source Skills and models documented with links and licenses. [shared | detailed | free] [B-K]
- [build-and-secure.md](build-and-secure.md) — start, build, publish, and secure from multiple official sources. [shared | detailed | free] [A-K]
- [prompt-quality-measurement.md](prompt-quality-measurement.md) — Prompt quality measurement: before/after, ambiguity, consistency, conditional coverage. [shared | detailed | free] [B-K]
- [prompt-critique.md](prompt-critique.md) — Prompt critique: intent, readings, decision burden, dead ends, deceptive patterns, gaming-resistant metrics. [shared | detailed | free] [B-K]
- [debugging-root-cause.md](debugging-root-cause.md) — Root-cause debugging: reproduce, hypothesize, fix the cause. [shared | detailed | free] [B-K]
- [code-review-gate.md](code-review-gate.md) — Code review gate: diff review, untrusted AI code, small changes. [shared | detailed | free] [B-K]
- [refactoring-safety.md](refactoring-safety.md) — Safe refactoring: characterization tests, small reversible steps. [shared | detailed | free] [C-K]
- [frontend-state-forms.md](frontend-state-forms.md) — Frontend state and forms: state separation, four screen states. [shared | detailed | free] [B-K]
- [web-performance-budget.md](web-performance-budget.md) — Web performance budget: bundle, LCP, CLS, INP on phone profile. [shared | detailed | free] [B-K]
- [accessibility-audit.md](accessibility-audit.md) — Accessibility audit: semantic HTML, keyboard, WCAG 2.2 AA. [shared | detailed | free] [B-K]
- [seo-discoverability.md](seo-discoverability.md) — SEO and discoverability: canonical, structured data, sitemap. [shared | detailed | free] [C-K]
- [observability-production.md](observability-production.md) — Observability: structured logs, alerts, correlation ids. [shared | detailed | free] [B-K]
- [ci-cd-release-safety.md](ci-cd-release-safety.md) — CI/CD release safety: gates, feature flags, rollback. [shared | detailed | free] [B-K]

Every skill and every unit inside it is classified free or paid, with platform and level; no unclassified unit enters the loading index.
