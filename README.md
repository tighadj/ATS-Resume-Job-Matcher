# ATS-Resume-Job-Matcher

أداة تفاعلية لفحص توافق السيرة الذاتية مع إعلان الوظيفة (عربي / English).
Interactive ATS Resume & Job Matcher: a single-file tool (HTML + Tailwind CSS + Vanilla JS).

## المزايا / Features
- نسبة التطابق المئوية مع دائرة ملونة (أخضر 80%+، أصفر 50-79%، أحمر أقل من 50%)
- الكلمات المفتاحية المفقودة على شكل شارات حمراء
- تنبيهات تنسيق ATS (أرقام وإنجازات قابلة للقياس، أقسام ناقصة، رموز مربكة...)
- زر التحسين السحري: ينسخ برومبت جاهزاً لـ Claude بدون اختلاق خبرات
- واجهة عربية / إنجليزية مع RTL / LTR

## التشغيل / Usage
افتح `index.html` في المتصفح. لا يحتاج تثبيتاً، وكل المعالجة تتم داخل المتصفح ولا يُرسل أي نص إلى خادم.
Open `index.html` in a browser. No install needed; all processing runs locally in the browser.

## ملاحظة / Note
النسبة تقديرية (مطابقة كلمات) وليست نموذجاً يفهم المعنى مثل أنظمة ATS الحقيقية.
The score is an estimate based on keyword matching, not semantic understanding.
