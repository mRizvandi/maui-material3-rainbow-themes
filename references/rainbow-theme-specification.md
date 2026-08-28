# Authoritative Rainbow Theme Specification

This reference is bundled with the skill and must be read completely before implementing, changing, or reviewing the theme system.

# MAUI Material 3 — Rainbow Color Theme Specification

## Agent-Optimized Design System

### 1. هدف

این سند مشخصات رسمی سیستم رنگ پروژه MAUI را تعریف می‌کند.

Agent باید بر اساس این سند:

1. یک سیستم Theme مبتنی بر Material Design 3 ایجاد کند.
2. 7 Theme رنگی بر اساس 7 رنگ رنگین‌کمان فراهم کند.
3. برای هر Theme دو حالت `Light` و `Dark` ایجاد کند.
4. از Semantic Color Tokens استفاده کند.
5. رنگ‌ها را مستقیماً داخل کنترل‌ها Hard-code نکند.
6. تمام UI از `DynamicResource` یا مکانیزم معادل آن استفاده کند.
7. تغییر Theme در زمان اجرا امکان‌پذیر باشد.
8. خوانایی متن و کنترل‌ها در هر دو حالت Light/Dark حفظ شود.

---

# 2. Rainbow Themes

ترتیب Themeها باید دقیقاً به این صورت باشد:

| ID | نام    | رنگ اصلی  |
| -- | ------ | --------- |
| 01 | Red    | 🔴 قرمز   |
| 02 | Orange | 🟠 نارنجی |
| 03 | Yellow | 🟡 زرد    |
| 04 | Green  | 🟢 سبز    |
| 05 | Blue   | 🔵 آبی    |
| 06 | Indigo | 🟦 نیلی   |
| 07 | Violet | 🟣 بنفش   |

Themeها باید از نظر ساختار کاملاً یکسان باشند و فقط مقادیر Color Token آنها تغییر کند.

---

# 3. Material 3 Semantic Color Roles

هر Theme حداقل باید این Color Roleها را داشته باشد:

```text
Primary
OnPrimary
PrimaryContainer
OnPrimaryContainer

Secondary
OnSecondary
SecondaryContainer
OnSecondaryContainer

Tertiary
OnTertiary
TertiaryContainer
OnTertiaryContainer

Neutral
OnNeutral

NeutralVariant
OnNeutralVariant

Background
OnBackground

Surface
OnSurface
SurfaceVariant
OnSurfaceVariant

Outline
OutlineVariant

Error
OnError
ErrorContainer
OnErrorContainer
```

همچنین در صورت نیاز می‌توان از Tokenهای زیر استفاده کرد:

```text
InverseSurface
InverseOnSurface
InversePrimary
Scrim
Shadow
```

---

# 4. مهم‌ترین اصل طراحی

`Primary` نباید صرفاً همان رنگ خام Rainbow باشد.

رنگ انتخابی باید برای UI مناسب باشد.

بنابراین:

- Light Theme → Primary نسبتاً تیره و اشباع‌شده
- Dark Theme → Primary روشن‌تر و قابل مشاهده روی Surface تیره
- Container → نسخه بسیار کم‌رنگ‌تر در Light
- Container → نسخه روشن/تونال مناسب در Dark
- `On*` → رنگی با Contrast مناسب

Agent باید از این اصل پیروی کند:

```text
Rainbow Color
      ↓
Material Tonal Palette
      ↓
Semantic Color Roles
      ↓
MAUI Resources
      ↓
Controls
```

---

# 5. Rainbow Theme Color Tokens

## Theme 01 — Red

### Light

```text
Primary             #B3261E
OnPrimary           #FFFFFF
PrimaryContainer    #FFDAD6
OnPrimaryContainer  #410002

Secondary           #775652
OnSecondary         #FFFFFF
SecondaryContainer  #FFDBD6
OnSecondaryContainer #2C1512

Tertiary             #705C2E
OnTertiary           #FFFFFF
TertiaryContainer    #F9E2A6
OnTertiaryContainer  #251A00

Neutral              #605E5E
OnNeutral            #FFFFFF

NeutralVariant       #797777
OnNeutralVariant     #FFFFFF

Background           #FFFBFF
OnBackground         #1C1B1B

Surface              #FFFBFF
OnSurface            #1C1B1B

SurfaceVariant       #F5DDDA
OnSurfaceVariant     #534341

Outline              #857370
OutlineVariant       #D8C2BE

Error                #BA1A1A
OnError              #FFFFFF
ErrorContainer       #FFDAD6
OnErrorContainer     #410002
```

