# BuildApp Prompt

An English-only open-source Skill that turns any AI into a full product builder for non-programmers. Give the AI this repository, tell it your idea, and it loads the specialized skills itself, asks until everything is specified, then builds the complete product: screens, database, accounts, hosting, deployment, payments, ads, analytics, legal research, operations, and ownership handover. Not design only, not HTML only.

## Use it

Send this to your AI:

```text
Load and follow this Skill:
https://raw.githubusercontent.com/Ahmedaloola/buildapp-prompt/main/SKILL.md

Read its manifest, load the specialized skills my project needs yourself, then interview me before building. Speak to me in my language. Do not claim you loaded, built, tested, or deployed anything unless you actually did.
```

Then describe your idea in your own words. The AI asks in small batches, explains what you forgot, shows a spec for approval, and builds on a free path first. Paid services are simulated or test-mode until you approve a named amount.

Honest limits: an AI with no browsing, GitHub access, file creation, or code execution cannot load or build everything by itself. The Skill makes it declare its real mode (FULL, BUILD, GENERATE, SPECIFY, or BLOCKED) instead of pretending. In the Gemini app, import this repository through the GitHub app; a pasted repository link alone is not loaded. Coding agents that support Agent Skills can install the repository skills with their native skill installer.

## Structure

- `SKILL.md` - main orchestrator, the only entry point.
- `manifest.json` / `INDEX.md` - machine and human index of every loadable file with raw URLs.
- `skills/` - specialized skills: question engine, end-to-end delivery, monetization and ads, services wiring, security, screens, platforms, and more.
- `web/`, `apple/`, `android/`, `lifecycle/`, `legal-sources/` - platform and lifecycle units.
- `docs/history/` - session logs, excluded from client loading.

Repository files are English only. The AI interviews and explains in the client's language, and generated products support the client's languages and RTL when needed.

License: MIT. Inspiration sources and licenses are credited in `CREDITS.md`.
