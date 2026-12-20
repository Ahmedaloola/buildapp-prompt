# Android — Detailed Paid

Detailed step-by-step prompts using paid tools or services.

> Status: Awaiting the first batch. Only Android prompts in the “Detailed Paid” category belong here, and each prompt must be in its own section.

## Template for adding a prompt

Copy this template for each new prompt, and do not stack prompts one after another without sections:

### [TEXT_HERE: prompt name]

- **Required classification:** platform | level (easy/detailed) | type (free/paid)
- **Goal:** [TEXT_HERE]
- **When to use it:** [TEXT_HERE]
- **Required tools:** [TEXT_HERE]
- **Variables:** [TEXT_HERE]

**Prompt:**

```text
[TEXT_HERE]
```

- **Notes:** [TEXT_HERE]
- **Source / contributor:** [TEXT_HERE]

## Prompts

### Staged rollout and crash monitoring on Google Play — [android | detailed | paid]

- **Goal:** a bad release reaches few users and stops fast.
- **Prompt:** When publishing a major {project name} update on Google Play, never roll out to 100% at once. Start at 5%–10%, watch crash-free rate and ANR in Play Console and Firebase/Sentry for 24–48 hours, then expand to 25%, 50%, and 100%. Be ready to halt the rollout immediately if crashes rise.
- **Source:** Gemini batch 05.

### Baseline Profiles, cold start, and ANR monitoring — [android | detailed | paid]

- **Goal:** fast first launch and no frozen-app reports after rollout.
- **Prompt:** To improve first-run experience in {project name} on Android, set a cold-start time budget and add Baseline Profiles for critical paths (home screen, sign-in, main list) to cut frame jank and ANR rates before widening the staged rollout on Google Play.
- Batch 16 update: separate critical initialization from deferred initialization and reduce heavy layout inflation at startup. Verify by measuring time to first frame and responsiveness after cold and warm starts.
- **Source:** Gemini batches 07 and 16.

### Play App Signing and upload key protection in CI — [android | detailed | paid]

- **Goal:** the final signing key stays with the store and the upload key never leaks.
- **Prompt:** Enable Play App Signing in Google Play Console for {project name} so the store holds the final signing key, and store the upload key and its passwords only inside encrypted CI secrets, never committed to Git or shared in chats or email.
- **Source:** Gemini batch 08.

### Google Play pre-launch report review — [android | detailed | paid]

- **Goal:** crashes, accessibility, performance, and security warnings caught on real devices before production.
- **Prompt:** When uploading an internal test build of {project name} to Google Play Console, review the automated pre-launch report for crashes, accessibility issues, performance problems, and security warnings across real devices before promoting to the production track.
- **Source:** Gemini batch 10.

### Live data sync with consumption discipline on Android — [android | detailed | paid] [B-D]

- **Goal:** realtime state without a constant background stream draining battery and data.
- **Prompt:** Sync realtime state in {project name} on Android with a paid managed realtime/sync service (plans and limits `[verify live at build time]`), closing subscriptions when the app moves to the background in `onStop` and sending diffs only instead of whole objects. Verify by watching network connections when the app is minimized and confirming the stream stops and resumes smoothly on return.
- **Source:** Gemini batch 14.

### Large file uploads with resume through managed cloud storage — [android | detailed | paid] [B-D]

- **Goal:** a dropped connection never restarts a large upload from zero.
- **Prompt:** Upload large video or documents from {project name} on Android to a paid cloud storage service (storage and transfer cost `[verify live at build time]`) through temporary signed upload URLs and a resumable upload protocol. Verify by cutting the connection mid-upload, restoring it, and confirming the upload resumes instead of restarting.
- **Source:** Gemini batch 14.
