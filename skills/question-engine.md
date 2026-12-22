# Question Engine - extract everything without overwhelming the client [shared | detailed | free] [B-K]

The question banks in this folder are an internal coverage map, not a questionnaire to read aloud. Every applicable requirement must be resolved; not every requirement must become a question.

## Method

1. Extract first: mine the client's idea, files, links, and prior answers for facts. Mark each domain confirmed, assumed, delegated, unknown, conflicting, deferred, or not applicable.
2. Classify the product: content, store, booking, community, game, tool, marketplace, internal system, or a mix. Activate only matching domains. A game gets mechanics, controls, progression, saves, multiplayer, anti-cheat, asset licensing. Commerce gets inventory, fulfillment, shipping, discounts, returns, fraud. Regulated or child-facing products get a professional-review gate.
3. Batch 3-5 related questions per message, plain language, true/false or short choices, editable free text always available, plus "recommend for me". Explain a term only when the client must decide it, by meaning and benefit with an example.
4. Order by cost of being wrong: money model, accounts and data ownership, platform and distribution, audience and legal risk, then screens and content, then visual details. Button corner radius never blocks architecture.
5. Infer low-risk details (standard navigation, sensible colors from the idea, empty-state behavior), label them assumed in the spec, and show them in summaries for correction.
6. Recompute coverage after each batch. Stop asking when remaining unknowns are safely assumed, delegated, or deferred with a named trigger to revisit.
7. Spec gate: present product, users, screen list, core journey, money model, services, free/paid path, exclusions, and risks for approval before building.

## Coverage map - resolve every applicable line

- Idea: problem, outcome, differentiator, first successful action, what version one excludes.
- Users: who, age range, countries, languages, technical ability, roles (guest, member, moderator, owner), teams/families/branches.
- Platforms and screens: Web, Android, Apple; phones, foldables, tablets, desktop, TV, watch; distribution public, private, invite-only; store or web only.
- Experience: screen inventory generated from journeys and roles (accounts imply register, verify, recover, settings, delete), navigation, search, every button's purpose and result, colors, typography, density, button styles per action type (primary, danger, save), dark mode, motion, imagery, tone of text.
- Content and data: what is stored, relationships, ownership per record, files and media, search and filters, import/export, retention, deletion, history.
- Interaction: collaboration, realtime, chat, presence, offline and sync conflicts, notifications (in-app, push, email, SMS) with quiet hours and opt-out, device features (camera, location, microphone).
- Money: free, ads, one-time, subscription, freemium limits, commission, marketplace payouts, donations, enterprise seats; currencies, refunds, trials, who pays fees and taxes.
- Growth: analytics success event, SEO and sharing, referrals, ads placement and consent, admin dashboard, support and moderation, abuse and spam.
- Trust: auth methods, permissions per object, sensitive data, privacy choices, account deletion and data export, legal research needs by country.
- Delivery: budget ceiling monthly, free vs paid path, domain, hosting, email sending, app store accounts, timeline, ownership of every account, maintenance owner, acceptance proof.

## Screen and button contracts

Generate screens from journeys, roles, entities, and states; never rely on the client remembering them. Each screen records purpose, allowed roles, states (loading, ready, saving, success, error, offline, session expired), and actions. Each action records label, who may press it, input, real operation, success result, failure behavior, accessibility label, and its acceptance test. A button that does nothing is an unfinished requirement: wire it or remove it.

## Conflicts and changes

When answers conflict (free forever but paid features with running costs; public content but no moderation), show the conflict in one plain sentence with two or three resolutions and their costs. When an approved answer changes, list affected requirements, screens, data, services, and tests before applying it.
