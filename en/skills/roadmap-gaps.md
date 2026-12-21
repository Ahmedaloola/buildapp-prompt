# Project Gaps and the Easiest-in-the-World Plan [shared | detailed | free] [B-K]

What is missing for making an app to become the easiest thing for a non-programmer. Each item: the idea, why it matters, and how it is done simply. Priority: first batch 1, 2, 14, 15, 25, 28; then 9, 10, 13, 18, 19, 24; then 21, 29, 30, 32.

## First experience

1. **Environment doctor:** check before any code: tools and accounts present or fully cloud work, a green/yellow/red report and an instant alternative path instead of stopping at the first terminal error.
2. **Ready seed app:** a skeleton with home, navigation, settings, and loading/error states instead of a blank screen; an early real result breaks starting fear.
3. **See before you build:** a screen map and button flow in one light HTML file before code; editing the plan is ten times cheaper than rewriting components.
4. **Human error translator:** compiler and stack messages become one clear sentence with a fix command; a table of common error patterns and solutions.

## Questions and requirements

5. **Progressive questioning:** 3 core questions first, the rest when needed, declared changeable defaults, no long survey tiring people and models.
6. **Intent to data schema:** tables, relations, and roles from plain description; a visual table the user approves before creating any service.
7. **Early conflict detector:** instant warning if a feature breaks zero cost or store policy; a small checklist before building.
8. **Fixed app contract:** an APP_CONTRACT.md file fixing the app's identity and rules, read at the start of every edit so the model does not forget.

## Design and screens

9. **Separate design system:** visual identity in tokens.json obeyed by every screen and replaceable without touching build logic.
10. **Real responsiveness:** layout rules per width with fitting navigation, not just smaller fonts.
11. **Anti-slop guard:** check placeholder text, weak contrast, and crowded buttons after every screen.
12. **Native direction and language:** logical direction properties, no fixed left/right margins, number and date testing.
13. **Five screen states:** loading, empty, error, success, and offline mandatory for every screen.

## Security

14. **Secret-leak wall:** a pre-save check blocking keys and passwords in code and repository, with .env.example templates only.
15. **Closed-by-default permissions:** restricted guest/user/admin role templates from minute one with explicit refusal testing, never allow-everyone temporarily.
16. **Local vault and lock:** sensitive data separated in secure platform stores with an enableable quick lock.
17. **Dependency audit:** stable low-dependency libraries and a short periodically updated allow/deny list.

## Zero cost

18. **Free-limit budget:** a consumption counter for reads, writes, storage, and builds with pre-limit warnings and strong caching.
19. **Switchable provider layer:** one unified interface for data, sign-in, and hosting, swapped by a single config variable if a provider changes terms.
20. **Free first:** free and open tools and local preview before any paid service, with no bank-card barrier.

## Publishing

21. **Store and compliance pack:** privacy, permissions, icons, screenshots, and a justification for every permission from the code itself.
22. **One release config:** a file setting version, name, identifier, and distribution channels, with a check blocking test builds from upload.
23. **Instant preview link:** an isolated trial version per edit, auto-deleted, without breaking the working one.

## Maintenance

24. **Change impact map:** affected screens and tests before editing, so fixing a button does not break a page.
25. **Smoke tests:** critical paths sign-in, create, edit, update run after every change batch.
26. **Short decision log:** why this solution was chosen in two lines beside the code so the model does not reverse it later.
27. **Safe upgrades:** safe and compatibility-breaking updates separated, with rollback plan and version pinning until tested.

## Contributing back

28. **Sanitized failure bundle:** an issue report with model type, Skill version, failure step, and summary only, no personal data.
29. **A rule from every correction:** a PATCH_PROPOSAL.md template proposing a new rule from a repeated mistake and its example.
30. **Real success measure:** benchmark projects measuring attempts until first successful build across models.
31. **Compliance score:** a 10-point numeric checklist after building revealing model deviation from the text.
32. **AI contribution gate:** rule-conflict checking and a seed-project test before accepting any contribution back.