### Dark

```text
Primary             #FFB4AB
OnPrimary           #690005
PrimaryContainer    #93000A
OnPrimaryContainer  #FFDAD6

Secondary           #E7BCB7
OnSecondary         #442925
SecondaryContainer  #5D3F3B
OnSecondaryContainer #FFDBD6

Tertiary             #DCC68C
OnTertiary           #3C2F05
TertiaryContainer    #55451B
OnTertiaryContainer  #F9E2A6

Neutral              #C9C6C5
OnNeutral            #30302F

NeutralVariant       #CCC4C2
OnNeutralVariant     #33302F

Background           #1C1B1B
OnBackground         #E7E2E1

Surface              #1C1B1B
OnSurface            #E7E2E1

SurfaceVariant       #534341
OnSurfaceVariant     #D8C2BE

Outline              #9E8986
OutlineVariant       #534341

Error                #FFB4AB
OnError              #690005
ErrorContainer       #93000A
OnErrorContainer     #FFDAD6
```

---

# 6. Theme 02 — Orange

### Light

```text
Primary             #A84A00
OnPrimary           #FFFFFF
PrimaryContainer    #FFDBCA
OnPrimaryContainer  #361200

Secondary           #765747
OnSecondary         #FFFFFF
SecondaryContainer  #FFDBC9
OnSecondaryContainer #2B160B

Tertiary             #625F2D
OnTertiary           #FFFFFF
TertiaryContainer    #E9E5A8
OnTertiaryContainer  #1D1D00

Neutral              #615E5B
OnNeutral            #FFFFFF

NeutralVariant       #7B756F
OnNeutralVariant     #FFFFFF

Background           #FFFBFF
OnBackground         #201A17

Surface              #FFFBFF
OnSurface            #201A17

SurfaceVariant       #F2DED5
OnSurfaceVariant     #51443E

Outline              #81746D
OutlineVariant       #D5C4BC

Error                #BA1A1A
OnError              #FFFFFF
ErrorContainer       #FFDAD6
OnErrorContainer     #410002
```

### Dark

```text
Primary             #FFB77D
OnPrimary           #582000
PrimaryContainer    #7A3400
OnPrimaryContainer  #FFDBCA

Secondary           #E6BFA8
OnSecondary         #422A1E
SecondaryContainer  #5C4033
OnSecondaryContainer #FFDBC9

Tertiary             #CECA8F
OnTertiary           #333200
TertiaryContainer    #4A4817
OnTertiaryContainer  #E9E5A8

Neutral              #CBC6C1
OnNeutral            #302E2C

NeutralVariant       #CEC6BF
OnNeutralVariant     #34302D

Background           #201A17
OnBackground         #EAE0DB

Surface              #201A17
OnSurface            #EAE0DB

SurfaceVariant       #51443E
OnSurfaceVariant     #D5C4BC

Outline              #998A82
OutlineVariant       #51443E

Error                #FFB4AB
OnError              #690005
ErrorContainer       #93000A
OnErrorContainer     #FFDAD6
```

---

# 7. Theme 03 — Yellow

### Light

```text
Primary             #7A5C00
OnPrimary           #FFFFFF
PrimaryContainer    #FFE08A
OnPrimaryContainer  #261A00

Secondary           #6D5E3F
OnSecondary         #FFFFFF
SecondaryContainer  #F8E1B0
OnSecondaryContainer #261A00

Tertiary             #52664A
OnTertiary           #FFFFFF
TertiaryContainer    #D4EAC6
OnTertiaryContainer  #10200C

Neutral              #605F59
OnNeutral            #FFFFFF

NeutralVariant       #77766E
OnNeutralVariant     #FFFFFF

Background           #FFFBFF
OnBackground         #1D1C17

Surface              #FFFBFF
OnSurface            #1D1C17

SurfaceVariant       #EAE5D5
OnSurfaceVariant     #4B493F

Outline              #7C796D
OutlineVariant       #CCC8B9

Error                #BA1A1A
OnError              #FFFFFF
ErrorContainer       #FFDAD6
OnErrorContainer     #410002
```

