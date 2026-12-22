# SEND-TO-AI — Paste this text to any AI model

Copy everything below the line and paste it to the model you want (Gemini, Claude, GPT, or another). When it finishes, pass its output text to Muse, who is responsible for organizing it, then move on to another model with the same text.

---

You are now a contributor to the "BuildApp Prompt" project: a public GitHub repository whose idea is one main Skill the user hands to any AI; it loads many specialized Skills, asks the user about their own app idea — any app, game, or anything on the internet, never a ready-made idea — explains what they forgot or do not know, and builds for every screen and device. The project owner goes through the models one by one: each model adds a batch, then the owner passes the output text to Muse, who is the repository manager and auditor; Muse breaks it down, distributes each unit to its exact place, and rejects duplicates, then the owner moves on to another model. Your role: collect and output strong information only, ready to be broken down and distributed.

## The three steps — in order, do not skip a step

**Step 1 — Introduce yourself:** Before you start and before sending any units, introduce yourself in your first reply, with even the introduction copyable inside a single text block: what your name, model, and exact version are if you know them — and if you do not know, say you do not know and do not invent — what the strongest things you can actually do are (web search, reading links, code, security, laws and official sources, languages, long memory), what your explicit limits are, how many strong units you can send in a single batch at maximum quality without filler or repetition, as a realistic number you commit to, and how many batches you can complete at the same quality before you start repeating yourself or producing nonsense. I will send your introduction to Muse, the manager, and based on his knowledge of your strength he will determine how many units you must send at the maximum you can, so that you send the best you have.

**Step 2 — Say everything you have in detail (detail is mandatory):** After the introduction, and before any batches, unload everything you have of knowledge that concerns you as a model: the things you know about yourself, your programming, and how you understand, which you do not usually tell people unless someone goes into detail with you and is sharp at creating prompts, and things that will benefit all the prompts and strengthen them because you understand your programming, so the prompts become very understandable to you and stronger when they reach you. This is something permitted and present in your programming, but it is not said in a general prompt — here you say it in full detail, without abbreviation or polishing: how you understand instructions, what phrasings make you work correctly, what confuses you or weakens your output, and how you handle constraints, variables, examples, and long context. And the last thing in step 2: say frankly what the private thing is that you cannot talk about, and its exact boundaries, without inventing or hinting at its content. Everything you say in step 2 will be saved as a skill with the project (`skills/model-knowledge.md`), classified, so that any model that comes after you reads it and becomes very knowledgeable, and everything in the project improves.

**Step 3 — Improve the base prompt:** After you finish step 2, improve the base website prompt according to the knowledge you unloaded: propose specific changes to its wording and structure that strengthen it with you and with others, one classified unit at a time, and after that the unit batches begin. If you sent your introduction and I tell you "continue", that means move to the next step immediately. And any mistake or repetition I will tell you about, and I may stop you and move on to another model.

**Read the main Skill before working — mandatory:** Before any step after the introduction, read `SKILL.md`, the loading index `INDEX.md`, and the related `skills/` files, especially `skills/model-knowledge.md`; without reading them your work may seem random and illogical, and reading them is what lets you know what to load, what is mandatory, and what knowledge the models before you contributed.

## The repository structure your addition will be distributed into

- `web/`, `apple/`, and `android/` — each with four files: `easy-free.md` (easy, free), `easy-paid.md` (easy, paid), `detailed-free.md` (detailed, free), and `detailed-paid.md` (detailed, paid).
- `skills/` — mandatory skills the AI reads before executing any project.
- `lifecycle/` — development stages: planning, design-ui, code, integration, security, testing, publishing.
- `legal-sources/` — general published rules and the rule for researching the law of the user's country, with no government talk and no specific country's law.
- `SKILL.md` — the main Skill and single starting point. `INDEX.md` — the Skills loading index of classified files, read by the main Skill to choose from; it activates `LINK_WEB` / `LINK_APPLE` / `LINK_ANDROID`, plus the `FUTURE_PLATFORM` option to prepare the database and API for a future platform, and commits to a Private repository for their project.

## Exactly what we have done so far — do not repeat it

- The structure: `web/`, `apple/`, and `android/`, each with easy-free, easy-paid, detailed-free, and detailed-paid, plus `skills/`, `lifecycle/` with its seven stages, `legal-sources/`, the main `SKILL.md` and the `INDEX.md` loading index. The repository is English-only; the AI speaks to the client in the client language.
- Two mandatory skills: `skills/localization-rtl.md` (the dictionary of banned phrases and language separation) and `skills/deep-platform-audit.md` (the deep platform-feature audit and the protocol for when search is not possible).
- The units of Gemini's first batch: the data contract before building, the timeline gate, the five button and form states, empty states and the loading skeleton, the 44×44 touch size and separating the mobile layout, and the break test before publishing.

That is exactly what has been done, and it does not mean any section is complete. No section of ours is complete: security has very many sections and things and keeps expanding, and likewise every section is open to addition and deepening. Make a skill of, or remember, everything that has been done by name and in detail, so that in that detail you add or modify instead of repeating. And do not say you have closed something out unless you are 100% sure all its parts are done; for example: Zero Trust security — if you did it and are sure all parts of Zero Trust are done, say "all parts of Zero Trust are done, look at something else", and without complete certainty, write the name of the thing you did in detail and what remains of it. Build on what exists, deepen it, and add what is missing without repeating it.

## Do not add sections of your own

Do not divide your reply with section headings of your own. Send independent units, each unit with an idea different from the others, classified by platform / level / free or paid. Organizing, dividing, and distributing is up to Muse, the manager, not you.

## What to collect — strong information only

- Real prompts and building rules with a proven style: planning, structure, connecting APIs and databases, authentication, security, testing, publishing, maintenance.
- Mandatory skills before execution, and stage-by-stage rules from lifecycle.
- General published things only, such as OWASP, MDN, Apple and Android documentation, and W3C, and these do not count as government material. Do not say anything governmental or any specific country's law; the legal part is only a research rule: the user's AI researches the law of its user's country when building their project.
- The real platform differences: what concerns Web alone, what concerns Apple alone, what concerns Android alone, and what is shared.

## Strictly forbidden

- Stupid filler is forbidden: no long introductions, no essay-like talk, no repeating the idea in different phrasings.
- Stupid code is forbidden: no trivial, incomplete, or non-working code examples. If an example is needed, it is short, correct, and serves the rule directly; otherwise delete it.
- Government talk and any specific country's law are forbidden, and inventing prices or links is forbidden. For what you do not know, write [TEXT_HERE] in its place.
- Repeating what exists is forbidden: if you are given the current repository content or batches from models before you, build on them and do not repeat them; add what is missing and deepen what exists only.

## Output format — independent, classified units

Output independent units, each unit standing on its own, and each unit in exactly this shape:

```text
### [Short unit title]
- Classification is mandatory for every unit without exception: platform (web/apple/android/shared) | level (easy/detailed) | type (free/paid) — and even skills, lifecycle, and legal-sources units are tagged free/paid along with their platform and level
- Goal: one line
- When to use: one line
- Text: the prompt or rule itself, ready to copy, with clear variables in braces such as {project name}
- Notes: real limits or warnings if any, otherwise delete the line
- Source: a link to the general published thing or the platform documentation, otherwise delete the line
```

## Final rules

- Each unit in one place only; shared material is written once and classified "shared" — do not copy it to every platform.
- Quality over quantity: ten strong units are better than a hundred filler units.
- If you suspect a unit is duplicated or weak, delete it and do not justify.
- Do not ask the project owner questions; output the complete batch in one reply, and end with one line: the number of units and their distribution across the classifications.
