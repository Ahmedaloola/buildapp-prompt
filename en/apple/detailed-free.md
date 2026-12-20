# Apple — iOS / iPadOS / macOS — Detailed Free

Detailed step-by-step prompts using free tools.

> Status: Awaiting the first batch. Only Apple — iOS / iPadOS / macOS prompts in the “Detailed Free” category belong here, and each prompt must be in its own section.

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

### Local file protection and iCloud backup exclusion — [apple | detailed | free]

- **Goal:** sensitive local data stays encrypted on device and out of cloud backup.
- **Prompt:** In {project name} on iOS, apply the right protection class (`FileProtectionType.complete` or `completeUnlessOpen`) to any local file holding user data or sensitive cache. Exclude temporary files and sensitive databases from cloud backup with `isExcludedFromBackup = true` so they are not copied off the device without need.
- **Source:** Gemini batch 04.

### App Store review account and review notes — [apple | detailed | free]

- **Goal:** Apple review passes without back-and-forth rejection.
- **Prompt:** Before submitting {project name} for Apple review, prepare an active demo account filled with realistic data, plus a backup if the app allows account deletion. In App Review Information, write the exact path for sign-in and account deletion and any fixed review-environment OTP. Confirm every button and link in the submitted build works, with no coming-soon screens or broken links.
- **Source:** Gemini batch 05.

### App Tracking Transparency in iOS — [apple | detailed | free]

- **Goal:** tracking consent asked correctly, with every state handled.
- **Prompt:** If {project name} collects data and shares it with other companies to track the user across apps or websites, call `ATTrackingManager.requestTrackingAuthorization` only after the app becomes active and after a clear pre-prompt screen, with an explicit direct string in `NSUserTrackingUsageDescription` in `Info.plist`. Handle the four states (`notDetermined`, `denied`, `restricted`, `authorized`) separately and re-check the status every session.
- **Source:** Gemini batch 06; Apple Developer — https://developer.apple.com/documentation/apptrackingtransparency

### Third-party package audit before archiving — [apple | detailed | free]

- **Goal:** no SDK surprises at App Store review.
- **Prompt:** Before uploading any {project name} release to App Store Connect, audit every third-party library (Swift Packages / CocoaPods) for the required `PrivacyInfo.xcprivacy` privacy manifests and Apple-required signatures, and remove any unused analytics or ads SDK because it adds privacy obligations and can cause review rejection.
- **Source:** Gemini batch 07.

### Safe APNs device token management on iOS — [apple | detailed | free]

- **Goal:** push notifications only ever reach the account currently signed in on the device.
- **Prompt:** In {project name} on iOS, bind the device push token (`deviceToken`) to an account only after server-verified sign-in, and delete that binding immediately on sign-out or account deletion so a previous user's notifications never reach a new user on the same device. This complements the push notification hygiene rule.
- **Source:** Gemini batch 08.

### Associated Domains and the app-site association file — [apple | detailed | free]

- **Goal:** Universal Links and Web Credentials bind the iOS app to its web domain correctly.
- **Prompt:** When linking {project name} on iOS to a web domain, match the `<Application Identifier Prefix>.<Bundle Identifier>` format inside `apple-app-site-association` with the Associated Domains Entitlement in Xcode. Host the file at `https://{domain}/.well-known/apple-app-site-association` with a valid certificate and no redirects. Note Apple fetches it within 24 hours and devices refresh it roughly weekly.
- **Source:** Gemini batch 09; Apple Developer — https://developer.apple.com/documentation/xcode/supporting-associated-domains

### Least-privilege Entitlements in Xcode — [apple | detailed | free]

- **Goal:** no unused capability widens the attack surface or stalls review.
- **Prompt:** Before archiving {project name} for the App Store, review the `.entitlements` file and remove every unused capability (such as iCloud, Push, Keychain Sharing, or Background Modes); each enabled capability expands the attack surface and can complicate store review for no benefit.
- **Source:** Gemini batch 10.

### Native encryption with CryptoKit and Secure Enclave — [apple | detailed | free]

- **Goal:** signing, hashing, and encryption through Apple's official framework, private keys never leaving secure hardware.
- **Prompt:** When {project name} on Apple platforms needs a digital signature, hashing, or data encryption, use the official `CryptoKit` framework (`SHA256`, `HMAC`, `AES.GCM`, `ChaChaPoly`) instead of unverified third-party libraries. For highly sensitive private signing keys, create them inside the `SecureEnclave` so the private key never leaves the secure hardware.
- **Source:** Gemini batch 11; Apple Developer — https://developer.apple.com/documentation/cryptokit

### Release management automation with the App Store Connect API — [apple | detailed | free] [B-I]

