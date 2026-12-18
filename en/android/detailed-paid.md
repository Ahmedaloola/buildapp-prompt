# Android — مفصّل مدفوع (Detailed Paid)

برومبتات مفصّلة خطوة خطوة بأدوات أو خدمات مدفوعة.

> الحالة: بانتظار أول دفعة. لا يُلصق هنا إلا ما يخص Android بنوع «مفصّل مدفوع» فقط، وكل برومبت في قسمه المستقل.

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

### Staged rollout and crash monitoring on Google Play — [android | detailed | paid]

- **Goal:** a bad release reaches few users and stops fast.
- **Prompt:** When publishing a major {project name} update on Google Play, never roll out to 100% at once. Start at 5%–10%, watch crash-free rate and ANR in Play Console and Firebase/Sentry for 24–48 hours, then expand to 25%, 50%, and 100%. Be ready to halt the rollout immediately if crashes rise.
- **Source:** Gemini batch 05.

### Baseline Profiles, cold start, and ANR monitoring — [android | detailed | paid]

- **Goal:** fast first launch and no frozen-app reports after rollout.
- **Prompt:** To improve first-run experience in {project name} on Android, set a cold-start time budget and add Baseline Profiles for critical paths (home screen, sign-in, main list) to cut frame jank and ANR rates before widening the staged rollout on Google Play.
- **Source:** Gemini batch 07.

### Play App Signing and upload key protection in CI — [android | detailed | paid]

- **Goal:** the final signing key stays with the store and the upload key never leaks.
- **Prompt:** Enable Play App Signing in Google Play Console for {project name} so the store holds the final signing key, and store the upload key and its passwords only inside encrypted CI secrets, never committed to Git or shared in chats or email.
- **Source:** Gemini batch 08.

### Google Play pre-launch report review — [android | detailed | paid]

- **Goal:** crashes, accessibility, performance, and security warnings caught on real devices before production.
- **Prompt:** When uploading an internal test build of {project name} to Google Play Console, review the automated pre-launch report for crashes, accessibility issues, performance problems, and security warnings across real devices before promoting to the production track.
- **Source:** Gemini batch 10.
