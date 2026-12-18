# الأمان — security

> التصنيف الإلزامي: كل وحدة هنا تُوسم في عنوانها [منصة | مستوى easy/detailed | free مجاني أو paid مدفوع]، بدون استثناء.
الحماية والصلاحيات والأسرار وفحص الثغرات.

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

## Pre-launch break test — [shared | detailed | free]

Before delivering any version, actually test: does any secret key appear in the frontend? Can a normal user read another user's data by changing an ID? Is there a request limit that protects the free tier and the budget from being drained? Security is mandatory and never optional. Source: Gemini, PATCH_BATCH_01.

## OWASP API Top 10 protection — [shared | detailed | free]

Before launching any API in {project name}, review every endpoint against the core risks: verify resource ownership on every request, taking `user_id` or `tenant_id` from the session, never from client input; never return whole database objects to the client, allowlist returned fields through DTOs; give the server least network privilege to prevent SSRF when fetching external URLs; and document every endpoint so old, unmaintained versions get retired. Source: Gemini batch 03; OWASP API Security Top 10 — https://api-security.owasp.org/

## Tenant isolation and deny-by-default — [shared | easy | free]

In {project name}, apply deny-by-default to every route, file, and table: any request without an explicit identity and permission is rejected with `401` or `403`. In multi-tenant apps, add an indexed `tenant_id` and enforce it on both server and database, so no single query can leak another tenant's rows. This extends the pre-launch break test's ID check into a standing rule. Source: Gemini batch 03.

## Secure file upload and private storage — [shared | detailed | free]

When {project name} lets users upload files, verify size and real type on the server via magic bytes, not the file extension or `Content-Type` alone. Rename files to a random UUID to kill path traversal, strip EXIF data from images, and store sensitive files in a private bucket served only through short-lived signed URLs. Source: Gemini batch 03.

## OWASP MASVS mobile security level — [shared | easy | free]

Before the final mobile build of {project name}, pick the verification level under OWASP MASVS: L1 for baseline security, L2 for sensitive finance or health apps, and the P profile for privacy controls. Verify secure storage, encrypted communication, and safe interaction with platform components. Source: Gemini batch 03; OWASP MASVS — https://mas.owasp.org/MASVS/

## AI call security and prompt-injection defense — [shared | detailed | paid]

If {project name} integrates AI models, separate the system prompt from untrusted user input, and never pass model output directly into `eval`, SQL queries, or system commands. Restrict model tools to an allowlist only, validate structured output against a strict JSON schema, and cap tokens per user and per request to prevent draining. Source: Gemini batch 03.
