# Android — Detailed Free

Detailed step-by-step prompts using free tools.

> Status: Awaiting the first batch. Only Android prompts in the “Detailed Free” category belong here, and each prompt must be in its own section.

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

### Verified Android App Links — [android | detailed | free]

- **Goal:** deep links that open the app, verified by Android.
- **Prompt:** For verified deep links in {project name} on Android, add `android:autoVerify="true"` to the `<intent-filter>` for each target domain, and host `assetlinks.json` at `https://{domain}/.well-known/assetlinks.json` returning a direct `HTTP 200` with `application/json` and no redirects (301/302). Use the SHA-256 fingerprint of the Play App Signing certificate from Google Play Console, not the local debug certificate, then verify with `adb shell pm get-app-links`.
- **Source:** Gemini batch 03; Android Developers — https://developer.android.com/training/app-links/verify-applinks

### Android data extraction and backup rules — [android | detailed | free]

- **Goal:** tokens and session data never ride into cloud backup or device transfer.
- **Prompt:** In {project name} for Android 12 and above (API 31+), declare backup and device-transfer rules explicitly in an XML file linked by `android:dataExtractionRules` in `AndroidManifest.xml`, plus `android:fullBackupContent` for older versions. Exclude token files, sensitive databases, and session `SharedPreferences` from cloud backup automatically, or disable backup for apps that do not need it.
- **Source:** Gemini batch 04; Android Developers — https://developer.android.com/identity/data/autobackup

### R8 code shrinking and obfuscation in release builds — [android | detailed | free]

- **Goal:** smaller, faster release packages with obfuscated code.
- **Prompt:** In the `release` build of {project name} on Android, enable `isMinifyEnabled = true` and `isShrinkResources = true` with `proguard-android-optimize.txt` to remove unused code and resources, obfuscate class and method names, and speed up startup. Write narrow `keep` rules only for models relying on reflection or serialization, and upload `mapping.txt` to Play Console to de-obfuscate crash reports.
- **Source:** Gemini batch 05; Android Developers — https://developer.android.com/topic/performance/app-optimization/enable-app-optimization

### Network security config and no cleartext traffic — [android | detailed | free]

- **Goal:** no unencrypted connection or user certificate slips into release.
- **Prompt:** In {project name} on Android, create `res/xml/network_security_config.xml` and link it in `AndroidManifest.xml` through `android:networkSecurityConfig`. Set `cleartextTrafficPermitted="false"` in `<base-config>` to block any plain HTTP connection in production, and confine user-added debug certificates (`<certificates src="user" />`) to `<debug-overrides>` only so they never leak into the release build.
- **Source:** Gemini batch 06; Android Developers — https://developer.android.com/privacy-and-security/security-config

### Biometric authentication with BiometricPrompt — [android | detailed | free]

- **Goal:** real system biometrics guarding real keys, no fake lock screens.
- **Prompt:** For fingerprint or face unlock in {project name} on Android, use the official `androidx.biometric` library (`BiometricPrompt`) and never draw a fake verification screen. Check capability first with `BiometricManager.canAuthenticate(...)`, bind sensitive actions to a `CryptoObject` that unlocks a key inside `AndroidKeyStore`, and provide a clear password fallback when biometrics are absent or fail.
- **Source:** Gemini batch 07; Android Developers — https://developer.android.com/identity/sign-in/biometric-auth

### Foreground service types on Android 14+ — [android | detailed | free]

- **Goal:** foreground services declare their exact type and matching permission, avoiding crashes and Play rejection.
- **Prompt:** If {project name} uses foreground services for uploads, location tracking, or audio, declare the exact `foregroundServiceType` and its matching permission in `AndroidManifest.xml` and when calling `startForeground()`. Otherwise the system throws `SecurityException` or `MissingForegroundServiceTypeException`. Avoid system-reserved types or types that do not match the app's function.
- **Source:** Gemini batch 09; Android Developers — https://developer.android.com/develop/background-work/services/fgs/service-types

### Passkeys with Credential Manager on Android — [android | detailed | free]