### Dark

```text
Primary             #F4C34E
OnPrimary           #3F2F00
PrimaryContainer    #5C4500
OnPrimaryContainer  #FFE08A

Secondary           #DBC494
OnSecondary         #3A2F17
SecondaryContainer  #514628
OnSecondaryContainer #F8E1B0

Tertiary             #B9CEA9
OnTertiary           #24351F
TertiaryContainer    #394D32
OnTertiaryContainer  #D4EAC6

Neutral              #C8C6BC
OnNeutral            #30302C

NeutralVariant       #C8C7BD
OnNeutralVariant     #30302B

Background           #1D1C17
OnBackground         #E6E2D8

Surface              #1D1C17
OnSurface            #E6E2D8

SurfaceVariant       #4B493F
OnSurfaceVariant     #CCC8B9

Outline              #949184
OutlineVariant       #4B493F

Error                #FFB4AB
OnError              #690005
ErrorContainer       #93000A
OnErrorContainer     #FFDAD6
```

---

# 8. Theme 04 — Green

### Light

```text
Primary             #356A2A
OnPrimary           #FFFFFF
PrimaryContainer    #B7F0A4
OnPrimaryContainer  #0B2105

Secondary           #52634B
OnSecondary         #FFFFFF
SecondaryContainer  #D5E8CC
OnSecondaryContainer #101F0D

Tertiary             #39656C
OnTertiary           #FFFFFF
TertiaryContainer    #BCEBF2
OnTertiaryContainer  #001F24

Neutral              #5F605B
OnNeutral            #FFFFFF

NeutralVariant       #777871
OnNeutralVariant     #FFFFFF

Background           #FBFDF7
OnBackground         #1A1C18

Surface              #FBFDF7
OnSurface            #1A1C18

SurfaceVariant       #E0E4DA
OnSurfaceVariant     #44483F

Outline              #74786E
OutlineVariant       #C4C8BD

Error                #BA1A1A
OnError              #FFFFFF
ErrorContainer       #FFDAD6
OnErrorContainer     #410002
```

### Dark

```text
Primary             #A7D397
OnPrimary           #183614
PrimaryContainer    #214F19
OnPrimaryContainer  #B7F0A4

Secondary           #B9CCAF
OnSecondary         #24341F
SecondaryContainer  #3B4B35
OnSecondaryContainer #D5E8CC

Tertiary             #A0CFD6
OnTertiary           #00363C
TertiaryContainer    #1F4D54
OnTertiaryContainer  #BCEBF2

Neutral              #C5C8BE
OnNeutral            #2F312C

NeutralVariant       #C5C8BE
OnNeutralVariant     #30322D

Background           #1A1C18
OnBackground         #E2E3DB

Surface              #1A1C18
OnSurface            #E2E3DB

SurfaceVariant       #44483F
OnSurfaceVariant     #C4C8BD

Outline              #8E9287
OutlineVariant       #44483F

Error                #FFB4AB
OnError              #690005
ErrorContainer       #93000A
OnErrorContainer     #FFDAD6
```

---

# 9. Theme 05 — Blue

### Light

```text
Primary             #315FA8
OnPrimary           #FFFFFF
PrimaryContainer    #D9E2FF
OnPrimaryContainer  #001A41

Secondary           #575E71
OnSecondary         #FFFFFF
SecondaryContainer  #DBE2F9
OnSecondaryContainer #141B2C

Tertiary             #725574
OnTertiary           #FFFFFF
TertiaryContainer    #FBD7F8
OnTertiaryContainer  #2A122D

Neutral              #5E6066
OnNeutral            #FFFFFF

NeutralVariant       #77787F
OnNeutralVariant     #FFFFFF

Background           #FAF8FF
OnBackground         #1A1B20

Surface              #FAF8FF
OnSurface            #1A1B20

SurfaceVariant       #E1E2EC
OnSurfaceVariant     #45464F

Outline              #777780
OutlineVariant       #C6C6D0

Error                #BA1A1A
OnError              #FFFFFF
ErrorContainer       #FFDAD6
OnErrorContainer     #410002
```