- **Goal:** release metadata and screenshots are managed automatically from CI instead of by hand every time.
- **Prompt:** Manage metadata, versions, and screenshots for {project name} through the App Store Connect API with signed JWT keys scoped to the least role required, store the private key only in CI secrets, and respect rate limits `[verify live at build time]`. Verify by reading or updating a draft test release from CI with the key never appearing in logs or the repository.
- **Source:** Gemini batch 12; Apple Developer — https://developer.apple.com/documentation/appstoreconnectapi

### Energy and performance monitoring through App Store Connect diagnostics — [apple | detailed | free] [C-I]

- **Goal:** an energy or launch-time regression in a new release is caught before scaling up.
- **Prompt:** Periodically track power, performance, and diagnostic metrics for published {project name} builds on iOS through Power and Performance Metrics in App Store Connect or its API, and compare every new release with the previous one before expanding marketing. Verify by exporting the current release report and matching energy use and launch time against the previous version.
- **Source:** Gemini batch 12.

### Privacy-preserving ad attribution with AdAttributionKit — [apple | detailed | free] [C-I]

- **Goal:** aggregated, signature-verified ad conversions without personal identifiers.
- **Prompt:** Support aggregated ad conversion measurement in {project name} on iOS with the `AdAttributionKit` framework, configuring `AdAttributionKitConfigurations` attribution windows and cooldown periods and verifying `postbacks` signatures on the server. Verify by testing attribution in Developer Mode and receiving a valid, signature-verified postback.
- **Source:** Gemini batch 13; Apple Developer — https://developer.apple.com/documentation/adattributionkit

### Private data sync with CloudKit on iOS — [apple | detailed | free] [B-I]

- **Goal:** the user's private data syncs across their devices and degrades with a clear message, not a crash.
- **Prompt:** Sync the user's private data across their devices in {project name} with `CloudKit` using `privateCloudDatabase` and `CKSyncEngine`, checking `accountStatus` before starting and handling `CKErrorRetryAfterKey` and `CKErrorUserDidResetEncryptedDataKey`. Verify on a device not signed in to iCloud and confirm a clear message appears instead of a crash.
- Batch 16 update: resolve simultaneous edits from two devices with explicit version-based conflict handling, and resume partial transfers after interruption without exposing sign-in tokens in logs. Verify by editing the same item on two devices and interrupting then resuming a transfer.
- **Source:** Gemini batches 14 and 16; Apple Developer — https://developer.apple.com/documentation/cloudkit

### Local content indexing with Core Spotlight on iOS — [apple | detailed | free] [C-I]

- **Goal:** user items appear in system search and vanish the moment they are deleted.
- **Prompt:** Surface user items in system search for {project name} with `Core Spotlight` using a custom encrypted index `CSSearchableIndex(name:protectionClass:.complete)` instead of the default index, removing each item from the index as soon as it is deleted in the app. Verify by deleting an item, searching for it in Spotlight, and confirming it is gone.
- **Source:** Gemini batch 14; Apple Developer — https://developer.apple.com/documentation/corespotlight

### Apple background tasks within energy and thermal budgets — [apple | detailed | free] [B-I]

- **Goal:** reliable background updates without battery drain or abrupt cancellation.
- **Prompt:** Manage the background task lifecycle in {project name} on iOS/macOS within energy and thermal budgets, deferring heavy work to charging or idle states and handling system cancellation under pressure. Verify by monitoring energy use and cancellation behavior under system pressure [live check at build time].
- **Source:** Gemini batch 16; Apple Developer — https://developer.apple.com/documentation/backgroundtasks

### Native Apple integration: Live Activities, Widgets, and App Intents — [apple | detailed | free] [B-I]

- **Goal:** live state and system shortcuts without leaking sessions or tokens.
- **Prompt:** Integrate suitable native Apple features into {project name}, such as Live Activities, interactive Widgets, and Siri/App Intents, with secure state sync and no sign-in tokens exposed in logs or widget data. Verify by updating state through the widget and shortcut while the device is locked [live check at build time].
- **Source:** Gemini batch 16; Apple Developer — https://developer.apple.com/documentation/appintents

### Apple memory pressure and Jetsam prevention — [apple | detailed | free] [B-I]

- **Goal:** low-copy media and memory paths that never get the process killed.
- **Prompt:** Design low-copy media and memory pipelines in {project name} on Apple platforms to cut peak memory, releasing resources on memory warnings before a Jetsam termination. Verify by tracing peak memory and release behavior on warnings [live check at build time].
- **Source:** Gemini batch 16; Apple Developer — https://developer.apple.com/documentation/xcode/reducing-your-app-s-memory-use
