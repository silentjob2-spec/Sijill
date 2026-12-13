# نظام سِجِل — الملفات المحدّثة

هذه الحزمة تجمع ملفات واجهة GitHub Pages المحدّثة مع كود الخادم الخاص بـ Google Apps Script.

## محتويات الحزمة

### ملفات GitHub Pages (ضعها في جذر مستودع Sijill)
- `index.html`
- `style.css`
- `app.js` — محدّث برابط Web App الجديد.
- `database.json`
- `.nojekyll`

### كود Google Apps Script
- `apps-script/Code.gs` — كود الخادم المحدّث، مربوط بقاعدة البيانات ومجلد الصور الحاليين، ويتضمن التحقق من الجلسات، ولا يحتوي دالة `setAdminPassword`.

## تحديث GitHub Pages

1. افتح مستودعك: https://github.com/silentjob2-spec/Sijill
2. ارفع/استبدل ملفات جذر المستودع الخمسة المذكورة أعلاه.
3. لا ترفع `apps-script/Code.gs` إلى جذر الموقع؛ احتفظ به في مجلد `apps-script` كنسخة مرجعية فقط.
4. نفّذ Commit changes وانتظر تحديث GitHub Pages.
5. افتح الموقع بتحديث قوي `Ctrl+F5` أو نافذة خاصة.
6. سجّل الدخول بكلمة المرور التي قمت بتعيينها سابقًا (55555 إذا كان تعيينها قد نجح فعلًا).

## كود Apps Script

ملف `apps-script/Code.gs` هو نسخة الخادم. لا يحتاج إلى لصقه مجددًا إذا كان المشروع المنشور الحالي يحتوي بالفعل على نفس الكود.
إذا اضطررت إلى استبداله في محرر Apps Script، الصق محتواه في `Code.gs` ثم احفظ، وبعدها أنشئ إصدارًا جديدًا من النشر الحالي (Deploy > Manage deployments > Edit > New version) مع الحفاظ على إعدادات الوصول. لا تنشئ مشروعًا أو نشرًا جديدًا دون حاجة.

## بيانات الربط المثبتة في الكود

- Spreadsheet ID: `10sAim-R_ic-WWuGRRF__-FMH9xox9QCwCGbkAKhlGC8`
- Images folder ID: `1ckaWAhb3XXRDWIJN7VNv34YS09AyKEch`
- Web App URL: `https://script.google.com/macros/s/AKfycbxk-42Khcbjnqxf5BB5XaQYcM9BbR0Uz1m9rDKL67RgPSB1A_dS0QUcunCztqISmA6gQg/exec`

## فحص قبل الاستخدام

- افتح الموقع وتأكد من ظهور شاشة تسجيل الدخول.
- سجّل الدخول.
- تحقق من ظهور الطلاب والصفوف.
- اختبر القراءة أولًا، ثم جرّب إضافة/تعديل سجل تجريبي بعد التأكد من سلامة البيانات.
- لا تجعل Google Sheet أو مجلد الصور عامًا. لا تشارك رابط Apps Script على نطاق واسع قبل التأكد من صلاحيات الوصول وحماية التطبيق.

## ملاحظة أمنية مهمة

كلمة المرور `55555` قصيرة وسهلة التخمين؛ استخدمها مؤقتًا فقط، وغيّرها لاحقًا إلى كلمة مرور قوية وفريدة.