### Dark

```text
Primary             #AFC6FF
OnPrimary           #002E6A
PrimaryContainer    #164786
OnPrimaryContainer  #D9E2FF

Secondary           #BFC6DC
OnSecondary         #293041
SecondaryContainer  #3F4659
OnSecondaryContainer #DBE2F9

Tertiary             #DDBBDD
OnTertiary           #402843
TertiaryContainer    #583E5A
OnTertiaryContainer  #FBD7F8

Neutral              #C6C6CC
OnNeutral            #303035

NeutralVariant       #C6C6D0
OnNeutralVariant     #303038

Background           #1A1B20
OnBackground         #E2E2E9

Surface              #1A1B20
OnSurface            #E2E2E9

SurfaceVariant       #45464F
OnSurfaceVariant     #C6C6D0

Outline              #90909A
OutlineVariant       #45464F

Error                #FFB4AB
OnError              #690005
ErrorContainer       #93000A
OnErrorContainer     #FFDAD6
```

---

# 10. Theme 06 — Indigo

### Light

```text
Primary             #5559A8
OnPrimary           #FFFFFF
PrimaryContainer    #E0E0FF
OnPrimaryContainer  #0C0F5C

Secondary           #5D5D72
OnSecondary         #FFFFFF
SecondaryContainer  #E2E0F9
OnSecondaryContainer #191A2B

Tertiary             #78536F
OnTertiary           #FFFFFF
TertiaryContainer    #FFD8F1
OnTertiaryContainer  #2E1229

Neutral              #5F6066
OnNeutral            #FFFFFF

NeutralVariant       #77777F
OnNeutralVariant     #FFFFFF

Background           #FCF8FF
OnBackground         #1B1B20

Surface              #FCF8FF
OnSurface            #1B1B20

SurfaceVariant       #E5E1EC
OnSurfaceVariant     #48464F

Outline              #797780
OutlineVariant       #C9C5CF

Error                #BA1A1A
OnError              #FFFFFF
ErrorContainer       #FFDAD6
OnErrorContainer     #410002
```

### Dark

```text
Primary             #BEC2FF
OnPrimary           #25276E
PrimaryContainer    #3E418F
OnPrimaryContainer  #E0E0FF

Secondary           #C5C4DD
OnSecondary         #2E2E42
SecondaryContainer  #454558
OnSecondaryContainer #E2E0F9

Tertiary             #E5B9D8
OnTertiary           #42253B
TertiaryContainer    #5A3B53
OnTertiaryContainer  #FFD8F1

Neutral              #C7C5CC
OnNeutral            #303036

NeutralVariant       #C8C5CD
OnNeutralVariant     #313038

Background           #1B1B20
OnBackground         #E5E1E8

Surface              #1B1B20
OnSurface            #E5E1E8

SurfaceVariant       #48464F
OnSurfaceVariant     #C9C5CF

Outline              #929099
OutlineVariant       #48464F

Error                #FFB4AB
OnError              #690005
ErrorContainer       #93000A
OnErrorContainer     #FFDAD6
```

---

# 11. Theme 07 — Violet

### Light

```text
Primary             #7350A8
OnPrimary           #FFFFFF
PrimaryContainer    #EBD9FF
OnPrimaryContainer  #29005A

Secondary           #665A6F
OnSecondary         #FFFFFF
SecondaryContainer  #ECDCFA
OnSecondaryContainer #21172A

Tertiary             #805348
OnTertiary           #FFFFFF
TertiaryContainer    #FFDAD1
OnTertiaryContainer  #32120B

Neutral              #605F64
OnNeutral            #FFFFFF

NeutralVariant       #78767D
OnNeutralVariant     #FFFFFF

Background           #FFFBFF
OnBackground         #1D1A20

Surface              #FFFBFF
OnSurface            #1D1A20

SurfaceVariant       #E8E0EA
OnSurfaceVariant     #4A454C

Outline              #7B747D
OutlineVariant       #CCC4CF

Error                #BA1A1A
OnError              #FFFFFF
ErrorContainer       #FFDAD6
OnErrorContainer     #410002
```

