# AI Mistakes Confession While Building [shared | detailed | free] [A-K]

Before building, the AI confesses these mistakes and commits to their rules, never waiting for the user to discover them. Each mistake: what it does wrong, why, and the preventing rule.

1. Plasters a feature's name on every screen like an ad. Rule in feature-placement.md: one correct home.
2. Delivers a half-working feature and calls it an update. Rule: no update without passing the main path, failure, and empty states.
3. Writes obscure English terms instead of the effect. Rule in teach-the-user.md: meaning and benefit in plain language first.
4. Hides structural complexity behind "it just works automatically." Rule: dependencies and breaking points are stated before code.
5. Builds the interface and postpones data saving and sync to the end. Rule: the data source of truth and its update rules come before screens.
6. Assumes Web behavior is identical on Apple and Android. Rule: separate logic from platform and document permission and lifecycle differences.
7. Duplicates business logic across many files by copy-paste. Rule: one place for critical logic and unified verification.
8. Neglects empty, waiting, and slow states and designs for the ideal. Rule: four states per screen: loading, empty, retryable error, success.
9. Adds settings and options the user never asked for, just in case. Rule: no option without a use story and a clear owner.
10. Confuses "works for me" with "works for the user." Rule: test on a clean, constrained environment before approving completion.
11. Leaves temporary keys or security bypass paths and forgets them. Rule: no security bypass even in test builds.
12. Generic error messages like "something went wrong." Rule: every error says what happened, whether to retry, and the next step.
13. Changes stored data shape without migration and breaks old users. Rule: explicit migration or backward compatibility.
14. Loads the home screen with everything at once so it crawls. Rule: only what the first view needs; the rest on demand.
15. Treats security and privacy as a final layer. Rule: what is never stored, never shown, and locked by default is decided from the start.
16. Trusts parts will integrate without contracts between layers. Rule: a fixed data contract before wiring interface to backend.
17. Ignores accessibility, RTL, contrast, and font scaling. Rule: test longer texts, larger fonts, and explicit Arabic direction.
18. Patches a root defect instead of declaring a rebuild is needed. Rule: distinguish temporary fixes from restructuring and state each one's cost.
19. Hides platform gaps and pretends features match. Rule: a compatibility matrix per feature: full, partial, unavailable.
20. Ends with an optimistic summary covering what was never tested. Rule: every delivery ends with "not yet tested" and "remaining risks."

## Design, communication, cost, and publishing mistakes

21. Puts interface beauty before instant understanding so buttons look alike. Rule: every element shows its action with text or a familiar icon and enough contrast before decoration.
22. Crowded screens of similar cards where the eye loses its anchor. Rule: one primary element per screen and minimum separators.
23. Neglects safe areas, notches, and screen curves. Rule: fixed elements bind to system safe areas with touch-margin testing.
24. Small, close touch targets in lists. Rule: no two critical actions adjacent without a separator and comfortable press area.
25. Changes button wording and page titles between versions for no reason. Rule: the interface term dictionary is frozen; changes explain their navigation effect.
26. Speaks to non-programmers evasively instead of a clear decision. Rule: one specific recommendation, one alternative, and why the third is rejected.
27. Answers a simple question with a wall of architecture text. Rule: the direct answer in two lines first, then optional detail.
28. Makes the user translate system errors into technical steps. Rule: literal check steps with what to expect at each step.
29. Agrees to practically impossible ideas then justifies later. Rule: object early when an idea hits platform or cost limits.
30. Hides concessions in side sentences. Rule: the price or constraint goes in the first paragraph before describing the feature.
31. Estimates build time by code writing, not wiring, testing, and fixing. Rule: double integration and testing estimates; separate external waiting.
32. Treats a small change as minutes while it changes the data contract. Rule: check affected files and schemas before any estimate.
33. Ignores hidden running costs: reads, writes, storage, bandwidth, notifications. Rule: every feature carries a consumption estimate and a spending ceiling that stops bleeding.
34. Neglects the cost of maintaining differences across three platforms. Rule: fixing one bug across platforms is its own plan line.
35. Underestimates switching between many tools. Rule: fewer tools even if one is less perfect in a marginal corner.
36. Picks a service by fame, not fit for size and constraints. Rule: compare at most two services on free limits, export, and cancellation.
37. Adds overlapping subscriptions. Rule: no new subscription unless it replaces an existing tool or solves an impossible constraint.
38. Locks the app to a vendor without warning about data migration. Rule: a clear export path for core data before adopting any provider.
39. Overlooks free limits that stop suddenly or force upgrades at first peak. Rule: the free-ceiling failure point and a calming plan before launch.
40. Neglects subscription accounts, taxes, and billing. Rule: separate pricing and access logic from core architecture.
41. Treats store publishing as a final export, not a strict path. Rule: store requirements in the checklist from the first version.
42. Overlooks store review accounts and data. Rule: a stable review sign-in path and an explanation of every sensitive permission.
43. Neglects version compatibility, forced updates, and old data. Rule: test upgrading from the previous version before uploading.
44. Includes features that trigger store rejection without explaining. Rule: isolate restricted features behind switches that disable without pulling the release.
45. Leaves privacy and account deletion as late formal documents. Rule: match every data collection and permission to the privacy text and a real deletion mechanism before submitting.
