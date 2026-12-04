MedLab Academy - Android APK

محتويات المشروع:
- www/index.html: ملف المنصة الأصلي كما تم استلامه.
- package.json: إعداد Capacitor.
- capacitor.config.json: اسم التطبيق ومعرّفه.
- .github/workflows/build-apk.yml: بناء APK تلقائياً عبر GitHub Actions.

طريقة البناء من GitHub (يمكن تنفيذها من الهاتف):
1) أنشئ مستودع GitHub جديداً وارفع جميع محتويات هذا المجلد إليه، مع إظهار المجلد المخفي .github.
2) افتح تبويب Actions في المستودع.
3) اختر Build MedLab Academy APK ثم Run workflow.
4) بعد نجاح البناء افتح صفحة التشغيل (workflow run) وانزل إلى Artifacts.
5) نزّل MedLab-Academy-APK.zip وافتحه لتحصل على app-debug.apk.

ملاحظات:
- هذه نسخة Debug للتجربة والتثبيت المباشر، وليست نسخة متجر Google Play موقعة.
- ملف HTML يعتمد على مكتبات CDN خارجية، لذلك يلزم الإنترنت لتشغيل الأجزاء التي تستدعيها.
- لا تغيّر appId بعد أول إصدار إذا أردت الحفاظ على قابلية التحديث فوق النسخة المثبتة.
