# Web — المواقع — سهل مدفوع (Easy Paid)

برومبتات قصيرة جاهزة بأدوات أو خدمات مدفوعة.

> الحالة: بانتظار أول دفعة. لا يُلصق هنا إلا ما يخص Web — المواقع بنوع «سهل مدفوع» فقط، وكل برومبت في قسمه المستقل.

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


### Isolated preview environments per pull request — [web | easy | paid] [B-W]

- **Goal:** every change is reviewed on a live isolated URL before it reaches production.
- **Prompt:** Enable an automatic preview environment for every pull request in {project name} using the hosting provider's Preview feature (plan limits `[verify live at build time]`), lock it behind authentication or a password, and connect it to a staging database, never production. Verify by opening the preview URL in a private browser window and confirming it asks for sign-in and cannot reach production data.
- **Source:** Gemini batch 12.

### Conversion measurement with privacy-respecting analytics — [web | easy | paid] [B-W]

- **Goal:** clear conversion funnels without cross-site tracking cookies.
- **Prompt:** Track visits and conversion funnels in {project name} with a paid analytics tool that uses no cross-site tracking cookies (plans and limits `[verify live at build time]`) and IP anonymization enabled. Verify in the browser Network tab that no third-party tracking cookies are set and that core conversion events reach the dashboard.
- **Source:** Gemini batch 13.

### A/B tests for landing pages and call-to-action buttons — [web | easy | paid] [C-W]

- **Goal:** headline and button decisions made by numbers, not taste.
- **Prompt:** Run a comparison experiment on the headline or main call-to-action in {project name} with a paid A/B testing platform (plans `[verify live at build time]`), pinning each visitor to one variant to avoid interface flicker. Verify by visiting from two browsers and confirming each session keeps its variant and conversions are recorded accurately.
- **Source:** Gemini batch 13.
