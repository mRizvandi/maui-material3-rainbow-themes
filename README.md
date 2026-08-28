# 🌈 MAUI Material 3 Rainbow Themes Skill

[![skills.sh](https://skills.sh/b/mRizvandi/maui-material3-rainbow-themes-skill)](https://skills.sh/mrizvandi/maui-material3-rainbow-themes-skill/maui-material3-rainbow-themes-skill)

A reusable Codex/AI-agent skill for building a complete, theme-aware color system in .NET MAUI applications.

The skill provides seven predefined Material Design 3 color families—each with Light and Dark palettes—and guides agents through semantic resources, runtime switching, persistence, accessible contrast, shared component styles, and a theme preview page.

[فارسی](README.fa.md)

## ✨ Features

- Seven rainbow color themes in the required order:
  - Red
  - Orange
  - Yellow
  - Green
  - Blue
  - Indigo
  - Violet
- Separate Light and Dark palettes: **14 complete variations**
- 28 predefined Material 3 semantic color roles in every palette
- Stable semantic resource keys across all themes
- Runtime color-theme and brightness switching
- Light, Dark, and System brightness modes
- User preference persistence
- `DynamicResource`-based MAUI styling
- Guidance for removing hard-coded UI colors
- WCAG contrast validation workflow
- Shared styles for common MAUI controls
- Internal theme preview/debug page
- Default configuration: **Blue + System**

## 🎨 Semantic Color Roles

Every palette contains the same role set:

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

The exact predefined values are bundled in the skill and must not be approximated by the agent.

## 📀 Source Map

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

- `SKILL.md` defines when and how the skill should be used.
- `references/rainbow-theme-specification.md` contains the authoritative 7 × 2 palettes, architecture, implementation rules, accessibility targets, and definition of done.
- `agents/openai.yaml` provides Codex UI metadata and enables automatic discovery.

## 📦 Installation

### Install from skills.sh

The skill is published on [skills.sh](https://skills.sh/mrizvandi/maui-material3-rainbow-themes-skill/maui-material3-rainbow-themes-skill) and can be installed for a supported AI agent with the official Skills CLI:

```bash
npx skills add https://github.com/mRizvandi/maui-material3-rainbow-themes-skill --skill maui-material3-rainbow-themes-skill
```

The CLI downloads the current version from GitHub and lets you select the agent environments in which the skill should be installed.

### Manual installation

Alternatively, clone the repository:

```bash
git clone https://github.com/mRizvandi/maui-material3-rainbow-themes-skill.git
```

Copy the skill directory into the skills folder supported by your agent.

For Codex, place it under:

```text
$CODEX_HOME/skills/maui-material3-rainbow-themes-skill
```

If `CODEX_HOME` is not configured, the usual location is:

```text
~/.codex/skills/maui-material3-rainbow-themes-skill
```

Restart or reload the agent environment if it does not discover newly added skills automatically.

## 🚀 Usage

Invoke the skill explicitly:

```text
Use $maui-material3-rainbow-themes-skill to implement the complete
rainbow theme system in this .NET MAUI project.
```

You can also request a focused task:

```text
Use $maui-material3-rainbow-themes-skill to replace hard-coded colors
with semantic DynamicResource tokens.
```

```text
Use $maui-material3-rainbow-themes-skill to review this MAUI project's
theme switching, persistence, and color contrast.
```

When implicit skill discovery is supported, requests involving the seven MAUI rainbow themes, Material 3 semantic colors, or migration from hard-coded UI colors can activate it automatically.

## 🧠 What the Agent Produces

For a complete implementation, the agent is instructed to create or adapt:

1. Color resource dictionaries for all seven color families.
2. Independent Light/Dark semantic token sets.
3. `ColorTheme` and `AppThemeMode` state.
4. Runtime theme switching with System mode support.
5. Persistence using:
   - `App.ColorTheme`
   - `App.ThemeMode`
6. Integration with MAUI merged resource dictionaries.
7. Shared styles for Button, Label, Entry, Editor, Picker, CheckBox, Switch, Border/Card, CollectionView, navigation, and dialog/popup surfaces.
8. A preview/debug page showing every semantic role.
9. Build, runtime, resource-resolution, and contrast checks.

The skill preserves the target project's architecture and does not authorize unrelated code changes.

## ♿ Accessibility

The implementation workflow targets WCAG AA contrast:

- Normal text: at least **4.5:1**
- Large text: at least **3:1**
- Important UI: clearly readable and distinguishable

If an authoritative palette pair does not fit its intended use, the agent must report it instead of silently changing the predefined color.

## 📄 License

Add the license you want to use for this repository. If you choose MIT, include a `LICENSE` file before publishing.

## 👤 Author

**Mehdi Rizvandi**

- GitHub: [@mRizvandi](https://github.com/mRizvandi)
