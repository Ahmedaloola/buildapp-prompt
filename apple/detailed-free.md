# Apple — iOS / iPadOS / macOS — مفصّل مجاني (Detailed Free)

برومبتات مفصّلة خطوة خطوة بأدوات مجانية.

> الحالة: بانتظار أول دفعة. لا يُلصق هنا إلا ما يخص Apple — iOS / iPadOS / macOS بنوع «مفصّل مجاني» فقط، وكل برومبت في قسمه المستقل.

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

### Local file protection and iCloud backup exclusion — [apple | detailed | free]

- **Goal:** sensitive local data stays encrypted on device and out of cloud backup.
- **Prompt:** In {project name} on iOS, apply the right protection class (`FileProtectionType.complete` or `completeUnlessOpen`) to any local file holding user data or sensitive cache. Exclude temporary files and sensitive databases from cloud backup with `isExcludedFromBackup = true` so they are not copied off the device without need.
- **Source:** Gemini batch 04.

### App Store review account and review notes — [apple | detailed | free]

- **Goal:** Apple review passes without back-and-forth rejection.
- **Prompt:** Before submitting {project name} for Apple review, prepare an active demo account filled with realistic data, plus a backup if the app allows account deletion. In App Review Information, write the exact path for sign-in and account deletion and any fixed review-environment OTP. Confirm every button and link in the submitted build works, with no coming-soon screens or broken links.
- **Source:** Gemini batch 05.
