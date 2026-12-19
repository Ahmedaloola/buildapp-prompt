# Apple — iOS / iPadOS / macOS — سهل مدفوع (Easy Paid)

برومبتات قصيرة جاهزة بأدوات أو خدمات مدفوعة.

> الحالة: بانتظار أول دفعة. لا يُلصق هنا إلا ما يخص Apple — iOS / iPadOS / macOS بنوع «سهل مدفوع» فقط، وكل برومبت في قسمه المستقل.

## قالب إضافة برومبت

انسخ هذا القالب لكل برومبت جديد، ولا تكدّس البرومبتات تحت بعضها بدون أقسام:

### [TEXT_HERE: اسم البرومبت]

- **التصنيف الإلزامي:** منصة | مستوى (easy/detailed) | نوع (free مجاني/paid مدفوع)
- **الهدف:** [TEXT_HERE]
- **متى يُستخدم:** [TEXT_HERE]
- **الأدوات المطلوبة:** [TEXT_HERE]
- **المتغيرات:** [TEXT_HERE]

**البرومبت:**

```text
[TEXT_HERE]
```

- **ملاحظات:** [TEXT_HERE]
- **المصدر / المساهم:** [TEXT_HERE]

## البرومبتات


### Cloud build and archive automation with Xcode Cloud — [apple | easy | paid] [B-I]

- **Goal:** one consistent cloud build, test, and archive path that does not depend on a single developer's machine.
- **Prompt:** Connect the private {project name} repository to Xcode Cloud to build, test, and archive the app in the cloud on every change to the main branch, and require a successful build before merging (build-hour quota and pricing `[verify live at build time]`). Verify by opening a pull request and confirming the cloud build starts automatically and blocks the merge when it fails.
- **Source:** Gemini batch 12; Apple Developer — https://developer.apple.com/documentation/xcode/xcode-cloud

### Team governance of distribution certificates and provisioning profiles — [apple | easy | paid] [A-I]

- **Goal:** signing belongs to the team, not a person, so one departure never blocks releases.
- **Prompt:** Manage distribution certificates and provisioning profiles for {project name} with automatic signing or an encrypted team vault, tied to the organization account rather than an individual developer account. Verify that a clean CI build machine can archive and sign without depending on local files on one person's computer.
- **Source:** Gemini batch 12.

### Paid campaign return measurement on the App Store — [apple | easy | paid] [B-I]

- **Goal:** every campaign is judged by its aggregated conversions against its spend.
- **Prompt:** Connect paid acquisition campaigns for {project name} on iOS to a paid attribution tool or ad platform (cost and limits `[verify live at build time]`) that relies on aggregated signals without collecting unauthorized personal identifiers. Verify that each campaign's aggregated installs and conversions reconcile with its actual spend in the measurement dashboard.
- **Source:** Gemini batch 13.
