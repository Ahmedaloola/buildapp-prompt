# Apple — iOS / iPadOS / macOS — Easy Free

Short, ready-to-use prompts using free tools, for beginners or a quick start.

> Status: Awaiting the first batch. Only Apple — iOS / iPadOS / macOS prompts in the “Easy Free” category belong here, and each prompt must be in its own section.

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

### Clear iOS permission strings — [apple | easy | free]

- **Goal:** permission prompts users understand and accept.
- **Prompt:** Before requesting any iOS permission in {project name} (camera, location, notifications, photos), write an explicit purpose string in `Info.plist` stating the direct benefit in the user's language, not generic wording. Never ask at first launch; ask at the moment the feature needs it, with a clear path if the user declines.
- **Source:** Gemini batch 03.

### Dynamic Type support on iOS — [apple | easy | free]

- **Goal:** text stays readable at every system font size.
- **Prompt:** In {project name} on Apple platforms, use semantic font styles (`Font.body`, `Font.headline`, and similar in SwiftUI) instead of fixed point sizes, and confirm text wraps or scrolls vertically when the system font is enlarged, so no important button or title gets clipped.
- **Source:** Gemini batch 05.

### Adaptive layout for iPhone and iPad — [apple | easy | free]

- **Goal:** a real iPad layout, not a stretched phone screen.
- **Prompt:** If {project name} supports iPad as well as iPhone, use adaptive layout systems (`horizontalSizeClass`/`verticalSizeClass` in SwiftUI or Auto Layout) instead of fixed sizes. Verify sheets, the keyboard, and Split View all show content fully without clipping or overlap.
- **Source:** Gemini batch 06.

### App Privacy disclosures in App Store Connect — [apple | easy | free]

- **Goal:** privacy labels that match reality exactly, no review rejection.
- **Prompt:** Before submitting {project name} to Apple review, fill the App Privacy section in App Store Connect precisely, covering every data type the app or its embedded third-party SDKs collect, whether data is linked to the user's identity, and whether it is used for tracking, matching `PrivacyInfo.xcprivacy` and the privacy policy word for word.
- **Source:** Gemini batch 07; Apple Developer — https://developer.apple.com/help/app-store-connect/manage-app-information/manage-app-privacy/

### Restore Purchases and subscription management on iOS — [apple | easy | free]

- **Goal:** subscribers can always recover and manage what they paid for.
- **Prompt:** If {project name} on iOS offers subscriptions or non-consumable purchases, add a clear Restore Purchases button in the subscription screen or settings, a direct link to Apple's subscription management page, and a clear explanation of renewal price, period, and cancellation terms before the purchase button.
- **Source:** Gemini batch 07.

### Hide sensitive screens in the iOS app switcher — [apple | easy | free]

- **Goal:** balances, personal data, and verification codes never show in the system app-switcher snapshot.
- **Prompt:** On {project name} iOS screens showing financial balances, personal data, or verification codes, show a blur layer or neutral logo when the app becomes inactive (`scenePhase == .inactive` or `.background`) so sensitive data never appears in the snapshot the system saves for the app switcher.
- **Source:** Gemini batch 08.

### Native iOS back gesture and unsaved changes — [apple | easy | free]

- **Goal:** users keep the edge-swipe back gesture and only get warned when work would be lost.
- **Prompt:** In {project name} on iOS, preserve the edge-swipe back gesture (`interactivePopGestureRecognizer`) and never disable it without cause. Ask for light confirmation only when closing a form with unsaved changes, instead of blocking exit entirely.
- **Source:** Gemini batch 09.

### Network status monitoring with NWPathMonitor — [apple | easy | free]

- **Goal:** disconnection reads as a calm state, never a cryptic technical error.
- **Prompt:** In {project name} on iOS, use `NWPathMonitor` to track connectivity changes, show a quiet status bar when offline instead of vague technical errors, retry failed requests smoothly when the network returns, and always offer a retry button.
- **Source:** Gemini batch 10.

### Reduce Motion and high contrast on iOS — [apple | easy | free]

- **Goal:** interface respects the user's motion and contrast preferences.
- **Prompt:** In {project name} on iOS, honor `accessibilityReduceMotion` by stopping decorative motion and heavy transitions in favor of a simple fade, and use semantic system colors so the interface adapts automatically to Increase Contrast and dark mode.
- **Source:** Gemini batch 11.

### Custom product pages for acquisition campaigns — [apple | easy | free] [C-I]

- **Goal:** the store page matches the ad message the user came from.
- **Prompt:** Link each ad campaign for {project name} on iOS to a Custom Product Page in App Store Connect showing screenshots and promotional text that match the ad message. Verify by opening each campaign link, confirming its custom screenshots appear, and measuring its conversion rate against the default page.
- **Source:** Gemini batch 13.

### Asking for an app rating at the right moment on iOS — [apple | easy | free] [C-I]

- **Goal:** the rating prompt follows real value, never first launch.
- **Prompt:** Show the rating prompt in {project name} with SwiftUI `RequestReviewAction` or `AppStore.requestReview(in:)` after the user completes a successful task several times, with a short delay and no direct button trigger, respecting the system display limit `[verify live at build time]`. Verify the prompt appears in the development environment and never on first launch.
- **Source:** Gemini batch 13; Apple Developer — https://developer.apple.com/documentation/storekit/requesting-app-store-reviews

### Hardened secret and token fields in iOS interfaces — [apple | easy | free] [B-I]

- **Goal:** secrets are never stored in the keyboard dictionary or shown as suggestions.
- **Prompt:** Configure password, recovery-code, and secret-key fields in {project name} on iOS with `SecureField` or `isSecureTextEntry = true` and autocorrection disabled via `autocorrectionDisabled(true)`. Verify by typing secret text and confirming it stays hidden and never appears in typing suggestions.
- **Source:** Gemini batch 15.
