# التصميم والواجهة والأزرار — design-ui

الشاشات والألوان والخطوط والأزرار وتجربة المستخدم.

> الحالة: قالب بانتظار أول دفعة. كل قاعدة أو خطوة تخص هذه المرحلة توضع هنا في قسمها، لا في نهاية ملف آخر.

## الهدف من المرحلة

[TEXT_HERE]

## المدخلات المطلوبة قبل البدء

- [TEXT_HERE]

## الخطوات

1. [TEXT_HERE]

## البرومبتات المرتبطة

- [TEXT_HERE: روابط لأقسام في web/apple/android]

## التحقق قبل الانتقال للمرحلة التالية

- [ ] [TEXT_HERE]

## Button and state matrix

No control may exist only in its normal state. Every button and form field needs five working states: default, hover/pressed, loading with double-click protection, disabled with a clear reason, and immediate success or error feedback. Source: Gemini, PATCH_BATCH_01.

## Empty and skeleton states

No list or dashboard may render as a blank white screen. Empty data gets a useful empty state with one clear action; loading gets a skeleton layout instead of a bare spinner. Source: Gemini, PATCH_BATCH_01.

## Touch targets and layout separation

Interactive targets on phones are at least 44×44px, horizontal scrolling is forbidden, and phone and desktop layouts are separated rather than squeezed versions of each other. Text must stay readable against its background. Source: Gemini, PATCH_BATCH_01, adapted without brand colors.
