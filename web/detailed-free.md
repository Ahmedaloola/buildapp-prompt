# Web — المواقع — مفصّل مجاني (Detailed Free)

برومبتات مفصّلة خطوة خطوة بأدوات مجانية.

> الحالة: بانتظار أول دفعة. لا يُلصق هنا إلا ما يخص Web — المواقع بنوع «مفصّل مجاني» فقط، وكل برومبت في قسمه المستقل.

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

### Asset caching and load performance — [web | detailed | free]

- **Goal:** instant repeat loads without stale pages or layout shift.
- **Prompt:** In {project name}, serve hashed static assets (JS/CSS) with `Cache-Control: public, max-age=31536000, immutable`, and HTML with revalidation (`no-cache` or `must-revalidate`) so updates land immediately. Fix image `width`/`height` to prevent layout shift (CLS), and defer below-the-fold images and elements with `loading="lazy"`.
- **Source:** Gemini batch 03.
