# المهارات الإلزامية — Skills

ملفات هذا المجلد مهارات وقواعد **إلزامية** يقرأها نموذج الذكاء الاصطناعي قبل تنفيذ أي برومبت من السلة، حتى ينفذ بنفس المعايير كل مرة.

## كيف تُستخدم

1. قبل بدء أي مرحلة، اقرأ المهارات المرتبطة بها.
2. طبّق قواعدها أثناء التنفيذ، وإذا تعارض برومبت مع مهارة إلزامية فالمهارة تقدَّم ويُوثَّق التعارض.
3. كل مهارة في ملف مستقل باسم إنجليزي بسيط.

## قالب مهارة

انسخ القالب في [skill-template.md](skill-template.md) لكل مهارة جديدة.

## المهارات الحالية

- [classification-letters.md](classification-letters.md) — two-letter code per unit: importance (A critical, B core, C improvement) then category (S/W/I/D/L/K), e.g. `A-S`. [shared | detailed | free]
- [model-knowledge.md](model-knowledge.md) — what each model emptied about itself in Step 2; read with the cart before working. [shared | detailed | free]
- [humanizer-ar-en.md](humanizer-ar-en.md) — natural Arabic/English interface text, banned AI phrases.
- [deep-platform-audit.md](deep-platform-audit.md) — full platform security/speed setup and the missing-research handoff. [shared | detailed | free]
- [brand-color-engine.md](brand-color-engine.md) — organized palettes, contrast gates, button-state colors, brand identity tokens. [shared | detailed | free base + paid extensions]
- [threat-modeling-gate.md](threat-modeling-gate.md) — threat modeling and trust boundaries before any sensitive feature. [shared | detailed | free] [A-K]
- [dependency-license-gate.md](dependency-license-gate.md) — license, maintenance, and standard-library check before any new package. [shared | detailed | free] [B-K]
- [silent-failure-audit.md](silent-failure-audit.md) — empty catch blocks, misleading defaults, and unhandled promises before delivery. [shared | detailed | free] [B-K]
- [public-repo-hygiene.md](public-repo-hygiene.md) — files, history, images, and links scanned before a repository goes public. [shared | detailed | free] [A-K]
- [humanizer-ar-en.md](humanizer-ar-en.md) tag: [shared | detailed | free].

Every skill and every unit inside it is classified free or paid, with platform and level; no unclassified unit enters the cart.
