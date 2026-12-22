# App-Building Skills Catalog [shared | detailed | free] [B-K]

Every Skill is a rule forcing the AI to build with quality in its field while building Android, Apple, or Web. The AI reads the Skill before working in its field and verifies with its condition before saying done. Existing ones are standalone files linked from the index; the rest are binding rules here until they become standalone files.

## Design and interface

- **ui-ux-core:** consistent spacing, contrast, and corners; loading, empty, data, and error states for every screen; touch targets at least 44x44. Verify: main screens show all four states without layout breakage.
- **responsive-platforms:** navigation and layout adapt across Android, Apple, and Web. Verify: no clipping or overlap from 360px to 1440px.
- **theme-and-tokens:** central colors and fonts, dark and light, instant switching. Verify: zero random colors or sizes outside tokens.
- **micro-interactions:** touch responses and short transitions respecting reduced motion. Verify: motion reduces automatically when reduction is on.
- **accessibility-a11y:** exists in accessibility-audit.md.
- **onboarding-ux:** short first run, skip button, tour when needed, deletable demo data. Verify: reaching the main screen in at most 3 taps.

## Language and writing

- **arabic-humanizer, english-humanizer, i18n-rtl-parity:** exist in localization-rtl.md, with matching translation keys and instant direction switching without losing state.

## Data and SQL

- **database-schema-design:** exists in database-design-performance.md.
- **sql-and-queries-guard:** parameterized queries preventing injection, named columns instead of fetching everything, pagination. Verify: zero queries built by string-merging user input.
- **migrations-and-rollback:** every schema change a numbered migration with safe rollback and existing-data testing. Verify: apply and reverse on a test environment without losing columns.
- **offline-sync-conflict:** timestamps, versions, an operation queue, and explicit multi-device conflict resolution. Verify: no local edit silently dropped.
- **backup-and-restore:** backup schedule, readable export, periodic restore testing. Verify: a documented, tested restore path.

## Security and privacy

- **auth-and-session-guard:** secure token storage, session expiry, password recovery, account deletion. Verify: no passwords or tokens in unencrypted storage.
- **pin-and-biometric-lock:** PIN or biometric lock, hidden recent-tasks screen, failed-attempt limits. Verify: content hides in the background.
- **rbac-and-rules:** permissions on server and database, not only the interface. Verify: unauthorized access refused without data leakage.
- **privacy-and-compliance:** self-service account and data deletion, image-location removal on request, privacy and terms pages. Verify: a complete deletion path from settings.

## Performance and network

- **performance-budget:** exists in web-performance-budget.md, with lazy loading and paginated lists.
- **api-resilience-retries:** timeouts, graduated retries, duplicate-request prevention on repeated taps. Verify: every request has a timeout and a clear failure state.
- **firebase-cost-guard:** fewer reads and writes through caching, bounded queries, and restricted listeners. Verify: no open realtime listeners on large collections.

## Testing and quality

- **unit-and-logic-tests and e2e-critical-flows:** exist in testing-strategy.md.
- **cross-platform-qa:** one checklist across Android, Apple, and Web for direction, fonts, and permissions. Verify: a recorded check result for every chosen platform.

## Payment and subscriptions

- **payments-and-iap:** separate store purchases from web gateways; verify receipts on the server before activation. Verify: no paid feature before server confirmation.
- **subscriptions-lifecycle:** renewal, cancellation, trial end, and purchase restore with an explicit interface. Verify: subscription state and renewal or cancellation date are exact.
- **free-tier-architecture:** architecture running on free tiers as far as possible, with explicit estimates of limit-crossing points and their cost. Verify: a table showing when each service crosses its free limit.

## Notifications, search, maps, and media

- **push-and-local-notifications:** permission at the right moment, routing to the right screen, quiet hours. Verify: non-mandatory notifications disable instantly from settings.
- **search-and-filtering:** typing delay, search indexes, a clear no-results state. Verify: no search request per keystroke without delay or minimum length.
- **maps-and-location:** minimum location permission, manual entry on refusal, battery care. Verify: core features work when location is refused.
- **media-upload-pipeline:** image compression, format and size checks before upload, progress and failure states. Verify: over-limit files rejected with a message before upload.
- **chat-and-moderation:** reliable message updates, hideable indicators, report/block/abuse filtering. Verify: report and block buttons in every chat or comment.

## In-app AI, analytics, and support

- **in-app-ai-guardrails:** context and cost limits, no private-data leakage in requests, explicit processing and failure states. Verify: a request ceiling and a clear fallback on failure.
- **analytics-and-events:** partly exists in observability-production.md, with unified event names and no sensitive data.
- **admin-dashboard-ops:** strict-permission isolation, remote feature flags, audit log. Verify: admin identity and time for every sensitive action.
- **support-and-diagnostics:** tickets or reports, searchable FAQ, optional non-sensitive diagnostics. Verify: a report carrying platform and version with user consent.

## Publishing, maintenance, and engineering

- **store-release-android:** signing, minimum permissions, release versions, compatibility testing before upload. Verify: every unused permission removed.
- **store-release-apple:** certificates, privacy, review notes, and a test account before upload. Verify: test data ready when sign-in exists.
- **web-deploy-and-domain:** production build, security headers, HTTPS, domain linking. Verify: the site runs over HTTPS with no mixed content.
- **crash-reporting-and-hotfix:** partly exists in observability-production.md and ci-cd-release-safety.md, with a fast rollback plan.
- **secrets-and-env-hygiene:** exists in public-repo-hygiene.md.
- **code-modularity-and-docs:** small maintainable modules; documented entry points, variables, and run steps. Verify: a short run file for every chosen platform.
