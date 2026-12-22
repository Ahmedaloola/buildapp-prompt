# Planning — planning

> Required classification: every unit here must be tagged in its title as [platform | level easy/detailed | free or paid], with no exceptions.
Defining the idea, audience, platforms, and features before writing any code.

> Status: Template awaiting the first batch. Every rule or step for this stage belongs here in its own section, not at the end of another file.

## Stage goal

[TEXT_HERE]

## Required inputs before starting

- [TEXT_HERE]

## Steps

1. [TEXT_HERE]

## Related prompts

- [TEXT_HERE: links to sections in web/apple/android]

## Verification before moving to the next stage

- [ ] [TEXT_HERE]

## Contract-first data schema — [shared | detailed | free]

Before building any screen, define one shared data contract (`api-contract.json` or `schema.sql`) with `platform_id`, `client_version`, and flexible extension fields. Adding Apple or Android later through `FUTURE_PLATFORM` must not break the existing database. Source: Gemini, PATCH_BATCH_01.

## Timeline gate — [shared | detailed | free]

Estimate realistic days per phase — design, code, integration, testing, publishing — and name every task that needs a human: accounts, API keys, store approvals. Source: Gemini, PATCH_BATCH_01.

## Budget caps before paid services — [shared | detailed | paid]

Before calling any paid service, tie the project budget to a consumption table: split the set amount across database, hosting, backups, then paid APIs, and enforce a daily or monthly spending cap with automatic stop barriers so attacks or retry loops cannot drain the balance. Source: Gemini, batch 02.

## Architecture decision records (ADR) — [shared | easy | free]

When a consequential technical decision is made in {project name} (database choice, auth provider, storage pattern, core library), create a short file in `docs/adr/` with the date, problem and context, the decision taken, rejected alternatives and why, and expected consequences. This stops any later AI model or developer from breaking earlier decisions unknowingly. Source: Gemini batch 05.

## Standard README and runbook — [shared | easy | free]

Include a short, practical `README.md` at the {project name} repository root: requirements, local run/test/build commands, environment variable names (never secret values), how to run migrations, and the deploy and rollback path, so any later developer or AI model can run the project within minutes without guessing. Source: Gemini batch 10.
