# تطبيقات Android — مفصّل، مجاني

برومبتات وقواعد قواعد معمقة بأدوات مجانية لبناء تطبيقات Android. كل وحدة هنا مستقلة ومصنفة، وتُستخدم عبر [السلة](../CART.md) باختيار هذا الملف.

## كيف تُكتب الوحدة هنا

### [عنوان قصير للوحدة]
- التصنيف الإلزامي: منصة | مستوى (سهل/مفصّل) | نوع (مجاني/مدفوع).
- الهدف: سطر واحد.
- متى يُستخدم: سطر واحد.
- النص: البرومبت أو القاعدة جاهزة للنسخ، بمتغيرات واضحة مثل {اسم المشروع}.
- ملاحظات: حدود أو تحذيرات حقيقية إن وجدت.
- المصدر: رابط رسمي إن كانت الوحدة من وثائق منصة.

## الوحدات


### توثيق روابط Android App Links والتحقق من الشهادة — [android | مفصّل | مجاني]

- الهدف: روابط عميقة موثقة تفتح التطبيق ويتحقق منها Android.
- البرومبت: لتفعيل الروابط العميقة الموثقة في تطبيق {اسم المشروع} على Android أضف `android:autoVerify="true"` داخل `<intent-filter>` لكل نطاق مستهدف، واستضف ملف `assetlinks.json` على `https://{النطاق}/.well-known/assetlinks.json` برد `HTTP 200` مباشر دون تحويلات وبنوع `application/json`. استخدم بصمة SHA-256 لشهادة Play App Signing من Google Play Console لا شهادة التطوير المحلية، ثم تحقق عبر `adb shell pm get-app-links`.
- المصدر: Gemini الدفعة الثالثة؛ Android Developers — https://developer.android.com/training/app-links/verify-applinks

### قواعد استخراج البيانات والنسخ الاحتياطي في Android — [android | مفصّل | مجاني]

- الهدف: التوكنات وبيانات الجلسة ما تدخل النسخ السحابي ولا النقل بين الأجهزة.
- البرومبت: في تطبيق {اسم المشروع} الموجه لـ Android 12 فأعلى (API 31+) حدّد صراحة قواعد النسخ الاحتياطي والنقل بين الأجهزة بملف XML مرتبط بالخاصية `android:dataExtractionRules` في `AndroidManifest.xml`، إضافة إلى `android:fullBackupContent` للإصدارات الأقدم. استثنِ ملفات التوكنات وقواعد البيانات الحساسة وملفات `SharedPreferences` الخاصة بالجلسة من النسخ السحابي تلقائيًا، أو عطّل النسخ الاحتياطي للتطبيقات التي لا تحتاجه.
- المصدر: Gemini الدفعة الرابعة؛ Android Developers — https://developer.android.com/identity/data/autobackup

### تقليص الكود وتعتيمه عبر R8 في إصدارات Android — [android | مفصّل | مجاني]

- الهدف: حزمة إصدار أصغر وأسرع وكود معتّم.
- البرومبت: في إعدادات `release` لتطبيق {اسم المشروع} على Android فعّل `isMinifyEnabled = true` و`isShrinkResources = true` مع `proguard-android-optimize.txt` لإزالة الكود والموارد غير المستخدمة وتعتيم أسماء الفئات والطرق وتقليل الحجم وتسريع الإقلاع. واكتب قواعد `keep` ضيقة فقط للنماذج المعتمدة على Reflection أو التسلسل، وارفع ملف `mapping.txt` إلى Play Console لفك تشفير تقارير الأعطال.
- المصدر: Gemini الدفعة الخامسة؛ Android Developers — https://developer.android.com/topic/performance/app-optimization/enable-app-optimization

### إعداد أمان الشبكة ومنع الاتصال غير المشفر — [android | مفصل | مجاني]

