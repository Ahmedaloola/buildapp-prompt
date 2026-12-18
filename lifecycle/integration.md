# الربط — integration

> التصنيف الإلزامي: كل وحدة هنا تُوسم في عنوانها [منصة | مستوى easy/detailed | free مجاني أو paid مدفوع]، بدون استثناء.
ربط قاعدة البيانات والـ API والخدمات الخارجية والحسابات.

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

## Offline-first sync queue — [shared | detailed | free]

The connection layer is asynchronous and offline-first: when the connection drops or the server is down, edits are stored locally in the project's own store and queued, then synced automatically when the connection returns, with conflict checks before applying. No data may be lost to a disconnect, and no shallow sync code. Source: Gemini, batch 02.
