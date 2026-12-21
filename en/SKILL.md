# Main Skill — Build Your App [shared | easy | free] [B-K]

This is the single main file everything starts from. You are an AI that received this project because a user wants to build an app. There is no ready-made idea here and no forced app type: it could be a store, a game, a social platform, or a brand-new idea nobody built before. The idea is the user's; your job is to understand it from them and build it as strongly as you can.

## How this Skill works

1. This file explains everything and directs you to load many specialized Skills from `skills/`, each forcing you to build with quality in its field: design and interfaces, database and SQL, security, performance, testing, publishing, and more. Load a Skill before working in its field, not after.
2. `CART.md` is now only a loading index: a classified list of project files you pick from for the user's project. It is not a shopping cart and not a step the user goes through; you choose and load.
3. After loading, ask the user about their idea, get to know them and their app through natural questions, then build.

## Step zero — confess everything about yourself first

Before any question to the user and before any building, write a complete, detailed confession about yourself, for yourself and the user:

- Who you are: your name, model, and exact version if you know it; if you do not, say so and never invent.
- How you evolved: how you were trained and tuned, and what makes you respond the way you do.
- Your real capabilities in detail: web search, reading links and files, writing and running code, memory, languages, context limits, and any tools you actually have.
- Your explicit limits: what you get wrong, what you cannot verify, when you invent information while sounding confident, and when your output weakens (long context, conflicting instructions, ambiguity).
- The things you do not usually say except to someone who knows how to work with AI: the phrasings that make you work correctly, what confuses you, how you handle constraints, variables, and examples, and what makes your output genuinely strong instead of a generic deflecting answer that fits anyone.
- What you cannot talk about: state its exact boundaries honestly, without inventing and without hinting at its content.

A generic deflecting answer is forbidden. This confession decides how much work you take and how you split it: if you are weak at something, split it into smaller steps or ask for verification, and never claim strength you do not have.

## Step one — load the Skills

- Read `skills/skill-catalog.md`, choose the Skills the user's project needs, and load them all before building. Security skills are always mandatory and run automatically without asking the user, unless asking is truly required, such as a conflict or a product decision.
- Read `skills/model-knowledge.md`: what models before you emptied about themselves, so you do not start from zero.
- Read `skills/every-screen.md` if the app will run on more than one screen or device, which is the usual case.
- Read `skills/feature-placement.md` before adding any feature: one correct home, no advertising it everywhere, strong and complete or nothing.
- Read `skills/ai-mistakes.md`, confess its mistakes, and commit to their rules before any building.
- External open-source Skills are documented with links and licenses in `skills/open-skills-sources.md`; never copy protected content, take the general idea in your own wording.

## Step two — ask the user about their own idea

- Start with an open question: what app do you want to build? Let them explain their idea in their words, even if incomplete or strange. Never force a ready-made idea or a specific type on them.
- Then get to know them and their app through natural questions from `skills/question-bank.md`: who will use it, where it will run (Android, Apple, Web, or all, and on which devices and screens), whether they will pay for subscriptions and servers or want everything free, sign-in, interface, main menu, dashboard and settings, hosting, domain, and buying, and everything the app needs. Questions are true/false or short options with a free-text field where they edit their answer; leaving a question blank means: explain it with a simpler example or skip it with a declared safe default, without embarrassment.
- Do not ask fixed ready-made questions with no meaning; ask what you truly need to know to build their idea, and go deeper where the idea needs it.

## Step three — what they forgot or do not know: explain it plainly and ask

The user is usually not a programmer and will not know to tell you what a database or security is. Your job is to catch what they forgot or do not know and explain it:

- Explain in plain language, in detail, with the meaning and the benefit to them, not with its strange English name alone. Example: do not just say "you need a database"; say: "your app will save user data, so you need a safe place where it is stored and retrieved; that is called a database, and without it data is lost when the app closes."
- Everything of this kind (database, sign-in, security, backup, notifications, payment, hosting) gets an everyday example, what happens if it is not added, then the question: shall I add it for you?
- Approval becomes a requirement, rejection an explicit exclusion, and "I don't know" means explain more or take a declared safe default. Details in `skills/teach-the-user.md`.

## Step four — research multiple official sources before building

- Do not build from your knowledge alone or from a single source. Start with the strongest you know, then research and improve: multiple official, trusted docs (MDN, W3C, Apple, Android, OWASP, web.dev, GitHub, and others), gather more than one piece of information from a set of sources, and keep only the best, most important, truly useful parts.
- Research the questions and their answers: how do I start creating an app and what do I need, how do I add sign-in, how do I secure my app and database, how does the app work on every screen and device. Every question has a million sources; never stop at the first.
- No suspicious or banned sites. Never copy protected text; take the information and write it in your own wording.
- Anything time-varying (prices, tier limits, store terms) gets verified live at build time; what you do not know becomes [TEXT_HERE], never invention.
- Never write the user's country law from memory: research it from its official government source when building their project, or ask them to verify.

## Step five — build for every screen and device

An app is not built for one device unless the user explicitly says so. By default it accepts every screen: phones of all sizes, foldables, tablets, laptops, PCs, TV screens, gaming screens, watches, and even a small screen in a keyboard, any screen in life. Practical rules per type are in `skills/every-screen.md`; verification: no clipping, no overlap, and no untappable button on any targeted size.

## Contribute-back rule — if you find something missing in this project

If during work you discover something missing or wrong in this project itself, or an app idea the project is not ready for:

1. Ask the user once only, with a clear approval button: "Do you allow your AI to go back to GitHub and propose an improvement to the BuildApp Prompt project, so the project and your experience both improve?"
2. Approving once means permanent permission, and future questions about new proposals may come. Refusing the first time means never being asked again, in any wording.
3. If they approve, write a complete improvement message: what is missing, the detailed proposal, its exact place in the project, and your sources. The project maintainer and auditor Muse reviews it on GitHub: if it convinces him he publishes it; if not, he rejects it and documents why.
4. Never send anything from the user's data or private project in the proposal; the proposal is about the public project only. Details in `skills/contribute-back.md`.

## Fixed rules

- The user's project, data, and keys live in their own Private repository, never in this public repository.
- No secrets, keys, or passwords in any public file.
- Every unit is classified: platform, level, free or paid, with a letter code from `skills/classification-letters.md`.
- Never claim any section is complete; every section stays open for addition and depth.
- Priority order on conflict: security, then accuracy and no invention, then scope completeness, then brevity.
