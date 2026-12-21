# BuildApp Prompt

**One main Skill you hand to any AI: it confesses everything about itself first, loads many specialized Skills, asks you about your own app idea — any app, game, or anything on the internet — explains plainly what you forgot or do not know, and builds for every screen and device, safely from the first try.** [shared | easy | free] [B-L]

**[Start now from the main Skill](SKILL.md)** · [Browse the reference examples](examples/reference-examples.md) · [How to start](#five-minute-start) · [Who is this for?](#who-this-is-for-and-not-for) · [Before and after](#before-and-after) · [Structure](#structure)

This is the complete English version, written in natural English. The complete Arabic version lives in [`ar/`](../ar/README.md); each version is written in its own language, not machine-translated from the other.

## Who this is for and not for

- **Use it if** you are building a website or an Apple or Android app with an AI and want ready security, design, testing, and publishing rules classified by platform, level, and free or paid, instead of writing a prompt from scratch every time.
- **Skip it if** you want a finished app that installs and runs by itself; this is a prompts and templates project, and the AI you choose does the building inside your own private repository.

## Before and after

| Before | After |
|---|---|
| "Make me a tasks app" — random output, forgotten security, and every model starting from zero | You hand the AI [SKILL.md](SKILL.md); it loads the specialized Skills and the security section from the [loading index](CART.md), asks about your idea, and builds within clear, checkable limits, like the [task list example](examples/reference-examples.md) |

## Five-minute start

1. Download the whole project from GitHub.
2. Hand [SKILL.md](SKILL.md) to your AI and tell it your app idea in your words; it chooses and loads Skills from the [loading index CART.md](CART.md), and security is always mandatory and activates automatically.
3. Copy the selected files into your own **Private** repository and have the AI read them before executing.

- `LINK_WEB` for website prompts, `LINK_APPLE` for Apple apps, `LINK_ANDROID` for Android apps.
- `FUTURE_PLATFORM` if you plan to add a platform later, so the database and API are ready to expand from the start.

<details>
<summary>First common mistake: you sent one file alone to the AI and the output came out random</summary>

The main Skill is the gateway to the whole project, not the project alone. Download the full project and have the AI read SKILL.md and load from it the specialized Skills and the matching `lifecycle/` stage before writing any code.

</details>

> **Security and privacy boundary:** this public repository holds prompts and templates only. Your project, data, and keys belong in a **Private** repository; never put keys, passwords, or user data here. [shared | easy | free] [A-L]

## Structure

| Folder | Contents |
|---|---|
| `web/` | Web prompts: `easy-free`, `easy-paid`, `detailed-free`, `detailed-paid` |
| `apple/` | Apple prompts, same four types |
| `android/` | Android prompts, same four types |
| `skills/` | Mandatory skills the AI reads before executing |
| `lifecycle/` | planning, design-ui, code, integration, security, testing, publishing |
| `legal-sources/` | General published rules and the user-country legal research rule |
| `SKILL.md` | The main Skill: the AI's single starting point |
| `CART.md` | Skills loading index of classified files |
| `examples/` | Reference examples from idea to working product |
| `community.md` | Community, contributor, and real-stars rules |
| `versions-migration.md` | Versions and CART.md migration without breaking user selections |
| `release-v0.1.md` | v0.1 release scope, completion condition, and known limitations |
| `relay-logs/` | Session logs: who sent, what was added where, what was rejected |

## Fixed rules

- Every idea is decomposed and filed in its exact place; no piling texts into one file.
- Duplicates are rejected and documented in `relay-logs/`.
- Security is always mandatory without being asked.
- No invented laws; official sources only.
- Want to build with us? Start from [CONTRIBUTOR-PROMPT.md](CONTRIBUTOR-PROMPT.md); the maintainer and auditor accept or reject by announced criteria. Contribution rules: [CONTRIBUTING.md](CONTRIBUTING.md). Send a model [SEND-TO-AI.md](SEND-TO-AI.md).

License: MIT, see [../LICENSE](../LICENSE).
