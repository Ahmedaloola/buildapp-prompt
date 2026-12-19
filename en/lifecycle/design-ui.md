# التصميم والواجهة والأزرار — design-ui

> التصنيف الإلزامي: كل وحدة هنا تُوسم في عنوانها [منصة | مستوى easy/detailed | free مجاني أو paid مدفوع]، بدون استثناء.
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

## Button and state matrix — [shared | detailed | free]

No control may exist only in its normal state. Every button and form field needs five working states: default, hover/pressed, loading with double-click protection, disabled with a clear reason, and immediate success or error feedback. Source: Gemini, PATCH_BATCH_01.

## Empty and skeleton states — [shared | detailed | free]

No list or dashboard may render as a blank white screen. Empty data gets a useful empty state with one clear action; loading gets a skeleton layout instead of a bare spinner. Source: Gemini, PATCH_BATCH_01.

## Touch targets and layout separation — [shared | detailed | free]

Interactive targets on phones are at least 44×44px, horizontal scrolling is forbidden, and phone and desktop layouts are separated rather than squeezed versions of each other. Text must stay readable against its background. Colors for every state come from the mandatory [brand-color-engine skill](../skills/brand-color-engine.md). Source: Gemini, PATCH_BATCH_01.

## RTL/LTR direction engineering with logical properties — [shared | detailed | free]

In bilingual {project name} interfaces, use logical direction properties (`margin-inline-start`, `padding-inline-end`, `inset-inline`) instead of fixed `left`/`right`, so screens mirror automatically when switching between Arabic and English. Mirror only directional icons (arrows, back, forward); keep brand, media, and time icons as they are. Format numbers, dates, and currencies through `Intl` for the user's locale, never by manual string joining. Source: Gemini batch 04.

## Keyboard and screen-reader accessibility — [shared | easy | free]

In {project name}, every button, field, and link must be keyboard-focusable on the web with a clear `focus-visible` outline and a logical reading order. Add `aria-label` on web or `accessibilityLabel` on mobile to every icon-only button, tie every input to an explicit `label`, and never rely on color alone to show error or success. Source: Gemini batch 05.

## Long forms never lose user input — [shared | easy | free]

In multi-field create and edit forms in {project name}, preserve everything the user typed when validation fails or the network drops; never reset the fields. Move focus to the first field with an error, with a specific message under it, and keep a temporary local draft for long forms that is cleared immediately on successful submission. Source: Gemini batch 06.

## Confirm critical actions, undo simple ones — [shared | detailed | free]

In {project name} interfaces, separate simple deletions (an `Undo` bar for a few seconds, no annoying dialog) from irreversible operations (deleting an account or project, cancelling a paid subscription), which require a clear confirmation dialog naming exactly what will be deleted, with a warning button separate from the cancel button. Source: Gemini batch 10.

## Progressive onboarding to first value — [shared | detailed | free] [B-L]

Build the first-run screens in {project name} as short steps limited to what is needed to reach the first real value (time-to-first-value), with a clear skip option and secondary requests deferred into actual use. Verify by measuring new users' completion rate of the first activation step and confirming the flow never breaks when skip is chosen. Source: Gemini batch 13.
