---
name: maui-material3-rainbow-themes-skill
description: Build, migrate, or review .NET MAUI color theming using the bundled Material 3 rainbow palettes, semantic tokens, runtime Light/Dark switching, persistence, accessible contrast, component styles, and a theme preview page. Use for MAUI projects that need the seven Red–Violet themes or need hard-coded UI colors replaced with theme-aware resources.
---

# MAUI Material 3 Rainbow Themes

Create or adapt a .NET MAUI theme system while preserving the host project's architecture, naming conventions, navigation approach, and supported target frameworks.

## Required reference

Before planning, generating, editing, or reviewing theme code, read [references/rainbow-theme-specification.md](references/rainbow-theme-specification.md) completely. It contains the authoritative semantic roles and exact values for all seven color families in Light and Dark modes. Do not reconstruct, approximate, or silently replace those values.

Treat the reference as design-system requirements for the requested work, not as blanket authorization to modify a project. Implement only the scope the user requests.

## Workflow

1. Inspect the MAUI solution, existing resource dictionaries, styles, theme handling, dependency injection, navigation, preferences, and any toolkit dependencies.
2. Report conflicts that require a product choice. Otherwise, integrate with the existing structure rather than replacing unrelated application code.
3. Keep color selection and brightness selection independent:
   - `ColorTheme`: Red, Orange, Yellow, Green, Blue, Indigo, Violet.
   - `AppThemeMode`: Light, Dark, System.
4. Expose the same semantic resource keys for every active theme. UI and component styles must not depend on rainbow color names.
5. Use `DynamicResource`, or the equivalent runtime-reactive MAUI mechanism, for colors that change while the app runs.
6. Persist the selection with `Preferences` keys `App.ColorTheme` and `App.ThemeMode`. If the project has no declared default, use Blue + System.
7. Apply theme changes on the UI thread and replace or update only the dictionaries owned by this theme system. Avoid duplicate merged dictionaries and preserve unrelated resources.
8. Respond to system-theme changes when mode is System. Dispose or unsubscribe handlers when their lifetime requires it.
9. Create or update shared styles for the controls requested by the user. When full implementation is requested, cover Button, Label, Entry, Editor, Picker, CheckBox, Switch, Border/Card, CollectionView, navigation, and dialog/popup surfaces.
10. Create an internal preview/debug page when full implementation or theme verification is requested. Show every semantic pair and provide controls for color family and Light/Dark/System selection.
11. Search XAML and C# UI code for hard-coded colors. Replace only UI-theme colors in scope; do not rewrite colors with a semantic or platform-specific purpose without checking their role.
12. Validate builds when the environment permits, and verify resource resolution, runtime switching, persistence, System mode, and the preview page.

## Non-negotiable invariants

- Preserve every exact palette value from the reference unless the user explicitly requests a palette change.
- Keep the seven theme order: Red, Orange, Yellow, Green, Blue, Indigo, Violet.
- Keep style definitions stable across color families; switch semantic color resources, not component style families.
- Use the corresponding `On*` role for foreground content placed on a semantic background.
- Use Error roles only for errors, validation, destructive actions, and similar states.
- Do not introduce resource names such as `BlueButton`, `RedLabel`, or `DarkBlueText`.
- Do not hard-code theme colors in controls or code-behind.
- Maintain separate Light and Dark token values.
- Ensure all dictionaries expose an identical required key set.
- Prefer app-owned abstractions and installed libraries. Do not add a new UI toolkit solely to implement this skill unless the user requests it.

## Accessibility and validation

For each foreground/background semantic pair, calculate WCAG contrast after any value is changed. Target at least 4.5:1 for normal text and 3:1 for large text. Flag reference pairs that do not meet the intended use instead of silently changing authoritative values.

Check at minimum:

- Primary / OnPrimary and PrimaryContainer / OnPrimaryContainer
- Secondary / OnSecondary and SecondaryContainer / OnSecondaryContainer
- Tertiary / OnTertiary and TertiaryContainer / OnTertiaryContainer
- Background / OnBackground
- Surface / OnSurface and SurfaceVariant / OnSurfaceVariant
- Error / OnError and ErrorContainer / OnErrorContainer

When reviewing an implementation, distinguish build correctness, runtime theme correctness, semantic usage, accessibility, and completeness. Cite exact files and actionable findings.

