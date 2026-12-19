# CART — سلة البرومبتات 🛒

السلة تحمل كل ملفات المشروع كاملة. نزّل المشروع كله من GitHub أولًا، ثم انسخ هذا الملف نسختك الخاصة وعلّم فيه على ما تريده واترك ما لا تريده. لا تأخذ كل شيء؛ خذ ما يناسب منصاتك ومستواك وميزانيتك — ما عدا الأمان: واجب دائمًا كما في قسمه تحت.

Priority order on any conflict: security > accuracy and no invention > completeness of scope > brevity and presentation. The cart is a stage-based loader: activate only your current stage's rules plus the core security rules.

## خطوات البدء

1. **نزّل المشروع كاملًا** من GitHub: زر **Code ← Download ZIP** أو `git clone`، حتى تكون كل الملفات عندك وتتقضى منها محليًا.
2. **انسخ `CART.md` نسختك الخاصة** واشتغل على النسخة: علّم على ما تريده واترك الباقي بدون تعليم. الأصل يبقى نظيفًا لأي مشروع ثانٍ.
3. **اختر منصاتك** وفعّل مفاتيحها فقط:
   - [ ] `LINK_WEB` — مشروعك موقع.
   - [ ] `LINK_APPLE` — مشروعك تطبيق Apple.
   - [ ] `LINK_ANDROID` — مشروعك تطبيق Android.
   - [ ] `FUTURE_PLATFORM` — تنوي إضافة منصة لاحقًا؛ جهّز قاعدة البيانات والـ API من البداية بشكل يقبل التوسع.
4. **علّم على ملفاتك** من أقسام المنصات تحت: سهل/مفصّل × مجاني/مدفوع.
5. **أنشئ مستودع Private خاصًا بمشروعك.** هذا المستودع عام للبرومبتات والقوالب فقط؛ كودك ومفاتيحك وبياناتك لا توضع في مستودع عام أبدًا.
6. **انسخ المختار** إلى مستودعك الخاص، وفعّل المفاتيح التي علمت عليها، واجعل نموذج الذكاء الاصطناعي يقرأ الملفات المختارة وملفات `skills/` الإلزامية ومرحلة `lifecycle/` المناسبة وقسم الأمان الواجب تحت قبل التنفيذ.

## Web — `LINK_WEB`

- [ ] [web/easy-free.md](web/easy-free.md) — سهل، مجاني
- [ ] [web/easy-paid.md](web/easy-paid.md) — سهل، مدفوع
- [ ] [web/detailed-free.md](web/detailed-free.md) — مفصّل، مجاني
- [ ] [web/detailed-paid.md](web/detailed-paid.md) — مفصّل، مدفوع

## Apple — `LINK_APPLE`

- [ ] [apple/easy-free.md](apple/easy-free.md) — سهل، مجاني
- [ ] [apple/easy-paid.md](apple/easy-paid.md) — سهل، مدفوع
- [ ] [apple/detailed-free.md](apple/detailed-free.md) — مفصّل، مجاني
- [ ] [apple/detailed-paid.md](apple/detailed-paid.md) — مفصّل، مدفوع

## Android — `LINK_ANDROID`

- [ ] [android/easy-free.md](android/easy-free.md) — سهل، مجاني
- [ ] [android/easy-paid.md](android/easy-paid.md) — سهل، مدفوع
- [ ] [android/detailed-free.md](android/detailed-free.md) — مفصّل، مجاني
- [ ] [android/detailed-paid.md](android/detailed-paid.md) — مفصّل، مدفوع

## الأمان — واجب دائمًا 🔒

هذا القسم لا يُلغى ولا يحتاج اختيارًا ولا طلبًا منك: يُفعَّل تلقائيًا مع أي اختيار في السلة، مهما كانت منصتك أو مستواك. لا يُسأل عنه إلا إذا وجب السؤال فعلًا، مثل تعارض بين قاعدتين أو قرار منتج يغيّر التنفيذ.

- [x] [skills/classification-letters.md](skills/classification-letters.md) — كود حرفين لكل وحدة: الأهمية أولًا (A قاتل، B أساسي، C تحسين) ثم التصنيف (S أمان، W ويب، I آبل، D أندرويد، L دورة حياة، K مهارة)، مثال `A-S`؛ ابحث بالكود أو بحرف واحد، وكل وحدة جديدة تأخذ كودها.
- [x] [skills/model-knowledge.md](skills/model-knowledge.md) — معرفة النماذج من الخطوة ٢؛ **إجباري: أي ذكاء اصطناعي يقرأ السلة والملف ذا قبل الشغل**، لأن السلة بدون قراءتها ممكن تكون عشوائية ومو منطقية، وقراءتها تعرّفه وش مختار ووش واجب ووش فرّغته النماذج قبله.
- [x] [skills/README.md](skills/README.md) — مهارات الأمان والمهارات الإلزامية التي يقرأها الذكاء الاصطناعي قبل التنفيذ.
- [x] [threat-modeling-gate.md](skills/threat-modeling-gate.md) — threat modeling and trust boundaries before any sensitive feature. [shared | detailed | free] [A-K]
- [x] [dependency-license-gate.md](skills/dependency-license-gate.md) — license, maintenance, and standard-library check before any new package. [shared | detailed | free] [B-K]
- [x] [silent-failure-audit.md](skills/silent-failure-audit.md) — empty catch blocks, misleading defaults, and unhandled promises before delivery. [shared | detailed | free] [B-K]
- [x] [public-repo-hygiene.md](skills/public-repo-hygiene.md) — files, history, images, and links scanned before a repository goes public. [shared | detailed | free] [A-K]
- [x] [lifecycle/security.md](lifecycle/security.md) — مرحلة الأمان، مع مرحلة التطوير الحالية من [lifecycle/](lifecycle/): planning، design-ui، code، integration، testing، publishing.
- [x] قواعد الأسرار: لا مفاتيح API ولا كلمات سر ولا بيانات مستخدمين في أي ملف منقول من هنا أو في مستودع عام؛ الأسرار في مستودعك الـ Private وإعدادات بيئته فقط.
- [x] [legal-sources/README.md](legal-sources/README.md) — قواعد عامة منشورة وقاعدة بحث قانون دولتك وقت بناء مشروعك، بلا قانون دولة محددة.

## قواعد السلة

- مفتاح منصة غير مفعّل يعني: لا برومبتات ولا مهارات من تلك المنصة في مشروعك — والأمان يبقى مفعّلًا على كل حال.
- المشترك بين المنصات يُنسخ مرة واحدة مع روابط منصاته، لا يُكرر لكل منصة.
- ما لم تعلّم عليه لا يدخل مشروعك؛ وما في قسم الأمان يدخل دائمًا بدون تعليم.