- **Goal:** phishing-resistant sign-in through the official system flow.
- **Prompt:** For passkey sign-in in {project name} on Android, use `CredentialManager` (`createCredential`) instead of building a custom password-only flow. Use a random user ID (16 bytes) containing no email or personal name, and verify on the server that the key origin matches the official allowlist built from the app signing certificate `SHA-256` fingerprint.
- **Source:** Gemini batch 10; Android Developers — https://developer.android.com/identity/passkeys/create-passkeys

### Strict validation of external Intent data on Android — [android | detailed | free]

- **Goal:** exported components treat every incoming value as untrusted.
- **Prompt:** In any `Activity`, `Service`, or `Receiver` in {project name} that is openable from outside the app (`exported="true"`), treat all values in `intent.extras` and `intent.data` as untrusted input: verify presence, type, length, and range, and never perform internal redirection using an `Intent` passed from an external party.
- **Source:** Gemini batch 11.

### Release track automation with the Google Play Developer API — [android | detailed | free] [B-D]

- **Goal:** bundles are uploaded and promoted between tracks automatically from CI, not by hand in Play Console.
- **Prompt:** Upload AAB bundles, create release drafts, and promote them through `internal`, then `alpha`/`beta`, then `production` for {project name} using the Google Play Developer API transactional Edits flow: `upload`, then `tracks:update`, then `commit`, with a least-privilege service account kept in CI secrets. Verify by uploading a draft build to the internal track automatically and confirming it appears in Play Console.
- **Source:** Gemini batch 12; Google Play Developer API — https://developers.google.com/android-publisher/tracks

### Automated Android Vitals pulls through the Reporting API — [android | detailed | free] [C-D]

- **Goal:** every release's quality is compared with fixed numbers, not impressions.
- **Prompt:** Run a scheduled maintenance job for {project name} on Android that pulls quality metrics (wake-ups, wake-locks, recurring errors, and background usage) through the Google Play Developer Reporting API while respecting its query limits `[verify live at build time]`. Verify by running the job periodically and saving a comparable summary for each version code.
- **Source:** Gemini batch 12.

### Tested local database migrations with no destructive fallback on Android — [android | detailed | free] [B-D]

- **Goal:** an app update never wipes user data when the schema changes.
- **Prompt:** Upgrade Room/SQLite tables in {project name} with explicit `Migration` objects, remove any `fallbackToDestructiveMigration` call from production builds, and add an automated test that starts from the previous schema and ends on the new one. Verify with `MigrationTestHelper` passing in CI and user records surviving an app update intact.
- **Source:** Gemini batch 12.

### Fast local search with Android AppSearch — [android | detailed | free] [C-D]

- **Goal:** instant offline search isolated per account on the same device.
- **Prompt:** Implement instant offline search in {project name} on Android with `AppSearch` using a clear document schema, each account's data separated in its own `namespace`, and a TTL for temporary data. Verify by switching accounts on the same device and confirming the first account's documents never appear in the second account's results.
- **Source:** Gemini batch 14; Android Developers — https://developer.android.com/develop/ui/views/search/appsearch

### Safe Android quick actions and direct share — [android | detailed | free] [C-D]

- **Goal:** fast system shortcuts without permission bypass or data leaks.
- **Prompt:** Add quick actions, direct share, and system-state integration to {project name} on Android where needed, isolating permissions, protecting data across activity transitions, and strictly validating any external invocation. Verify by testing intents and permission boundaries from an external app [live check at build time].
- **Source:** Gemini batch 16; Android Developers — https://developer.android.com/develop/ui/views/launch/shortcuts

### Android memory and graphics pressure without leaks — [android | detailed | free] [B-D]

- **Goal:** viewport-sized images and resources, released promptly in the background.
- **Prompt:** Manage memory and graphics pressure in {project name} on Android by recycling resources, sizing images to the viewport, and releasing them when moving to the background. Verify by watching for reference leaks after screen rotation and task switching [live check at build time].
- **Source:** Gemini batch 16; Android Developers — https://developer.android.com/topic/performance/memory
