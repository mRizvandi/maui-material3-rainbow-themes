<div dir="rtl">

# 🌈 مهارت تم‌های رنگین‌کمانی Material 3 برای MAUI

[![skills.sh](https://skills.sh/b/mRizvandi/maui-material3-rainbow-themes-skill)](https://skills.sh/mrizvandi/maui-material3-rainbow-themes-skill/maui-material3-rainbow-themes-skill)

یک Skill قابل‌استفاده مجدد برای Codex و سایر ایجنت‌های هوش مصنوعی است که یک سیستم رنگ کامل و Theme-Aware را در پروژه‌های .NET MAUI ایجاد می‌کند.

این Skill شامل هفت خانواده رنگ ازپیش‌طراحی‌شده مبتنی بر Material Design 3 است. هر خانواده پالت‌های مستقل روشن و تاریک دارد و ایجنت را برای ایجاد Semantic Resourceها، تغییر Theme در زمان اجرا، ذخیره تنظیمات کاربر، بررسی کنتراست، استایل کنترل‌ها و صفحه پیش‌نمایش Theme راهنمایی می‌کند.

[English](README.md)

## ✨ قابلیت‌ها

- هفت Theme رنگی با ترتیب ثابت:
  - قرمز (Red)
  - نارنجی (Orange)
  - زرد (Yellow)
  - سبز (Green)
  - آبی (Blue)
  - نیلی (Indigo)
  - بنفش (Violet)
- پالت مستقل روشن و تاریک: **۱۴ حالت کامل**
- وجود ۲۸ نقش رنگی Semantic از Material 3 در تمام پالت‌ها
- نام ثابت Resourceها در همه Themeها
- تغییر رنگ و روشنایی Theme در زمان اجرا
- پشتیبانی از حالت‌های Light، Dark و System
- ذخیره انتخاب کاربر
- استفاده از `DynamicResource` در استایل‌های MAUI
- راهنمای حذف رنگ‌های Hard-coded از رابط کاربری
- فرایند بررسی کنتراست WCAG
- استایل‌های عمومی برای کنترل‌های متداول MAUI
- صفحه داخلی Preview/Debug برای مشاهده Theme
- تنظیم پیش‌فرض: **Blue + System**

## 🎨 نقش‌های رنگی Semantic

تمام پالت‌ها دقیقاً مجموعه نقش‌های زیر را دارند:

```text
Primary / OnPrimary
PrimaryContainer / OnPrimaryContainer
Secondary / OnSecondary
SecondaryContainer / OnSecondaryContainer
Tertiary / OnTertiary
TertiaryContainer / OnTertiaryContainer
Neutral / OnNeutral
NeutralVariant / OnNeutralVariant
Background / OnBackground
Surface / OnSurface
SurfaceVariant / OnSurfaceVariant
Outline / OutlineVariant
Error / OnError
ErrorContainer / OnErrorContainer
```

مقادیر دقیق تمام رنگ‌ها داخل Skill قرار دارند و ایجنت نباید آن‌ها را حدس بزند، تقریب بزند یا بدون درخواست کاربر تغییر دهد.

## 📀 ساختار فایل‌ها

```text
maui-material3-rainbow-themes-skill/
├── SKILL.md
├── README.md
├── README.fa.md
├── agents/
│   └── openai.yaml
└── references/
    └── rainbow-theme-specification.md
```

- فایل `SKILL.md` زمان و روش استفاده از Skill را تعریف می‌کند.
- فایل `references/rainbow-theme-specification.md` شامل هر ۱۴ پالت، معماری پیشنهادی، قوانین پیاده‌سازی، اهداف دسترس‌پذیری و Definition of Done است.
- فایل `agents/openai.yaml` اطلاعات رابط Codex و قابلیت شناسایی خودکار Skill را نگهداری می‌کند.

## 📦 نصب

### نصب از طریق skills.sh

این Skill در [skills.sh](https://skills.sh/mrizvandi/maui-material3-rainbow-themes-skill/maui-material3-rainbow-themes-skill) منتشر شده است و می‌توانید آن را با CLI رسمی Skills برای ایجنت‌های پشتیبانی‌شده نصب کنید:

```bash
npx skills add https://github.com/mRizvandi/maui-material3-rainbow-themes-skill --skill maui-material3-rainbow-themes-skill
```

این فرمان آخرین نسخه Skill را از GitHub دریافت می‌کند و امکان انتخاب محیط‌های ایجنت مقصد را برای نصب در اختیار شما قرار می‌دهد.

### نصب دستی

به‌عنوان روش جایگزین، Repository را Clone کنید:

```bash
git clone https://github.com/mRizvandi/maui-material3-rainbow-themes-skill.git
```

سپس پوشه Skill را در مسیر Skillهای ایجنت موردنظر کپی کنید.

برای Codex از این مسیر استفاده کنید:

```text
$CODEX_HOME/skills/maui-material3-rainbow-themes-skill
```

اگر `CODEX_HOME` تنظیم نشده است، مسیر معمول به شکل زیر است:

```text
~/.codex/skills/maui-material3-rainbow-themes-skill
```

اگر Skill جدید به‌صورت خودکار شناسایی نشد، محیط ایجنت را Reload یا Restart کنید.

## 🚀 روش استفاده

Skill را به‌صورت مستقیم فراخوانی کنید:

```text
از $maui-material3-rainbow-themes-skill استفاده کن و سیستم کامل
Theme رنگین‌کمانی را در این پروژه .NET MAUI پیاده‌سازی کن.
```

برای انجام یک کار محدود نیز می‌توانید درخواست دقیق بدهید:

```text
از $maui-material3-rainbow-themes-skill استفاده کن و رنگ‌های Hard-coded
را با Semantic Tokenهای مبتنی بر DynamicResource جایگزین کن.
```

```text
از $maui-material3-rainbow-themes-skill استفاده کن و Theme Switching،
ذخیره تنظیمات و کنتراست رنگ‌های این پروژه MAUI را بررسی کن.
```

در محیط‌هایی که شناسایی خودکار Skill را پشتیبانی می‌کنند، درخواست‌های مرتبط با Themeهای رنگین‌کمانی MAUI، رنگ‌های Semantic در Material 3 یا مهاجرت از رنگ‌های Hard-coded نیز می‌توانند Skill را فعال کنند.

## 🧠 خروجی مورد انتظار از ایجنت

در یک پیاده‌سازی کامل، ایجنت باید موارد زیر را ایجاد یا با پروژه موجود تطبیق دهد:

1. ResourceDictionaryهای رنگ برای هر هفت خانواده رنگی.
2. مجموعه مستقل Semantic Tokenها برای Light و Dark.
3. وضعیت‌های `ColorTheme` و `AppThemeMode`.
4. تغییر Theme در زمان اجرا و پشتیبانی از System mode.
5. ذخیره تنظیمات با کلیدهای:
   - `App.ColorTheme`
   - `App.ThemeMode`
6. اتصال Theme به Merged ResourceDictionaryهای MAUI.
7. استایل‌های عمومی برای Button، Label، Entry، Editor، Picker، CheckBox، Switch، Border/Card، CollectionView، Navigation و Dialog/Popup.
8. صفحه Preview/Debug برای نمایش تمام نقش‌های رنگی.
9. بررسی Build، تغییر زمان اجرا، Resource Resolution و کنتراست.

Skill باید معماری پروژه مقصد را حفظ کند و مجوز تغییر بخش‌های نامرتبط پروژه را به ایجنت نمی‌دهد.

## ♿ دسترس‌پذیری

فرایند پیاده‌سازی اهداف WCAG AA زیر را دنبال می‌کند:

- متن معمولی: حداقل **4.5:1**
- متن بزرگ: حداقل **3:1**
- عناصر مهم رابط کاربری: خوانا و قابل تشخیص

اگر یکی از ترکیب‌های رنگی مرجع برای کاربرد موردنظر مناسب نباشد، ایجنت باید مشکل را گزارش کند و نباید مقدار ازپیش‌تعریف‌شده را بدون اطلاع کاربر تغییر دهد.

## 📄 مجوز انتشار

پیش از انتشار، مجوز موردنظر خود را برای Repository انتخاب کنید. اگر مجوز MIT را انتخاب می‌کنید، فایل `LICENSE` را نیز به پروژه اضافه کنید.

## 👤 سازنده

**مهدی ریزوندی**

- GitHub: [@mRizvandi](https://github.com/mRizvandi)

</div>
