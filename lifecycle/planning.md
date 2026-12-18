# التخطيط — planning

> التصنيف الإلزامي: كل وحدة هنا تُوسم في عنوانها [منصة | مستوى easy/detailed | free مجاني أو paid مدفوع]، بدون استثناء.
تحديد الفكرة والجمهور والمنصات والميزات قبل أي كود.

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

## Contract-first data schema — [shared | detailed | free]

Before building any screen, define one shared data contract (`api-contract.json` or `schema.sql`) with `platform_id`, `client_version`, and flexible extension fields. Adding Apple or Android later through `FUTURE_PLATFORM` must not break the existing database. Source: Gemini, PATCH_BATCH_01.

## Timeline gate — [shared | detailed | free]

Estimate realistic days per phase — design, code, integration, testing, publishing — and name every task that needs a human: accounts, API keys, store approvals. Source: Gemini, PATCH_BATCH_01.