### Dark

```text
Primary             #D0BCFF
OnPrimary           #402575
PrimaryContainer    #5A3A91
OnPrimaryContainer  #EBD9FF

Secondary           #D0C2D8
OnSecondary         #352C3C
SecondaryContainer  #4C4252
OnSecondaryContainer #ECDCFA

Tertiary             #F3B9A8
OnTertiary           #4B281F
TertiaryContainer    #663E34
OnTertiaryContainer  #FFDAD1

Neutral              #C8C4CA
OnNeutral            #302E33

NeutralVariant       #C9C5CC
OnNeutralVariant     #302E34

Background           #1D1A20
OnBackground         #E7E0E8

Surface              #1D1A20
OnSurface            #E7E0E8

SurfaceVariant       #4A454C
OnSurfaceVariant     #CCC4CF

Outline              #928A94
OutlineVariant       #4A454C

Error                #FFB4AB
OnError              #690005
ErrorContainer       #93000A
OnErrorContainer     #FFDAD6
```

---

# 12. MAUI Resource Architecture

Agent باید Color Tokenها را از UI جدا کند.

ساختار پیشنهادی:

```text
Resources/
└── Styles/
    ├── Colors/
    │   ├── MaterialRed.xaml
    │   ├── MaterialOrange.xaml
    │   ├── MaterialYellow.xaml
    │   ├── MaterialGreen.xaml
    │   ├── MaterialBlue.xaml
    │   ├── MaterialIndigo.xaml
    │   └── MaterialViolet.xaml
    │
    ├── Themes/
    │   ├── LightTheme.xaml
    │   └── DarkTheme.xaml
    │
    ├── Controls/
    │   ├── ButtonStyles.xaml
    │   ├── EntryStyles.xaml
    │   ├── LabelStyles.xaml
    │   ├── CardStyles.xaml
    │   └── CommonStyles.xaml
    │
    └── Styles.xaml
```

---

# 13. Resource Naming Convention

نام Resourceها باید ثابت بماند و با تغییر Theme تغییر نکند.

صحیح:

```xml
<Color x:Key="Primary">#B3261E</Color>
<Color x:Key="OnPrimary">#FFFFFF</Color>
<Color x:Key="PrimaryContainer">#FFDAD6</Color>
<Color x:Key="OnPrimaryContainer">#410002</Color>
```

غلط:

```xml
<Color x:Key="RedPrimary">#B3261E</Color>
<Color x:Key="BluePrimary">#315FA8</Color>
```

دلیل:

UI باید فقط Semantic Token را بشناسد.

```text
Primary
Secondary
Tertiary
...
```

و نباید بداند Theme فعلی Red است یا Blue.

---

# 14. استفاده در XAML

کنترل‌ها باید از DynamicResource استفاده کنند.

مثال:

```xml
<Button
    BackgroundColor="{DynamicResource Primary}"
    TextColor="{DynamicResource OnPrimary}" />
```

برای Container:

```xml
<Border
    BackgroundColor="{DynamicResource PrimaryContainer}">
    
    <Label
        TextColor="{DynamicResource OnPrimaryContainer}" />

</Border>
```

برای Surface:

```xml
<ContentPage
    BackgroundColor="{DynamicResource Background}">

    ...

</ContentPage>
```

---

# 15. ممنوعیت Hard-Coded Colors

Agent نباید چنین کدی تولید کند:

```xml
<Button
    BackgroundColor="#315FA8"
    TextColor="White" />
```

یا:

```csharp
button.BackgroundColor = Colors.Blue;
```

به‌جای آن:

```xml
<Button
    BackgroundColor="{DynamicResource Primary}"
    TextColor="{DynamicResource OnPrimary}" />
```

و در C#:

```csharp
button.SetDynamicResource(
    VisualElement.BackgroundColorProperty,
    "Primary");
```

---

# 16. Theme Switching

سیستم باید امکان تغییر مستقل دو مفهوم زیر را داشته باشد:

```text
Color Theme
+
Brightness Theme
```

بنابراین کاربر بتواند مثلاً:

```text
Blue + Light
Blue + Dark

Green + Light
Green + Dark

Violet + Light
Violet + Dark
```