- **الهدف:** لا اتصال غير مشفر ولا شهادة مستخدم تتسرب للإصدار.
- **البرومبت:** في {اسم المشروع} على Android، أنشئ `res/xml/network_security_config.xml` واربطه في `AndroidManifest.xml` عبر `android:networkSecurityConfig`. اضبط `cleartextTrafficPermitted="false"` داخل `<base-config>` لمنع أي HTTP غير مشفر في الإنتاج، واقصر شهادات التصحيح المضافة من المستخدم (`<certificates src="user" />`) داخل `<debug-overrides>` فقط حتى لا تتسرب لنسخة الإصدار.
- **المصدر:** Gemini الدفعة السادسة؛ Android Developers — https://developer.android.com/privacy-and-security/security-config

### المصادقة البيومترية عبر BiometricPrompt — [android | مفصل | مجاني]

- **الهدف:** بصمة نظام حقيقية تحرس مفاتيح حقيقية، لا شاشات قفل وهمية.
- **البرومبت:** لتفعيل بصمة الإصبع أو الوجه في تطبيق {اسم المشروع} على Android استخدم مكتبة النظام الرسمية `androidx.biometric` أي `BiometricPrompt` ولا ترسم شاشة تحقق وهمية، وافحص قدرة الجهاز أولًا عبر `BiometricManager.canAuthenticate(...)`، واربط الحالات الحساسة بـ `CryptoObject` يفتح مفتاحًا داخل `AndroidKeyStore` مع مسار بديل واضح بكلمة المرور عند غياب البصمة أو فشلها.
- **المصدر:** Gemini الدفعة السابعة؛ Android Developers — https://developer.android.com/identity/sign-in/biometric-auth

### أنواع خدمات المقدمة في Android 14+ — [android | مفصل | مجاني]

- **الهدف:** تصريح نوع الخدمة الدقيق وإذنه المطابق حتى لا ينهار التطبيق أو يُرفض من المتجر.
- **النص:** إذا استخدم تطبيق {اسم المشروع} خدمات مقدمة لرفع ملفات أو تتبع موقع أو تشغيل صوت، فصرّح بنوع الخدمة الدقيق `foregroundServiceType` وإذنه المطابق في `AndroidManifest.xml` وعند استدعاء `startForeground()`، وإلا سيرمي النظام `SecurityException` أو `MissingForegroundServiceTypeException`. وتجنّب الأنواع المحجوزة للنظام أو غير المطابقة لوظيفة التطبيق لتفادي رفض Google Play.
- **المصدر:** دفعة Gemini التاسعة؛ Android Developers — https://developer.android.com/develop/background-work/services/fgs/service-types

### مفاتيح المرور Passkeys عبر Credential Manager — [android | مفصل | مجاني]

- **الهدف:** تسجيل دخول مقاوم للتصيد عبر تدفق النظام الرسمي.
- **النص:** لتقديم مفاتيح مرور في تطبيق {اسم المشروع} على Android استخدم `CredentialManager` عبر `createCredential` بدل تدفق كلمات مرور مخصص فقط. استخدم معرّف مستخدم عشوائيًا (16 بايت) بلا بريد أو اسم شخصي، وتحقق في الخادم من أن أصل المفتاح يطابق قائمة السماح المبنية على بصمة `SHA-256` لشهادة توقيع التطبيق.
- **المصدر:** دفعة Gemini العاشرة؛ Android Developers — https://developer.android.com/identity/passkeys/create-passkeys

### التحقق الصارم من بيانات Intent الخارجية في Android — [android | مفصل | مجاني]

- **الهدف:** المكونات المفتوحة للخارج تعامل كل قيمة واردة كغير موثوقة.
- **البرومبت:** في أي `Activity` أو `Service` أو `Receiver` قابل للفتح من خارج تطبيق {اسم المشروع} (`exported="true"`)، تعامل مع جميع القيم القادمة في `intent.extras` و`intent.data` كمدخلات غير موثوقة: تحقق من وجودها، نوعها، طولها، ونطاقها، ولا تنفّذ أي إعادة توجيه داخلية (Intent Redirection) باستخدام `Intent` ممرر من جهة خارجية.
- **المصدر:** دفعة Gemini الحادية عشرة.
