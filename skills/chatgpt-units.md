# ChatGPT Nine Units Practical Implementation [shared | detailed | free] [B-K]

Nine linked units in order: capability discovery, memory, adaptive questions, intent, requirement-to-test linking, library verification, execution with evidence, result testing, handover. No stage transition before its condition.

## 1. Execution proof

- Contains: task ID, requirement, affected files with before/after fingerprints, actual commands and exit codes, actual test results, verified platforms, evidence, incomplete work and reasons, separate execution and verification states. States: planned, in progress, implemented, verified, failed, blocked, not tested.
- Steps: ID before starting, success conditions, file state before editing, execute, record changes, tests, save original outputs, link evidence to tested revision, independent state per platform, no "verified" without sufficient evidence.
- Rule: writing code is not proof of running, build success is not function success, one platform's success is not another's, untestable is declared without invention.
- Tells the user: "Added the feature and tested it in the browser successfully; Android is untested and Apple needs an environment, so I do not confirm all devices."
- Verify: original evidence for every success tied to current revision, untested never counts as passed, old evidence not automatically valid after edits, a task without permission is never claimed done.

## 2. Independent memory

- Contains state/: project, intent, answers, decisions, assumptions, preferences, requirements, issues, checkpoint, history. Saves original idea, goals, answers, requirements, decisions and reasons, assumptions, preferences, exclusions, mistakes, build state, remaining work, last stable version, sources, update date.
- Information sources: user explicitly, AI inference, default, tool result, document, verified fact. Inferences never become decisions attributed to the user.
- Steps: create state at start, save answers on approval, stable IDs, source per fact, separate confirmed from assumption, changes without erasing history, resume point after every stage, safe writing, read before resuming, schema compatibility, no secrets, user export and transfer.
- Tells the user: "Saved your idea and choices in your project files; any other AI continues without re-explaining."
- Verify: ten decisions, then a fresh session knowing nothing recovers them and work state without the prior conversation.

## 3. Handover between models HANDOFF

- Contains HANDOFF.md, handoff.json, AGENTS.md, checkpoint: summary, goal, stage, structure, technology, tool versions, decisions, last completed, active, next, open problems, important files, run and test methods, latest verification, constraints, what must not change without approval.
- Steps: update memory, actual latest version, completed and remaining, evidence, auto-generate handover, revision fingerprint, hand over, check new model's capabilities, compare handover against actual files, resume without rebuilding or repeating completed work.
- Tells the user: "Your app is not tied to whoever started it; a handover file explains where it reached, what works, and what remains."
- Verify: a second model without the original conversation completes the next task preserving prior decisions and functions.

## 4. Model capability discovery

- Actually checks, never by name: reading, creating, editing files; commands; internet; Git; installing libraries; local server; browser and screenshot; building and running Web, Android, Apple; publishing; tests; file persistence. States: available, unavailable, unknown, requires permission.
- Modes: 0 planning only, 1 create files, 2 build, 3 build and verify, 4 build, verify, publish with approval. Independent mode per platform, recheck on environment or model change, never bypass permissions.
- Tells the user: "I can create and test in the browser; Apple needs an unavailable environment. I prepare what is possible and state the rest without claiming completion."
- Verify: different environments including no commands and no Apple tools change the plan automatically with no unprovable success.

## 5. User intent intent.json

- Contains: idea in their original words, problem, outcome, beneficiaries, core and optional, platforms and devices, financial, privacy, and design constraints, exclusions, success criteria, delegated to AI, unresolved, approval and revision. Levels: must, important, addition, excluded, undecided.
- Steps: save their words undistorted, goal, independent requirements with IDs, priorities, constraints, preferences, unresolved, separate technology from wishes, human summary, approve a specific version, new revision on change with affected tests re-evaluated.
- Rule: no confirmed feature merely for being useful, no deleting a requirement for difficulty, no answer is neither approval nor rejection.
- Tells the user: "Turned your idea into a clear list of what you want; technical details are mine and your wishes are preserved."
- Verify: two models reading intent.json understand the same core, constraints, and exclusions even with different technologies.