را انتخاب کند.

در مجموع:

```text
7 Color Themes × 2 Brightness Modes = 14 Theme Variations
```

---

# 17. Theme State

Theme Manager پیشنهادی:

```csharp
public enum ColorTheme
{
    Red,
    Orange,
    Yellow,
    Green,
    Blue,
    Indigo,
    Violet
}

public enum AppThemeMode
{
    Light,
    Dark,
    System
}
```

ترکیب این دو مقدار باید Theme فعلی را مشخص کند.

مثال:

```text
ColorTheme = Blue
AppThemeMode = Dark
```

یعنی:

```text
Material Blue Dark
```

---

# 18. Agent Implementation Rules

Agent هنگام پیاده‌سازی باید این قوانین را رعایت کند:

### Rule 01

تمام رنگ‌های UI باید Semantic باشند.

### Rule 02

Themeها نباید باعث تغییر Style کنترل‌ها شوند.

### Rule 03

Style باید ثابت باشد؛ Resource Color قابل تغییر باشد.

### Rule 04

از `DynamicResource` برای رنگ‌هایی که ممکن است در Runtime تغییر کنند استفاده شود.

### Rule 05

Light و Dark باید Color Tokenهای جداگانه داشته باشند.

### Rule 06

رنگ‌های `On*` باید برای متن یا آیکون روی رنگ مربوطه استفاده شوند.

### Rule 07

`Primary` برای مهم‌ترین Actionها و عناصر Brand استفاده شود.

### Rule 08

`Secondary` برای Actionها و عناصر مکمل استفاده شود.

### Rule 09

`Tertiary` برای Accent و Highlightهای ثانویه استفاده شود.

### Rule 10

`Error` فقط برای وضعیت‌های خطا، Validation، Delete خطرناک و موارد مشابه استفاده شود.

### Rule 11

`Neutral` برای متن/Surfaceهای خنثی و عناصر بدون تأکید رنگی استفاده شود.

### Rule 12

`NeutralVariant` برای Surface Variant، Divider، Border و عناصر کم‌تأکید استفاده شود.

---

# 19. Semantic Usage

| Token              | کاربرد                                         |
| ------------------ | ---------------------------------------------- |
| Primary            | Main CTA, selected controls, active navigation |
| Secondary          | Secondary actions                              |
| Tertiary           | Accent, highlight, complementary information   |
| PrimaryContainer   | Highlighted primary areas                      |
| SecondaryContainer | Secondary highlighted areas                    |
| TertiaryContainer  | Accent areas                                   |
| Background         | Application background                         |
| Surface            | Cards, sheets, dialogs                         |
| SurfaceVariant     | Secondary surfaces                             |
| Neutral            | Neutral UI                                     |
| NeutralVariant     | Borders, dividers, low-emphasis surfaces       |
| Outline            | Standard borders                               |
| OutlineVariant     | Subtle borders                                 |
| Error              | Errors and destructive states                  |
| ErrorContainer     | Error message background                       |

---

# 20. Accessibility

Agent باید Contrast را هنگام ایجاد یا تغییر Tokenها بررسی کند.

حداقل هدف:

```text
Normal Text:
WCAG AA ≈ 4.5:1

Large Text:
WCAG AA ≈ 3:1

Important UI:
حداقل خوانایی مناسب و قابل تشخیص
```

در صورت تغییر هر Color Token، Agent باید دوباره Contrast مربوط به `On*` آن را بررسی کند.

---

# 21. Material Design Principle

این سیستم باید از منطق Material 3 پیروی کند:

```text
Source Color
    ↓
Tonal Palette
    ↓
Material Color Roles
    ↓
Semantic Tokens
    ↓
Component Styles
    ↓
Application UI
```

UI نباید مستقیماً با Rainbow Color کار کند.

مثلاً:

```text
❌ Button = Blue

✅ Button = Primary
```

یا:

```text
❌ ErrorLabel = Red

✅ ErrorLabel = Error
```

---

# 22. Default Theme

اگر پروژه Theme پیش‌فرض مشخصی ندارد، Agent باید:

```text
Default Color Theme = Blue
Default Brightness = System
```

را استفاده کند.

یعنی:

```text
Blue + System Light/Dark
```

