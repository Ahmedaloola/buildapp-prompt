# Android — سهل مجاني (Easy Free)

برومبتات قصيرة جاهزة بأدوات مجانية، للمبتدئ أو للبداية السريعة.

> الحالة: بانتظار أول دفعة. لا يُلصق هنا إلا ما يخص Android بنوع «سهل مجاني» فقط، وكل برومبت في قسمه المستقل.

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

### AndroidManifest component and permission safety — [android | easy | free]

- **Goal:** nothing exposed or over-permissioned by default.
- **Prompt:** In {project name} on Android, set `android:exported="false"` on every `Activity`, `Service`, and `BroadcastReceiver` that does not need to be opened by other apps. Request dangerous permissions at runtime only when needed, with the narrowest scope, and remove surplus permissions pulled in by SDK dependencies the app does not use.
- **Source:** Gemini batch 03.
