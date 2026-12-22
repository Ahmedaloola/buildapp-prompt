# Apple — iOS / iPadOS / macOS — Detailed Paid

Detailed step-by-step prompts using paid tools or services.

> Status: Awaiting the first batch. Only Apple — iOS / iPadOS / macOS prompts in the “Detailed Paid” category belong here, and each prompt must be in its own section.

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

### Sign in with Apple and token revocation — [apple | detailed | paid]

- **Goal:** App Store compliance for third-party sign-in, and real unlinking on deletion.
- **Prompt:** If {project name} on iOS offers third-party sign-in (such as Google), add Sign in with Apple per App Store guidelines. When a user deletes their account, call Apple's official token-revocation endpoint from your server to end the link for real; deleting the local record alone is not enough.
- **Source:** Gemini batch 03.

### StoreKit 2 server-side subscription verification — [apple | detailed | paid]

- **Goal:** paid features unlock only on server-verified Apple transactions.
- **Prompt:** When selling subscriptions or in-app purchases in {project name} on iOS, never unlock paid features from a local flag on the user's device. Verify signed transactions (JWS) on the server and listen to App Store Server Notifications to sync renewal, cancellation, and refunds into the database automatically.
- **Source:** Gemini batch 04.

### iOS App Attest integrity verification — [apple | detailed | paid]

- **Goal:** sensitive requests provably come from a genuine, unmodified copy of the app.
- **Prompt:** For sensitive requests in {project name} on iOS, enable `DCAppAttestService` to prove the request comes from an original unmodified app build. Check `service.isSupported` first, use a unique random server challenge of at least 16 bytes, verify the `attestation` object on the server not in the app, keep Sandbox and production fully separate, and respect gradual rollout of `attestKey` requests.
- **Source:** Gemini batch 08; Apple Developer — https://developer.apple.com/documentation/devicecheck/establishing-your-app-s-integrity

### TestFlight gate before public launch — [apple | detailed | paid]

- **Goal:** critical paths proven on real devices before the public sees a major update.
- **Prompt:** In {project name} on iOS, never ship a major update straight to the public. Distribute it first through TestFlight (internal testers, then external if needed), enable crash report collection from Xcode Organizer, and verify critical paths (sign-in, purchase, payment, deletion) on real devices across iOS versions before launch.
- **Source:** Gemini batch 10.

### Encryption compliance declaration in Xcode — [apple | detailed | paid]

- **Goal:** no export-compliance delay on every TestFlight or App Store upload.
- **Prompt:** In the `Info.plist` of {project name} on iOS, set `ITSAppUsesNonExemptEncryption` accurately according to actual encryption use (for example standard HTTPS/ATS only, or system exemptions), so TestFlight and App Store review are not delayed by encryption export questions on every upload.
- **Source:** Gemini batch 11.

### Realtime data sync through a managed cloud service on iOS — [apple | detailed | paid] [B-I]

- **Goal:** instant updates across devices with server-enforced access per record.
- **Prompt:** Implement realtime updates between {project name} on iOS and the server with a paid cloud sync service (plans and limits `[verify live at build time]`), enforcing server access rules per record and capping active subscriptions per session. Verify by editing a record on one device, seeing it update on a second, and confirming an unauthorized account is refused the same record.
- **Source:** Gemini batch 14.

### Unified cloud search with field filtering on iOS — [apple | detailed | paid] [C-I]

- **Goal:** instant typo-tolerant search with no private fields and no excess requests.
- **Prompt:** Implement instant typo-tolerant filtered search in {project name} on iOS with a paid cloud search service (pricing `[verify live at build time]`), fetching only public searchable fields and debouncing input to cut requests. Verify by typing a word quickly and observing exactly one request after typing stops, with no private fields returned.
- **Source:** Gemini batch 14.