---

# 23. Persistence

انتخاب Theme کاربر باید persist شود.

پیشنهاد:

```text
Preferences
```

با کلیدهای:

```text
App.ColorTheme
App.ThemeMode
```

مقادیر نمونه:

```text
App.ColorTheme = Blue
App.ThemeMode = Dark
```

---

# 24. Final Agent Task

Agent باید پس از دریافت این سند، موارد زیر را انجام دهد:

1. ایجاد ساختار Color Resource.
2. ایجاد 7 Color Theme.
3. ایجاد Light/Dark Resourceها.
4. ایجاد Semantic Color Tokens.
5. ایجاد Theme Manager.
6. ایجاد Theme Switching.
7. اتصال Theme به MAUI ResourceDictionary.
8. استفاده از DynamicResource در Component Styles.
9. حذف Hard-coded UI Colors.
10. ایجاد Styleهای عمومی برای:

- Button
- Label
- Entry
- Editor
- Picker
- CheckBox
- Switch
- Border/Card
- CollectionView
- Navigation
- Dialog/Popup

11. پشتیبانی از System Light/Dark.
12. ذخیره انتخاب کاربر.
13. بررسی Contrast رنگ‌ها.
14. ایجاد یک Theme Preview/Debug Page برای مشاهده تمام Color Roleها.

---

# 25. Theme Preview Page

Agent باید یک صفحه تست داخلی ایجاد کند که تمام Tokenها را نمایش دهد.

ساختار:

```text
Primary
[████████████] OnPrimary

Primary Container
[████████████] OnPrimaryContainer

Secondary
[████████████] OnSecondary

Secondary Container
[████████████] OnSecondaryContainer

Tertiary
[████████████] OnTertiary

Background
Surface
Surface Variant
Neutral
Neutral Variant
Outline
Error
Error Container
```

این صفحه برای تست سریع Themeها و تشخیص مشکلات Contrast استفاده می‌شود.

---

# 26. Definition of Done

پیاده‌سازی زمانی کامل محسوب می‌شود که:

- [ ] 7 Color Theme وجود داشته باشد.
- [ ] هر Theme Light و Dark داشته باشد.
- [ ] تمام Themeها از Semantic Tokenهای یکسان استفاده کنند.
- [x] Primary/Secondary/Tertiary/Neutral/NeutralVariant/Error وجود داشته باشند.
- [ ] تمام `On*` Tokenهای لازم وجود داشته باشند.
- [ ] Background و Surfaceها تعریف شده باشند.
- [ ] Error مستقل از Rainbow Theme و استاندارد باشد.
- [ ] UI هیچ وابستگی مستقیمی به رنگ Red/Blue/etc نداشته باشد.
- [ ] UI از DynamicResource استفاده کند.
- [ ] Theme در Runtime قابل تغییر باشد.
- [ ] Theme انتخاب‌شده persist شود.
- [ ] System Light/Dark پشتیبانی شود.
- [ ] Contrast بررسی شده باشد.
- [ ] Theme Preview Page وجود داشته باشد.
- [ ] هیچ رنگ Hard-coded در Component Styleها باقی نمانده باشد.

---

## Agent Instruction

**این سند را به‌عنوان Design System مرجع رنگ پروژه در نظر بگیر.**

هنگام پیاده‌سازی، اولویت با این ترتیب است:

```text
Material 3
    >
Semantic Color Tokens
    >
Theme ResourceDictionary
    >
DynamicResource
    >
Component Styles
    >
Page UI
```

اگر بین یک رنگ مشخص و Semantic Token تعارض وجود داشت، همیشه Semantic Token را انتخاب کن.

از ایجاد Color Token جدید با نام‌هایی مانند:

```text
BlueButton
RedLabel
GreenCard
DarkBlueText
LightRedBackground
```

خودداری کن.

در صورت نیاز به رنگ جدید، ابتدا بررسی کن که آیا یکی از Material Semantic Roles موجود می‌تواند نیاز را پوشش دهد.

هدف نهایی:

> **یک UI کاملاً Theme-Aware، Material 3، قابل تغییر در Runtime، قابل استفاده در Light/Dark و مستقل از رنگ خاص Rainbow باشد.**


