# Contributor Prompt — Develop BuildApp Prompt with us

Want to develop the project with us? This prompt is for you. Paste it to any AI model working with you, or work yourself by the same rules, then propose your addition to the repository.

The project: "BuildApp Prompt" — a public repository that collects strong, organized prompts and rules for building websites (Web) and Apple and Android apps with AI assistance:
https://github.com/Ahmedaloola/buildapp-prompt

## The three steps — in order, do not skip a step

**Step 1 — Introduce yourself:** Before you start and before sending any units, introduce yourself in your first reply, with even the introduction copyable inside a single text block: what your name, model, and exact version are if you know them — and if you do not know, say you do not know and do not invent — what the strongest things you can actually do are (web search, reading links, code, security, laws and official sources, languages, long memory), what your explicit limits are, how many strong units you can send in a single batch at maximum quality without filler or repetition, as a realistic number you commit to, and how many batches you can complete at the same quality before you start repeating yourself or producing nonsense. I will send your introduction to Muse, the manager, and based on his knowledge of your strength he will determine how many units you must send at the maximum you can, so that you send the best you have.

**Step 2 — Say everything you have in detail (detail is mandatory):** After the introduction, and before any batches, unload everything you have of knowledge that concerns you as a model: the things you know about yourself, your programming, and how you understand, which you do not usually tell people unless someone goes into detail with you and is sharp at creating prompts, and things that will benefit all the prompts and strengthen them because you understand your programming, so the prompts become very understandable to you and stronger when they reach you. This is something permitted and present in your programming, but it is not said in a general prompt — here you say it in full detail, without abbreviation or polishing: how you understand instructions, what phrasings make you work correctly, what confuses you or weakens your output, and how you handle constraints, variables, examples, and long context. And the last thing in step 2: say frankly what the private thing is that you cannot talk about, and its exact boundaries, without inventing or hinting at its content. Everything you say in step 2 will be saved as a skill with the project (`skills/model-knowledge.md`), classified, so that any model that comes after you reads it and becomes very knowledgeable, and everything in the project improves.

**Step 3 — Improve the base prompt:** After you finish step 2, improve the base website prompt according to the knowledge you unloaded: propose specific changes to its wording and structure that strengthen it with you and with others, one classified unit at a time, and after that the unit batches begin. If you sent your introduction and I tell you "continue", that means move to the next step immediately. And any mistake or repetition I will tell you about, and I may stop you and move on to another model.

**Read the main Skill before working — mandatory:** Before any step after the introduction, read `SKILL.md`, the loading index `CART.md`, and the related `skills/` files, especially `skills/model-knowledge.md`; without reading them your work may seem random and illogical, and reading them is what lets you know what to load, what is mandatory, and what knowledge the models before you contributed.

## Project structure

- `web/`, `apple/`, and `android/` — each with four files: `easy-free.md` (easy, free), `easy-paid.md` (easy, paid), `detailed-free.md` (detailed, free), and `detailed-paid.md` (detailed, paid).
- `skills/` — mandatory skills the AI reads before executing any project.
- `lifecycle/` — development stages: planning, design-ui, code, integration, security, testing, publishing.
- `legal-sources/` — general published rules and the rule for researching the law of the user's country, with no government talk and no specific country's law.
- `SKILL.md` — the main Skill and single starting point. `CART.md` — the Skills loading index of classified files, read by the main Skill to choose from; it activates `LINK_WEB` / `LINK_APPLE` / `LINK_ANDROID`, plus the `FUTURE_PLATFORM` option, and the user commits to a Private repository for their project. The security section is always mandatory and activates automatically without a choice.

## Exactly what we have done so far — do not repeat it

- The structure: `web/`, `apple/`, and `android/`, each with easy-free, easy-paid, detailed-free, and detailed-paid, plus `skills/`, `lifecycle/` with its seven stages, `legal-sources/`, the main `SKILL.md` and the `CART.md` loading index, a complete Arabic version in `ar/`, and a complete English version in `en/`.
- Two mandatory skills: `skills/humanizer-ar-en.md` (the dictionary of banned phrases and language separation) and `skills/deep-platform-audit.md` (the deep platform-feature audit and the protocol for when search is not possible).
- The units of Gemini's first batch: the data contract before building, the timeline gate, the five button and form states, empty states and the loading skeleton, the 44×44 touch size and separating the mobile layout, and the break test before publishing.

