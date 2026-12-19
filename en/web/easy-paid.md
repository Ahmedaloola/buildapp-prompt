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
