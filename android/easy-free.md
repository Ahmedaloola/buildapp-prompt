# Android — Easy Free

Short, ready-to-use prompts using free tools, for beginners or a quick start.

> Status: Awaiting the first batch. Only Android prompts in the “Easy Free” category belong here, and each prompt must be in its own section.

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

### AndroidManifest component and permission safety — [android | easy | free]

- **Goal:** nothing exposed or over-permissioned by default.
- **Prompt:** In {project name} on Android, set `android:exported="false"` on every `Activity`, `Service`, and `BroadcastReceiver` that does not need to be opened by other apps. Request dangerous permissions at runtime only when needed, with the narrowest scope, and remove surplus permissions pulled in by SDK dependencies the app does not use.
- **Source:** Gemini batch 03.

### Google Play Data safety and account deletion link — [android | easy | free]

- **Goal:** the Play listing matches what the app and its SDKs actually collect.
- **Prompt:** Before uploading {project name} to Google Play, complete the Data safety section in Play Console accurately, covering everything the app and every embedded SDK collects and shares, matching the privacy policy exactly. If the app offers account creation, provide account deletion both inside the app and through a dedicated external web link, and keep the privacy policy on a public, active, non-geo-blocked URL, not a PDF.
- **Source:** Gemini batch 04; Google Play Console Help — https://support.google.com/googleplay/android-developer/answer/10787469?hl=en

### Edge-to-edge and WindowInsets safety — [android | easy | free]

- **Goal:** no button or content hidden under system bars or keyboard.
- **Prompt:** In {project name} on Android, respect status bar, navigation bar, and keyboard areas through `WindowInsets` (`safeDrawing` or `imePadding` in Compose, `ViewCompat.setOnApplyWindowInsetsListener` in Views). Test the main screens with gesture navigation, three-button navigation, and the keyboard open, confirming the submit button and content stay visible.
- **Source:** Gemini batch 05.

### Rotation and multi-window size support — [android | easy | free]

- **Goal:** rotating or resizing never restarts the user's flow.
- **Prompt:** In {project name} on Android, never close the app or send the user back to the start of a flow on rotation or window resize (split screen, foldables). Hold screen state in a `ViewModel`, evaluate layout with Window Size Classes, and test the main screens in portrait and landscape.
- **Source:** Gemini batch 06.

### WebP and Vector graphics to shrink the AAB — [android | easy | free]

- **Goal:** smaller bundle, faster screens, less memory on budget devices.
- **Prompt:** In {project name} on Android, use Vector Drawables for icons and simple graphics, convert large raster images to compressed WebP at suitable densities, and keep the AAB small so screens load fast and memory stays light on low-end devices.
- **Source:** Gemini batch 07.

### FLAG_SECURE on sensitive Android screens — [android | easy | free]

- **Goal:** passwords, recovery codes, and financial data cannot be screenshotted or recorded.
- **Prompt:** On {project name} Android activities or screens showing passwords, recovery codes, or sensitive financial data, enable `WindowManager.LayoutParams.FLAG_SECURE` to block screenshots, screen recording, and content appearing in the Recents screen.
- **Source:** Gemini batch 08.

### Predictive Back and draft protection on Android — [android | easy | free]

- **Goal:** pressing back in multi-step forms never silently discards unsaved work.
- **Prompt:** In {project name} Android form and multi-step screens, use `OnBackPressedDispatcher` (or `BackHandler` in Compose) to catch the back press and offer draft saving or cancel confirmation when unsaved edits exist, respecting predictive back behavior on recent versions.
- **Source:** Gemini batch 09.

### Background work with WorkManager — [android | easy | free]

- **Goal:** deferred work that survives without draining battery or being killed.
- **Prompt:** In {project name} on Android, use `WorkManager` for deferred or guaranteed work (sync, postponed uploads, cache cleanup) instead of long background threads or continuous services that drain battery and get killed by the system.
- Batch 16 update: set network, battery, and charging constraints, and handle rescheduling after device reboot or app update. Verify by force-stopping the process, restarting, and confirming remaining work completes.
- **Source:** Gemini batches 10 and 16.

### Immutable PendingIntent by default on Android — [android | easy | free]

- **Goal:** external apps cannot mutate your intents or borrow your permissions.
- **Prompt:** When creating a `PendingIntent` for notifications, widgets, or alarms in {project name} on Android, always use `PendingIntent.FLAG_IMMUTABLE` unless the system explicitly requires mutability, so external apps cannot alter the intent destination or data and abuse your app's permissions.
- **Source:** Gemini batch 11.

### Separate Android build flavors — [android | easy | free] [B-D]

- **Goal:** test and production builds coexist on one device without mixing data or keys.
- **Prompt:** Define three build flavors, `dev`, `staging`, and `prod`, for {project name} on Android using `productFlavors` and `applicationIdSuffix` values such as `.dev` and `.staging`, with separate API keys per flavor. Verify by installing the `staging` and `prod` builds together on the same device and confirming they run independently with no data overlap.
- **Source:** Gemini batch 12.

### In-app rating prompt with the Google Play In-App Reviews API — [android | easy | free] [C-D]

- **Goal:** the native rating card appears only at a genuine moment of satisfaction.
- **Prompt:** Launch the native rating card in {project name} on Android with `ReviewManager` and `launchReviewFlow` after the user reaches a genuine moment of satisfaction, with no pre-screening opinion questions and no restyling or programmatic dismissal of the card, respecting the store's display quota `[verify live at build time]`. Verify by testing the flow on the Internal Testing track and confirming the app resumes smoothly after the card.
- **Source:** Gemini batch 13; Android Developers — https://developer.android.com/guide/playcore/in-app-review

### Sensitive data flagged when copied to the Android clipboard — [android | easy | free] [B-D]

- **Goal:** copied tokens never show in the visual clipboard preview.
- **Prompt:** Flag any verification code, password, or key the user copies from {project name} on Android with `ClipDescription.EXTRA_IS_SENSITIVE` to hide its content from the system clipboard preview. Verify by copying a key from the app and confirming the content appears hidden in the system preview window.
- **Source:** Gemini batch 15.
