# MAUI Material 3 — Rainbow Color Theme Specification

## Agent-Optimized Design System

### 1. Objective

This document defines the official color system specification for the MAUI project.

Based on this document, the Agent must:

1. Create a Theme system based on Material Design 3.
2. Provide 7 color Themes based on the 7 colors of the rainbow.
3. Create two modes, `Light` and `Dark`, for each Theme.
4. Utilize Semantic Color Tokens.
5. Avoid hard-coding colors directly inside controls.
6. Ensure all UI uses `DynamicResource` or an equivalent mechanism.
7. Enable runtime Theme switching.
8. Maintain text and control legibility in both Light and Dark modes.

---

# 2. Rainbow Themes

The order of the Themes must be exactly as follows:

| ID | Name   | Primary Color |
| -- | ------ | ------------- |
| 01 | Red    | 🔴 Red        |
| 02 | Orange | 🟠 Orange     |
| 03 | Yellow | 🟡 Yellow     |
| 04 | Green  | 🟢 Green      |
| 05 | Blue   | 🔵 Blue       |
| 06 | Indigo | 🟦 Indigo     |
| 07 | Violet | 🟣 Violet     |

The Themes must be identical in structure, with only their Color Token values varying.

---

# 3. Material 3 Semantic Color Roles

Each Theme must contain at least the following Color Roles:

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

Additionally, the following Tokens may be used as needed:

```text
InverseSurface
InverseOnSurface
InversePrimary
Scrim
Shadow
```

---

# 4. Core Design Principle

`Primary` should not merely be the raw Rainbow color.

The selected color must be appropriate for the UI.

Therefore:

- Light Theme → Relatively dark and saturated Primary
- Dark Theme → Lighter Primary, visible on dark Surface
- Container → Significantly lighter version in Light
- Container → Suitable light/tonal version in Dark
- `On*` → A color with appropriate Contrast

The Agent must adhere to this principle:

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

The Agent must decouple Color Tokens from the UI.

Suggested structure:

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

Resource keys must remain static and not change when switching Themes.

Correct:

```xml
<Color x:Key="Primary">#B3261E</Color>
<Color x:Key="OnPrimary">#FFFFFF</Color>
<Color x:Key="PrimaryContainer">#FFDAD6</Color>
<Color x:Key="OnPrimaryContainer">#410002</Color>
```

Incorrect:

```xml
<Color x:Key="RedPrimary">#B3261E</Color>
<Color x:Key="BluePrimary">#315FA8</Color>
```

Reasoning:

The UI should only reference Semantic Tokens:

```text
Primary
Secondary
Tertiary
...
```

It should be agnostic of whether the active Theme is Red or Blue.

---

# 14. XAML Usage

Controls must utilize `DynamicResource`.

Example:

```xml
<Button
    BackgroundColor="{DynamicResource Primary}"
    TextColor="{DynamicResource OnPrimary}" />
```

For Containers:

```xml
<Border
    BackgroundColor="{DynamicResource PrimaryContainer}">
    
    <Label
        TextColor="{DynamicResource OnPrimaryContainer}" />

</Border>
```

For Surfaces:

```xml
<ContentPage
    BackgroundColor="{DynamicResource Background}">

    ...

</ContentPage>
```

---

# 15. Prohibition of Hard-Coded Colors

The Agent must not produce code like:

```xml
<Button
    BackgroundColor="#315FA8"
    TextColor="White" />
```

Or:

```csharp
button.BackgroundColor = Colors.Blue;
```

Instead, use:

```xml
<Button
    BackgroundColor="{DynamicResource Primary}"
    TextColor="{DynamicResource OnPrimary}" />
```

And in C#:

```csharp
button.SetDynamicResource(
    VisualElement.BackgroundColorProperty,
    "Primary");
```

---

# 16. Theme Switching

The system must allow independent modification of the following two concepts:

```text
Color Theme
+
Brightness Theme
```

Allowing the user to select combinations such as:

```text
Blue + Light
Blue + Dark

Green + Light
Green + Dark

Violet + Light
Violet + Dark
```

In total:

```text
7 Color Themes × 2 Brightness Modes = 14 Theme Variations
```

---

# 17. Theme State

Suggested Theme Manager implementation:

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

Combining these two values determines the active Theme.

Example:

```text
ColorTheme = Blue
AppThemeMode = Dark
```

Resolves to:

```text
Material Blue Dark
```

---

# 18. Agent Implementation Rules

The Agent must follow these rules during implementation:

### Rule 01