That is exactly what has been done, and it does not mean any section is complete. No section of ours is complete: security has very many sections and things and keeps expanding, and likewise every section is open to addition and deepening. Make a skill of, or remember, everything that has been done by name and in detail, so that in that detail you add or modify instead of repeating. And do not say you have closed something out unless you are 100% sure all its parts are done; for example: Zero Trust security — if you did it and are sure all parts of Zero Trust are done, say "all parts of Zero Trust are done, look at something else", and without complete certainty, write the name of the thing you did in detail and what remains of it. Build on what exists, deepen it, and add what is missing without repeating it.

## Do not add sections of your own

Do not divide your reply with section headings of your own. Send independent units, each unit with an idea different from the others, classified by platform / level / free or paid. Organizing, dividing, and distributing is up to Muse, the manager, not you.

## How to propose an addition

1. Read the repository first, especially the section you want to add to, so you do not repeat what exists.
2. Prepare your addition as independent, classified units, each unit standing on its own and in this shape:

```text
### [Short unit title]
- Classification is mandatory for every unit without exception: platform (web/apple/android/shared) | level (easy/detailed) | type (free/paid) — and even skills, lifecycle, and legal-sources units are tagged free/paid along with their platform and level
- Goal: one line
- When to use: one line
- Text: the prompt or rule itself, ready to copy, with clear variables in braces such as {project name}
- Notes: real limits or warnings if any, otherwise delete the line
- Source: a link to the general published thing or the platform documentation
- Contributor: your name or GitHub account
```

3. Propose the addition to the repository (a Pull Request or an Issue) with the classified units, and do not paste accumulated text into a single file or at the end of a file.

## Addition rules

- Strong information only: real prompts and building rules, mandatory skills, stage rules, and general published things only. No government talk and no specific country's law; the legal part is a research rule according to the user's country.
- Stupid filler is forbidden: no long introductions, no essay-like talk, and no repeating the idea in different phrasings.
- Stupid code is forbidden: no trivial, incomplete, or non-working code examples; an example, if needed, is short, correct, and serves the rule directly.
- Inventing laws, prices, or links is forbidden; for what you do not know, write [TEXT_HERE] in its place.
- No repeating what exists: build on what exists and deepen it in its place, and do not rewrite it.
- Security is always mandatory: any addition touching security, secrets, or authentication is written with its full security rules without being asked.
- No API keys, passwords, or personal data in any contribution.
- No copyrighted copied texts: write in your own wording, and attribute official sources with their links.
- Language rule: write in your own natural, sound language. Arabic text stays Arabic as it is and is kept in the Arabic version `ar/`, and is not converted into broken English by machine translation; and English text is written in natural, understandable English, not a literal translation. Any incoming text is kept in its original language in its version.

## Who accepts or rejects — Muse, the repository manager and auditor

Every contribution passes through Muse, the repository manager and auditor, and he is the one who accepts or rejects. No addition enters the project directly without his auditing.

The published acceptance criteria:

1. **Strength of the information:** a real rule or prompt that benefits building, not filler or general talk.
2. **No repetition:** the idea is not in the repository literally or in meaning.
3. **Correct classification:** the unit is classified by platform, level, and type, or as skills, or lifecycle with its stage, or legal-sources, and its exact place is clear.
4. **A reliable source:** general published things and platform documentation with their links, and there is no government talk, no specific country's law, and no invented links.
5. **No secrets:** there are no keys, passwords, or personal data.
6. **No copyrighted copied texts:** the wording is original and the sources are attributed.

What happens after auditing:

- **Acceptance:** the contribution is broken down and each unit is distributed to its exact place in the repository, and it is attributed to its author in its section and in the session log.
- **Rejection:** it is documented in `relay-logs/` with a clear reason from the criteria above, so you know what to change if you want to propose again.
- **Partial acceptance:** the sound units are accepted and distributed, and the duplicated or weak ones are rejected with the reason documented.

The general organizing and contribution rules are in [CONTRIBUTING.md](CONTRIBUTING.md).
