# سراب — Sarab

صفحة إصدارات لعبة **سراب** (فرز الرمال) لأندرويد.

- التطبيق يتحقق من `latest.json` في هذا المستودع عند التشغيل وكل ٦ ساعات، وينبّه عند وجود إصدار أحدث.
- ملفات APK تُنشر في صفحة الإصدارات (Releases) فقط. لا يوجد كود مصدري هنا.

## التحميل
آخر إصدار: https://github.com/adhamahmadshawky-code/sarab/releases/latest

## ملف التعريف
`latest.json` يُقرأ من:
https://raw.githubusercontent.com/adhamahmadshawky-code/sarab/main/latest.json

الحقول: `versionCode` (رقم يزداد مع كل إصدار)، `versionName`، `apkUrl`، `notes`، `sha256`.

## ملاحظة التوقيع
كل الإصدارات موقّعة بنفس المفتاح، لذلك تُثبَّت فوق النسخة القديمة دون حذف.
