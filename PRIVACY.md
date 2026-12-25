# سياسة الخصوصية | Privacy Policy

تطبيق **شبكتي الآمنة** (`com.shabakati.local`)
آخر تحديث: ديسمبر 2026

---

## العربية

### 1. التشغيل المحلي الكامل
يعمل تطبيق «شبكتي الآمنة» محلياً بالكامل داخل شبكة الواي فاي المنزلية للتواصل المباشر مع بوابة الراوتر الخاصة بك. لا يمتلك التطبيق أي خوادم خلفية، ولا يجمع بيانات شخصية، ولا يعرض إعلانات، ولا يستخدم أي أدوات تحليلات أو تتبع.

### 2. البيانات المحفوظة على هاتفك فقط
تُحفظ البيانات التالية محلياً على جهازك فقط ولا تغادره:
- بيانات دخول الراوتر (اختيارياً عند تفعيل «تذكرني» فقط)، وتُشفّر بمفاتيح `Android Keystore`.
- أسماء الأجهزة المخصصة، المجموعات، وقوالب خطط الرقابة الأبوية.
- بصمة شهادة الراوتر المحلية (TOFU SHA-256) وسجل الاتصالات المحلية داخل التطبيق.
- النسخ الاحتياطية المشفّرة (`.shbak`) التي يصدّرها المستخدم يدوياً برمز PIN خاص به.

### 3. الاتصالات الخارجية الاختيارية (بطلب المستخدم فقط)
لا يُجري التطبيق أي اتصال خارجي بالإنترنت تلقائياً في الخلفية. الاتصالان الخارجيان الوحيدان هما بطلب مباشر من المستخدم:
1. **اختبار سرعة الإنترنت:** عند الضغط على بدء اختبار السرعة، يتصل التطبيق مؤقتاً بنقاط قياس Cloudflare لقياس سرعة التحميل والرفع وزمن الاستجابة فقط.
2. **التحقق اليدوي من تحديثات التطبيق:** عند الضغط على «التحقق من تحديثات التطبيق» داخل الإعدادات، يرسل التطبيق طلباً واحداً للقراءة فقط إلى واجهة GitHub Releases API العامة (`api.github.com/repos/Mr-khaledfawzi/Shabakati/releases/latest`) للتحقق من وجود إصدار أحدث.

### 4. الأذونات
لا يطلب التطبيق أذونات الموقع أو جهات الاتصال أو الكاميرا أو الميكروفون أو التخزين العام أو تثبيت التطبيقات من مصادر خارجية (`REQUEST_INSTALL_PACKAGES`).

### 5. حذف البيانات
يمكنك مسح كافة البيانات المحفوظة على الهاتف في أي وقت من داخل: **الإعدادات ← مسح بيانات التطبيق من الهاتف**، ولن تتأثر إعدادات الراوتر إطلاقاً.

### 6. التواصل
لأي استفسار حول الخصوصية أو طلب دعم موديل راوتر جديد:
`derasat@icloud.com`

---

## English

### 1. Local-First Operation
**Shabakati** (`com.shabakati.local`) operates locally inside your home Wi-Fi network to communicate directly with your router gateway. The app has no backend servers, collects no personal data, shows no ads, and contains zero analytics or tracking SDKs.

### 2. Data Stored Locally on Your Device Only
All app data stays exclusively on your device:
- Router credentials (only if you opt into "Remember Me"), encrypted via `Android Keystore`.
- Custom device names, groups, and parental control schedule templates.
- Router TLS certificate fingerprint (TOFU SHA-256) and local connection log.
- User-exported encrypted backups (`.shbak`) protected with a user-chosen PIN (`PBKDF2 + AES-256-GCM`).

### 3. Optional User-Initiated External Requests
The app makes **zero** automatic background internet requests. The only external requests happen when you explicitly tap them:
1. **Internet Speed Test:** When you start a speed test, the app contacts Cloudflare measurement endpoints to measure download, upload, and latency.
2. **Manual Update Check:** When you tap "Check for app updates" in Settings, the app makes one read-only request to the public GitHub Releases API (`api.github.com/repos/Mr-khaledfawzi/Shabakati/releases/latest`) to check if a newer version is available.

### 4. Permissions
The app does not request location, contacts, camera, microphone, broad storage, or `REQUEST_INSTALL_PACKAGES` permissions.

### 5. Data Deletion
You can wipe all locally stored app data at any time via **Settings -> Wipe App Data from Phone** without affecting your router configuration.

### 6. Contact
For privacy questions or new router support requests:
`derasat@icloud.com`
