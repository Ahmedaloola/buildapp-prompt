# النشر — publishing

> التصنيف الإلزامي: كل وحدة هنا تُوسم في عنوانها [منصة | مستوى easy/detailed | free مجاني أو paid مدفوع]، بدون استثناء.
النشر على الويب أو متاجر Apple وAndroid والمتابعة بعده.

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

## Store-readiness pack by country — [apple/android | detailed | free]

Before the final build, assemble a store-readiness pack for the user's country: publishing requirements, beta-testing tracks, and privacy-policy requirements for App Store and Google Play (including Expo routes where used), taken from official documentation only. If direct research is not possible, the research-prompt protocol in the deep-platform-audit skill applies. Source: Gemini, batch 02.

## Real in-app account deletion — [shared | easy | free]

If {project name} offers account creation, add a clear account-deletion option in settings. It must actually delete the account record and its linked personal data, not merely deactivate it, explain what gets deleted and what must legally be kept (such as tax invoices), and handle active subscriptions. Never force the user to contact support to finish deletion. Source: Gemini batch 03; Apple App Store Review Guidelines 5.1.1(v) — https://developer.apple.com/help/app-review/guideline-reference/5-1-1-account-deletion/

## User data export and service shutdown plan — [shared | detailed | paid]

Provide in {project name} a path for users to export their personal data and records in a standard readable format (JSON or CSV) after step-up identity verification, so they can keep a copy before deleting the account or if a feature or the service shuts down later. Source: Gemini batch 07.

## Grace period and ownership transfer for shared content — [shared | detailed | free]

Where {project name} has team data, shared projects, or subscriptions, design a clear grace-period policy before final deletion of departed members or deleted files, with ownership transfer to another team admin so group data never breaks when one personal account is deleted. This complements the real account deletion rule above. Source: Gemini batch 08.

## Fast rollback playbook — [shared | detailed | paid]

For every production release of {project name}, keep the previous version ready for instant restore with step-by-step rollback instructions executable within minutes during a critical failure: revert the code, disable the feature flag, and confirm the database stays compatible with the previous version without losing new data. Source: Gemini batch 09.