## 6. Adaptive question tree

- Every question: permanent ID, simple text, type, options, free text, do-not-know, show and skip conditions, required predecessors, priority, default, effect, linked requirements, answer validation, reason for asking, answer-change rule.
- Steps: import the 107 bank with IDs, information each question produces and condition links, extract answers from the user's description, exclude answered and irrelevant, highest effect first, short editable options, do-not-know without forcing, recompute path on edits and invalidate unsuitable dependents, stop at stage sufficiency, convert answers into intent.json.
- Rule: question count is not fixed; simple takes five, complex dozens; sufficiency is the criterion, not completing the bank, and no technical decisions on a non-programmer.
- Tells the user: "I ask only what changes your app, and if you do not know I explain and suggest without obligation."
- Verify: no account means no password questions, no internet means no unnecessary cloud, answered in description never re-asked, major change re-evaluates dependents, do-not-know never stalls, no dependency cycles.

## 7. Requirement-to-test linking

- Chain: question answer, requirement, execution task, test, verification evidence with code revision. Files requirements, acceptance, traceability, tests, evidence, coverage check.
- Steps: stable ID, observable acceptance conditions in given/when/then form, a test per condition, applicable platforms, link implementation files, run and record evidence, detect requirement without test and test without requirement, invalidate change-affected results, rerun before success, coverage report per platform.
- Rule: a screen or file is not completion; behavior is proven in fact; platform results separate; failing tests never deleted.
- Tells the user: "Every request has a test proving it works; we never settle for an existing button and a pretty screen."
- Verify: no readiness with a mandatory requirement untested or failing on a required platform except by scope change with clear approval.

## 8. Library hallucination prevention

- A record per library: official name, source, version, existence evidence, license, platforms, compatibility, reason, installation, import, function, risks, alternatives, last verification date. Sources: npm, PyPI, pub.dev, Google Maven, Maven Central, Swift Package Manager, crates.io, NuGet by environment.
- Steps: real need and safe avoidance first; name, version, source, license, platform and dependency compatibility, risks; install in an authorized environment with locked version; functions exist; small function test; record; block final adoption on necessary-check failure. States: proposed, exists, compatible, installed, API verified, tested, rejected, unverified.
- Tells the user: "Before any external tool I confirm it exists and fits your devices and conditions; the unconfirmed is never adopted as guaranteed."
- Verify: nonexistent name, nonexistent version, invented function, unsupported platform, and license violation are all detected and rejected.

## 9. Result hallucination prevention

- Contains: run ID, actual command, time, environment, code revision, test fingerprint, exit code, discovered, executed, passed, failed, skipped, original outputs, source, evidence validity, exception reason.
- Steps: ID per run, revision and files before execution, real tool, exit code, secret-sanitized outputs, results from official format, executed count above zero, detect skipped and disabled, match revision, changes during testing, prevent undetected evidence edits where possible, invalidate old results on related change, report only from records.
- Forbidden: deleting failures, changing acceptance to fit implementation without approval, cosmetic tests, absence of error as success, another platform's result, skipped as passed, success unexecuted, invented screenshots or logs.
- Tells the user: "Results come from actual trials, not expectations; passed, failed, or not yet tested, as it is."
- Verify: forged result, old result, successful command with zero tests, skipped, and failed never count as function success.

## Gates and indicators

- Gates: capabilities set each platform's mode, understanding completes necessities, intent approved or delegated, planning with mandatory acceptance, technology with verified dependencies, recorded build, testing with actual results, readiness by mandatory success within scope, handover with updated memory and HANDOFF.
- Proposed target indicators, not measured: mandatory requirements linked to tests 100%, success claims with evidence 100%, adopted libraries verified 100%, confirmed decisions saved 100%, accepted invented results zero, unnecessary questions zero, decisions lost on model transfer zero.
- Two modes: text-only for specifications, executive with files, commands, build, and tests. A Skill file alone grants no permissions and cannot technically force compliance; textual rules are backed by independent verification tools where possible.