All UI colors must be Semantic.

### Rule 02

Themes must not alter Control Styles.

### Rule 03

Styles must remain constant; Resource Colors are dynamic.

### Rule 04

Use `DynamicResource` for colors subject to Runtime changes.

### Rule 05

Light and Dark modes must have distinct Color Tokens.

### Rule 06

`On*` colors must be used for text or icons rendered on top of their respective surface color.

### Rule 07

`Primary` should be used for primary CTAs and key Brand elements.

### Rule 08

`Secondary` should be used for secondary actions and supporting UI elements.

### Rule 09

`Tertiary` should be used for secondary accents and highlights.

### Rule 10

`Error` is reserved strictly for error states, validation issues, destructive actions, etc.

### Rule 11

`Neutral` should be used for neutral text/surfaces and low-emphasis elements.

### Rule 12

`NeutralVariant` should be used for Surface Variants, Dividers, Borders, and low-priority elements.

---

# 19. Semantic Usage

| Token              | Usage                                          |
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

The Agent must verify Contrast ratios when creating or updating Tokens.

Minimum target ratios:

```text
Normal Text:
WCAG AA ≈ 4.5:1

Large Text:
WCAG AA ≈ 3:1

Important UI:
Adequate legibility and clear visibility
```

If any Color Token is updated, the Agent must recheck the Contrast for its corresponding `On*` token.

---

# 21. Material Design Principle

This system must follow the Material 3 design hierarchy:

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

The UI must not work directly with raw Rainbow Colors.

For example:

```text
❌ Button = Blue

✅ Button = Primary
```

Or:

```text
❌ ErrorLabel = Red

✅ ErrorLabel = Error
```

---

# 22. Default Theme

If no default Theme is specified for the project, the Agent must use:

```text
Default Color Theme = Blue
Default Brightness = System
```

Which resolves to:

```text
Blue + System Light/Dark
```

---

# 23. Persistence

The user's Theme selection must be persisted.

Recommendation:

```text
Preferences
```

Using keys:

```text
App.ColorTheme
App.ThemeMode
```

Sample values:

```text
App.ColorTheme = Blue
App.ThemeMode = Dark
```

---

# 24. Final Agent Task

Upon receiving this document, the Agent must perform the following:

1. Create the Color Resource structure.
2. Create the 7 Color Themes.
3. Create Light/Dark Resources.
4. Define Semantic Color Tokens.
5. Implement the Theme Manager.
6. Implement Theme Switching logic.
7. Connect Themes to MAUI ResourceDictionary.
8. Apply DynamicResource across Component Styles.
9. Remove hard-coded UI colors.
10. Create general Styles for:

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

11. Support System Light/Dark.
12. Persist user selection.
13. Verify color Contrast ratios.
14. Create a Theme Preview/Debug Page displaying all Color Roles.

---

# 25. Theme Preview Page

The Agent must create an internal test page demonstrating all Tokens.

Structure:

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

This page serves for rapid Theme testing and diagnosing Contrast issues.

---

# 26. Definition of Done

Implementation is considered complete when:

- [ ] 7 Color Themes are defined.
- [ ] Each Theme includes both Light and Dark modes.
- [ ] All Themes use identical Semantic Tokens.
- [ ] Primary/Secondary/Tertiary/Neutral/NeutralVariant/Error tokens exist.
- [ ] All required `On*` Tokens exist.
- [ ] Background and Surface colors are defined.
- [ ] Error tokens are standard and independent of the Rainbow Theme.
- [ ] UI has no direct dependency on specific color names (Red, Blue, etc.).
- [ ] UI relies on DynamicResource.
- [ ] Theme is switchable at Runtime.
- [ ] Selected Theme selection is persisted.
- [ ] System Light/Dark is supported.
- [ ] Contrast ratios are verified.
- [ ] No hard-coded colors remain in Component Styles.

---

## Agent Instruction

**Treat this document as the reference Color Design System for the project.**

During implementation, prioritize according to this hierarchy:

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

If a conflict arises between a specific color and a Semantic Token, always defer to the Semantic Token.

Avoid creating new Color Tokens with names such as:

```text
BlueButton
RedLabel
GreenCard
DarkBlueText
LightRedBackground
```

If a new color is needed, first evaluate whether an existing Material Semantic Role can cover the requirement.

Ultimate Objective:

> **Deliver a UI that is fully Theme-Aware, Material 3 compliant, switchable at Runtime, compatible with Light/Dark modes, and entirely decoupled from specific Rainbow color names.**
