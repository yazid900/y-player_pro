<div align="center">

<img src="docs/appicon.png" width="120" alt="Yr Player Pro" />

# Yr Player Pro · YRP

**مشغّل IPTV احترافي للجوال (Android) — بثّ مباشر، أفلام، مسلسلات، M3U و Xtream، واجهة عربية كاملة (RTL).**

[![Release](https://img.shields.io/badge/release-v1.13.8-006233?style=for-the-badge)](https://github.com/yazid900/y-player_pro/releases/tag/v1.13.8)
![Platform](https://img.shields.io/badge/platform-Android%208.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Stack](https://img.shields.io/badge/.NET%2010-MAUI-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Media](https://img.shields.io/badge/media-MediaElement-0A7EA4?style=for-the-badge)
![Lang](https://img.shields.io/badge/lang-AR%20%C2%B7%20RTL-E8B44A?style=for-the-badge)
![License](https://img.shields.io/badge/license-Proprietary-lightgrey?style=for-the-badge)

**[⬇️ تحميل `YrPlayerPro_v1.13.8.apk` (Android 8.0+)](https://github.com/yazid900/y-player_pro/releases/download/v1.13.8/YrPlayerPro_v1.13.8.apk)** &nbsp;·&nbsp; **[📦 كل الإصدارات](https://github.com/yazid900/y-player_pro/releases)**

</div>

---

## ✨ لمحة

**Yr Player Pro (YRP)** تطبيق Android مبني بـ **.NET 10 + MAUI** لتشغيل **IPTV**: قنوات مباشرة، أفلام، مسلسلات، ومصادر **M3U** و **Xtream**. واجهة عربية احترافية **RTL**، مشغّل مخصّص كلاسيكي، وأزرار صغيرة. الإصدار الحالي **v1.13.8**.

> **Current version:** `v1.13.8` · `versionCode 22` · `applicationId com.yrplayerpro.app`

---

## 📸 لقطات الشاشة

| الشاشة الرئيسية | شاشة المشاهدة (المشغّل) |
|---|---|
| <img src="docs/screenshots/home.png" width="380" alt="الشاشة الرئيسية" /> | <img src="docs/screenshots/watch.png" width="520" alt="شاشة المشاهدة" /> |
| القنوات · إضافة قائمة · شريط سفلي (قنوات/أفلام/مسلسلات/مشاهدة/عن التطبيق/حسابي) | بثّ + شريط وقت + سرعة + نوم + تالي/تكرار + قفل + تصغير + مباشر |

> لقطات حقيقية من المحاكي `pixel_7_-_api_36_0`. شاشة المشاهدة معروضة مع بثّ تجريبي محلّي.

---

## 🆕 ما الجديد في v1.13.8

### 🎬 تحسينات المشغّل
- **pause / play موثوق**: يقرأ الحالة الحيّة للمشغّل + مزامنة، تنفيذ فوري، أيقونة صحيحة.
- **تقديم / تأخير**: `⏪ -10ث` / `⏩ +10ث` + سحب شريط الوقت.
- **شريط وقت غير مشوّه**: `Grid` `Auto,*,Auto`، يُخفى مع الأزرار، يظهر لغير البث المباشر ومع مدة صالحة.
- **سرعة التشغيل**: `x0.5 / x1.0 / x1.5 / x2.0` (يُطبّق بعد كل تحميل).
- **وضع النوم**: إيقاف تلقائي بعد `15 / 30 / 60` دقيقة + إلغاء.
- **التالي التلقائي + التكرار** (`MediaEnded`, `ShouldLoopPlayback`).
- **قفل التحكم**: إيقاف اللمس/السحب + زر فتح عائم.
- **مباشر**: مؤشر `مباشر` + زر **عودة للبث المباشر** (الحافة الحيّة).
- **الاستئناف**: للفيلم/الحلقة، حفظ الموضع ومتابعة من حيث توقفت (لا للبث المباشر).
- **تصغير** إلى **المشغّل المصغّر** (MiniPlayerBar).
- **كلاسيكي + صغير**، مع الإبقاء على **القائمة · التحديث · التكبير/نسبة العرض**.
- **إصلاح الأيقونة**: لم تعد أيقونة **.NET**؛ أيقونة تطبيق خاصة **أخضر `#004D28` + بيضاء «Yr»** + أيقونة أحادية، و`ForegroundFile`.

---

## 🧩 الميزات الأساسية
- 📺 **بثّ مباشر**، 🎬 **أفلام**، 📚 **مسلسلات**.
- 🔗 **مصادر M3U** + **Xtream**، تحديث تلقائي للقوائم.
- 🔎 **بحث**، 🗂️ **تصنيفات**، ⭐ **المفضّلة**، 🕘 **سجل المشاهدة**، 🔄 **إعادة محاولة تلقائية**.
- 🖼️ **نسبة عرض**: ملائم / ملء (قصّ) / تمديد، ملء شاشة.
- 👆 **لمسة** لإظهار/إخفاء، سحب لأعلى/أسفل للقناة التالية/السابقة، درج قنوات جانبي.
- 🔐 **حماية أقسام** (`SectionGate`) + هوية جهاز (`MAC` + `Device Key`).
- 🎨 **واجهة عربية RTL**، ألوان هوية `#006233`.

---

## 📥 التثبيت
1. فعّل **تثبيت من مصادر غير معروفة**.
2. حمّل `YrPlayerPro_v1.13.8.apk`.
3. تثبيت. **Android 8.0+ (API 26)**.
4. أضف قائمتك (**M3U** أو **Xtream**) من داخل التطبيق ثم **تحديث**.

---

## 🛠️ البناء من المصدر
```powershell
# .NET 10 SDK + Android workload
dotnet workload restore
dotnet build   -f net10.0-android -c Release
dotnet publish -f net10.0-android -c Release -o ./dist
# → dist/com.yrplayerpro.app-Signed.apk
```
- `ApplicationId`: `com.yrplayerpro.app`
- `versionName` `1.13.8` · `versionCode` `22`
- تطبيق مصغّر `YrPlayerProMobile` (`.NET MAUI`, `CommunityToolkit.Maui.MediaElement`).

---

## 🔒 التحقق من النزاهة
```powershell
Get-FileHash .\YrPlayerPro_v1.13.8.apk -Algorithm SHA256
```
قارن الناتج مع قيمة `SHA256` المنشورة مع الإصدار. الـ APK موقّع (`com.yrplayerpro.app-Signed.apk`).

---

## ⚠️ ملاحظات صادقة
- الميزات مثل **PiP، الترجمة + الصوت، اختيار الجودة، EPG، التنزيل الأوفلاين** **ليست مُنفَّذة** في v1.13.8 (تحتاج بيانات خارجية/دعم منصة).
- جودة تشغيل **البث المباشر** تعتمد على **مصدرك/سيرفرك**؛ اختبر بثّك.
- اللقطات من المحاكي + بثّ تجريبي؛ اختبر على جهازك.

---

## 📮 الدعم
- **الموقع:** https://yr-player.page.gd/
- افتح **Issue** أو **Discussion** للمشاكل (أرفق طراز الجهاز + نوع المصدر M3U/Xtream + رسالة الخطأ).

---

<div align="center">

**Yr Player Pro · YRP** — صُنع بعناية لتجربة IPTV عربية سلسة.

</div>
