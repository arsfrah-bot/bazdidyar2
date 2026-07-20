# راهنمای ساخت APK

## روش پیشنهادی: Debug با GitHub Actions

هیچ JDK یا Android Studio محلی لازم نیست. مخزن را در GitHub قرار دهید، Actions را فعال و گردش‌کار `Build Bazdidyar APK - Easy Debug` را دستی اجرا کنید. خروجی `Bazdidyar-Body-Vehicle-v1.6-debug.apk` در Artifacts قرار می‌گیرد.

## ساخت محلی اختیاری

در صورت نصب JDK 17 و Android SDK:

```powershell
gradle assembleDebug --no-daemon
```

## امضای Release — اختیاری

این مسیر برای مرحله فعلی اجباری نیست. پس از نصب JDK، keystore را یک‌بار بسازید و آن را عمومی یا داخل مخزن commit نکنید:

```powershell
keytool -genkeypair -v -keystore bazdidyar-release.jks -alias bazdidyar -keyalg RSA -keysize 2048 -validity 10000
```

متغیرهای `ANDROID_KEYSTORE_PATH`، `ANDROID_KEYSTORE_PASSWORD`، `ANDROID_KEY_ALIAS` و `ANDROID_KEY_PASSWORD` را در محیط امن CI تعریف و سپس `gradle assembleRelease` را اجرا کنید. نگهداری امن keystore و گذرواژه‌ها برای به‌روزرسانی نسخه‌های آینده ضروری است.

«بازدیدیار بدنه خودرو | ایده، طراحی و توسعه: فاضل رحمانیان | بیمه ایران شعبه جهرم»

