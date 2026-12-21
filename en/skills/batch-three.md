# Batch Three: Practical Implementation [shared | detailed | free] [B-K]

Four units completing the lifecycle: store exit with minimum rejection, and turning every fault into a permanent rule and objective measurement without bloat.

## 1. Store and compliance pack

- Contains: release/permissions-manifest.json linking every camera, location, notification, and storage permission to the screen actually needing it; drafts for privacy, Google Play data safety, Apple Privacy Nutrition Labels, and permission justifications; asset checklists for icons, screenshots, Web files, and test-key or fake-link checks; and a common rejection blocklist such as unused permission, missing review account, or empty screen.
- Steps: scripts/release-pack.mjs scans code and configuration and builds release/report.md, fills variable fields from APP_CONTRACT.md and the data budget, a pre-publish guard blocks exporting a pack with an unjustified permission or empty privacy link, and a separate list of what the user must do manually in the developer account such as signing, tax, and verification.
- Tells the user: "Prepared privacy, permission justifications, and a readiness list for stores and Web so rejection drops from the first attempt."
- Verify: an unused permission in code raises fail naming permission and file, and complete fields generate a pack with nothing missing.

## 2. A rule from every correction PATCH_PROPOSAL

- Contains: proposals/PATCH_PROPOSAL.md with target section, repeated mistake description, sanitized failing example, proposed rule wording, and platform scope; change classification rule-tightening, template-fix, or check-add; and a conflict log showing contradiction with an old rule.
- Steps: correcting the same mistake twice or relying on a failure bundle auto-generates a draft, a testable rule in reject X unless Y form not general prose, proposals in an isolated folder without editing the main Skill during a user session, and later merging by quick review updating the Skill version.
- Tells the user: "The fault you hit became a proposed rule; if accepted, nobody falls into it again."
- Verify: closing a session after a documented correction generates a structurally valid, secret-free file with at least one verification condition.

## 3. Real success measure with benchmark projects

- Contains: three fixed Android, Apple, and Web scenarios: local tasks or expenses with lock, a directory or catalog with data schema, notes with switchable sync; a measurement matrix of first-build success, repair cycles, tokens and five-state compliance, secret and permission checks, and bundle size; and benchmarks/results.json linking measurement to Skill version and model type with no user data.
- Steps: benchmarks/specs/ specifications with each project's smoke tests, run the benchmark on new releases or core template changes, compare against baseline and highlight any platform regression, and publish a results summary so contributors know which models need extra guidance.
- Tells the user: "We measure Skill quality on three comparison apps before and after every update; it improves in fact, not in talk."
- Verify: benchmarking two versions produces a success and attempts comparison and auto-fails if security or smoke collapses.

## 4. AI contribution gate

- Contains: mandatory acceptance rules for change size, no secrets or suspicious links, and no removing security constraints or closed permissions; an instruction-conflict check detecting contradictions and duplicates; and a mini run condition of secret check success, one seed build, and at least one smoke pass before merging.
- Steps: automated CI verification on the Skill repository at every pull request or contribution, tag AI contributions and require a PATCH_PROPOSAL or failure-bundle reference, block auto-merge touching permissions or the security scanner without explicit human review, and a corrective comment naming the exact failing item for the AI to fix in the same branch.
- Tells the user: "Any edit the AI proposes passes an automated security gate before the public version so it never breaks the project."
- Verify: a contribution with a contradictory rule or deleted secret check fails with a clear report, and a conforming one passes and is documented.
