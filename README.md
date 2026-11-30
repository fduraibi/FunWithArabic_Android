# Fun With Arabic تمتع مع العربية
[![Android CI](https://github.com/fduraibi/FunWithArabic_Android/actions/workflows/android.yml/badge.svg)](https://github.com/fduraibi/FunWithArabic_Android/actions/workflows/android.yml)
[![GPL License](https://img.shields.io/badge/license-GPL-blue.svg?style=flat)](https://github.com/fduraibi/FunWithArabic_Android/blob/master/LICENSE)
[![Codacy Badge](https://api.codacy.com/project/badge/grade/d5383c4bc7954cf3a208026044e272ca)](https://www.codacy.com/app/fduraibi/FunWithArabic_Android)

برنامج معد للاطفال بهدف تعليمهم اللغة العربية بطريقة المسابقات



البرنامج لايزال في مراحلة الأولية ولا يزال ينقصة الكثير مثل:
- قاعدة البيانات تحتاج الى المزيد من الاسئلة والاجوبة (مع التنقيح والتصحيح)
- واجهة رسومية جذابة وشعار
- مؤترات عند اختيار اجابة صحيحة او خاطئة
- تسجيل النتائج
- تقديم نوعين على الاقل من التحدي 1- تحدي ضد الوقت، 2-تحدي لوصول درجة معينة
- ربط النتائج مع خدمة العاب قووقل لعرض نتائج الجميع (اختياري للمستخدم)
- اضافة خاصية التحدي عبر الانترنت (خاصية متقدمة)
- امكانية اضافة جمل جديدة ورفعها للخادم (يتم التحقق منها قبل اعتمادها)

Quiz style Android game to teach Arabic, intended for kids
still in Alpha stage and needs more work.

للمزيد من المعلومات أو الرغبة في المساهمة راجع صفحة المشروع على الرابط

http://www.fadvisor.net/blog/funwitharabic/

او تواصل معي على [تويتر](https://twitter.com/Fahad_Alduraibi)


---

## Building with a current toolchain (2026)

The 2016 build used AGP 2.1, Gradle 2.10 and jcenter — none of which work anymore.
The project now builds with a supported toolchain:

| | Before | Now |
|---|---|---|
| Gradle | 2.10 | 8.9 |
| Android Gradle Plugin | 2.1.0 | 8.6.1 |
| Repositories | jcenter (shut down) | `google()` + `mavenCentral()` |
| compileSdk / targetSdk | 23 | 35 |
| minSdk | 15 | 21 |
| Support library | `com.android.support:percent:23.3.0` | `androidx.percentlayout:percentlayout:1.0.0` |
| CI | Travis CI | GitHub Actions |

### Requirements

- JDK 17
- Android SDK 35

### Build

```bash
./gradlew :FunWithArabic_app:assembleDebug     # APK → FunWithArabic_app/build/outputs/apk/debug/
./gradlew :FunWithArabic_app:assembleRelease   # unsigned release APK
```

### بناء المشروع

```bash
# المتطلبات: JDK 17 و Android SDK 35
./gradlew :FunWithArabic_app:assembleDebug     # نسخة التصحيح
./gradlew :FunWithArabic_app:assembleRelease   # نسخة الإصدار (غير موقّعة)
```

> `android.nonFinalResIds=false` and `android.nonTransitiveRClass=false` are required because the
> existing code uses `switch (R.id...)`, which needs constant fields. Converting those to `if/else`
> would let the defaults be re-enabled.
