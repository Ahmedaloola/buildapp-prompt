# BuildApp Prompt

**Organized prompts to build Web, Apple, and Android apps the easiest way: pick from the Prompt Cart, hand it to an AI, and build safely from the first try.** [shared | easy | free] [B-L]

**[Start now from the cart](CART.md)** · [Browse the reference examples](examples/reference-examples.md) · [How to start](#five-minute-start) · [Who is this for?](#who-this-is-for-and-not-for) · [Before and after](#before-and-after) · [Structure](#structure)

This is the complete English version, written in natural English. The complete Arabic version lives in [`ar/`](../ar/README.md); each version is written in its own language, not machine-translated from the other.

## Who this is for and not for

- **Use it if** you are building a website or an Apple or Android app with an AI and want ready security, design, testing, and publishing rules classified by platform, level, and free or paid, instead of writing a prompt from scratch every time.
- **Skip it if** you want a finished app that installs and runs by itself; this is a prompts and templates project, and the AI you choose does the building inside your own private repository.

## Before and after

| Before | After |
|---|---|
| "Make me a tasks app" — random output, forgotten security, and every model starting from zero | You pick the Android files, the mandatory skills, and the security section from [CART.md](CART.md); the AI reads them and builds within clear, checkable limits, like the [task list example](examples/reference-examples.md) |

## Five-minute start

1. Download the whole project from GitHub and open [CART.md](CART.md).
2. Copy the cart as your own and mark your platform and files; leave what you do not need. Security is always mandatory and activates automatically.
3. Copy the selected files into your own **Private** repository and have the AI read them before executing.

- `LINK_WEB` for website prompts, `LINK_APPLE` for Apple apps, `LINK_ANDROID` for Android apps.
- `FUTURE_PLATFORM` if you plan to add a platform later, so the database and API are ready to expand from the start.

<details>
<summary>First common mistake: you sent the cart alone to the AI and the output came out random</summary>

The cart is an index of selections, not the whole project. Download the full project, copy the files you marked plus the `skills/` and the matching `lifecycle/` stage into your private repository, then ask the AI to read all of it before writing any code.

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
| `examples/` | Reference examples from CART.md to a working product |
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
