# Publishing — publishing

> Required classification: every unit here must be tagged in its title as [platform | level easy/detailed | free or paid], with no exceptions.
Publishing on the web or the Apple and Android stores, and following up afterward.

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

## Store-readiness pack by country — [apple/android | detailed | free]

Before the final build, assemble a store-readiness pack for the user's country: publishing requirements, beta-testing tracks, and privacy-policy requirements for App Store and Google Play (including Expo routes where used), taken from official documentation only. If direct research is not possible, the research-prompt protocol in the deep-platform-audit skill applies. Source: Gemini, batch 02.

## Real in-app account deletion — [shared | easy | free]

If {project name} offers account creation, add a clear account-deletion option in settings. It must actually delete the account record and its linked personal data, not merely deactivate it, explain what gets deleted and what must legally be kept (such as tax invoices), and handle active subscriptions. Never force the user to contact support to finish deletion. Source: Gemini batch 03; Apple App Store Review Guidelines 5.1.1(v) — https://developer.apple.com/help/app-review/guideline-reference/5-1-1-account-deletion/

## User data export and service shutdown plan — [shared | detailed | paid]

Provide in {project name} a path for users to export their personal data and records in a standard readable format (JSON or CSV) after step-up identity verification, so they can keep a copy before deleting the account or if a feature or the service shuts down later. Source: Gemini batch 07.

## Grace period and ownership transfer for shared content — [shared | detailed | free]

Where {project name} has team data, shared projects, or subscriptions, design a clear grace-period policy before final deletion of departed members or deleted files, with ownership transfer to another team admin so group data never breaks when one personal account is deleted. This complements the real account deletion rule above. Source: Gemini batch 08.

## Fast rollback playbook — [shared | detailed | paid]

For every production release of {project name}, keep the previous version ready for instant restore with step-by-step rollback instructions executable within minutes during a critical failure: revert the code, disable the feature flag, and confirm the database stays compatible with the previous version without losing new data. Source: Gemini batch 09.

## Service status page independent of the main server — [shared | easy | paid] [C-L]

Publish an external status page for {project name} with an independent provider (plans and pricing `[verify live at build time]`) for outages, scheduled maintenance, and return times. Verify by opening the page from an outside network and confirming it keeps working even while the main app domain is down. Source: Gemini batch 12.

## Operations readiness checklist before public launch — [shared | easy | free] [B-L]

Before switching {project name} to public production, complete a written checklist in the repository covering production secrets separated from test ones, HTTPS certificates enabled, test accounts not meant for review removed, and a named follow-up owner with a contact path. Verify by actually checking off every item in the release file before pressing publish. Source: Gemini batch 12.

## Quarterly maintenance schedule — [shared | detailed | free] [B-L]

Run a written quarterly maintenance routine for {project name} in which the team removes departed members' access from the repository, hosting, and stores, deletes abandoned keys, branches, and temporary copies, and reviews unused cloud services for cancellation. Verify by recording the date of the last review, its outcome, and the closed action list in a maintenance log inside the repository. Source: Gemini batch 12.

## Clean measurement event dictionary with no personal data — [shared | easy | free] [B-L]

Document every analytics event in {project name} in one naming table using `object_action` such as `signup_completed`, and never pass email, phone number, name, or free user text inside event properties. Verify by reviewing the central tracking function and adding a check that rejects sensitive keys before any event is sent. Source: Gemini batch 13.

## Weekly and monthly cohort retention measured from the database — [shared | detailed | free] [C-L]

Run a read-only analytical SQL query in the {project name} database using signup date and the real activity table to compute each user cohort's return rate in week one and month one, without third-party cookies. Verify by matching query results against a sample of known accounts in staging. Source: Gemini batch 13.

## Welcome and win-back messages through a paid email/CRM platform — [shared | easy | paid] [B-L]

Automate welcome and finish-signup reminder messages for {project name} users with a paid email/CRM service (pricing by subscriber count `[verify live at build time]`), with a clear instant unsubscribe link in every message and sending stopped immediately on unsubscribe. Verify by sending a test message, clicking the unsubscribe link, and confirming later messages stop. Source: Gemini batch 13.

## Short in-app satisfaction micro-survey — [shared | detailed | paid] [C-L]

Collect user opinion on a specific feature in {project name} with a paid survey tool (plans `[verify live at build time]`) shown only once after a core task is completed, with an instant close button and a frequency cap that prevents annoyance. Verify by closing the survey on a test device and confirming it does not reappear for the same user within the set period. Source: Gemini batch 13.
