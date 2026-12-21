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
