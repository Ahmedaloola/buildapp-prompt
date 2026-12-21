# ChatGPT Gaps and Priorities [shared | detailed | free] [B-K]

ChatGPT proposed 250 candidate ideas, many duplicating or overlapping existing material, so they are not confirmed gaps before comparison with the repository. Adopted here are the top 20 priorities and the proposed file structure; the rest are candidates reviewed one by one before entering.

## Top 20 priorities

1. Prove execution instead of claiming completion: checkable evidence for every completed task.
2. Memory independent of the AI model: decisions, files, and progress inside the project itself.
3. Completion by any other AI: HANDOFF.md with current state and next step.
4. Discover model capabilities before building: check reading, writing, commands, and tests so it never promises what it cannot do.
5. Unified user-intent contract: intent.json in understandable organized language preventing intent-execution drift.
6. Adaptive question tree: never show 107 questions to every user; each question's appearance depends on earlier answers.
7. Link every requirement to a test: a requirement ID matched by a test ID.
8. Turn known mistakes into reproducible failing tests.
9. Turn gaps into acceptance conditions with required evidence to close each gap.
10. Prevent library hallucination: check the package registry before adopting any library.
11. Prevent invented test results: save actual run outputs.
12. Test complete user journeys from opening the app to achieving the goal.
13. Platform capability matrix: each platform's support per function, never assumed identical.
14. Resume after interruption: checkpoint.json updated after every stage.
15. Reproducible build: pinned versions and build environment.
16. Measure Skill impact independently: same model with and without it.
17. Universal app-description format: an open JSON or YAML standard exchanging ideas between tools.
18. Quality gates not silently bypassable: automated success conditions with recorded authorized exceptions.
19. Verifiable build certificate: a report tied to release fingerprint and test results.
20. Final project independence from the Skill: a standard project developed and maintained without depending on the original.

## Proposed open-standard file structure

- SKILL.md main instructions, AGENTS.md AI instructions inside the user's project.
- questions.json question bank, errors.json confessed mistakes, gaps.json known gaps, with permanent IDs per item.
- intent.json user intent, app-spec.json unified specification, capabilities.json platform and tool capabilities.
- assumptions.json assumptions, decisions.json decisions, acceptance.json acceptance conditions, traceability.json requirement-to-implementation links.
- checkpoint.json resume point, HANDOFF.md handover to another model, verification.json verification results.
- benchmarks/ Skill performance tests, modules/ specialized units, schemas/ file validation standards.

## Success criterion

Not that the AI wrote an app, but that a person who does not know programming owned a working app they can verify, edit, move, and maintain with any qualified AI, without lock-in to a model, company, conversation, or technology.
