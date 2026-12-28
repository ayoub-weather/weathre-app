# تطبيق Android

هذا الغلاف يعرض نسخة الويب المنشورة على GitHub Pages، ويطلب إذن Android للموقع
عند اختيار «موقعي». يتطلب اتصالًا بالإنترنت.

## تنزيل APK

يُنشأ APK تجريبي تلقائيًا عند الدفع بتغييرات Android أو عبر تشغيل إجراء
**Android APK** يدويًا من تبويب Actions. نزّل الملف `app-debug.apk` من
Artifacts في تشغيل الإجراء.

## البناء محليًا

يتطلب JDK 17 وAndroid SDK 35 وGradle 8.9:

```sh
gradle -p android :app:assembleDebug
```

ينتج الملف في `android/app/build/outputs/apk/debug/app-debug.apk`.
