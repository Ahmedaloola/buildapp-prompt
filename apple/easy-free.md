# Apple — iOS / iPadOS / macOS — سهل مجاني (Easy Free)

برومبتات قصيرة جاهزة بأدوات مجانية، للمبتدئ أو للبداية السريعة.

> الحالة: بانتظار أول دفعة. لا يُلصق هنا إلا ما يخص Apple — iOS / iPadOS / macOS بنوع «سهل مجاني» فقط، وكل برومبت في قسمه المستقل.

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
