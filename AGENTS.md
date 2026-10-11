# AGENTS.md — `@codexporer.io/expo-app-theme`

## Package Overview
Core theming infrastructure for the entire mobile codebase. Provides `ThemeProvider`, `useAppTheme()`, `AppTheme` enum (`System`, `Light`, `Dark`), and semantic theme tokens.

## Key Exports
- `ThemeProvider`: Context provider resolving active system/light/dark color scheme.
- `useAppTheme()`: Hook returning `AppThemeColors`.
- `AppTheme`: Enum (`System`, `Light`, `Dark`).
- `getLabelForAppTheme(theme)`: Returns user-facing label string (`'System'`, `'Light'`, `'Dark'`).
- `createAppTheme({ lightColors, darkColors })`: Configuration factory.
- `defaultThemeConfig`: Default semantic color tokens.

## Critical Guidelines for AI Agents
- **STRICT REPOSITORY RULE**: Always derive all UI colors (backgrounds, text, borders, placeholders, icons) from `useAppTheme()`.
- **NO HARDCODED HEX**: Never hardcode hex strings (e.g. `'#ffffff'`, `'#000000'`, `'#9ca3af'`) or `rgba(...)` in component styles or props.
- **Available Tokens**:
  - `background`: Screen background.
  - `surface` / `surfaceSecondary`: Cards, sheets, dialog surfaces.
  - `appbarBackground`: Top header bar background.
  - `text`: Primary body and heading text.
  - `placeholder`: Subtle placeholder or helper text.
  - `primary` / `accent`: Brand action colors.
  - `border`: Dividers and outlines.
  - `danger` / `error`: Destructive actions and error messages.
  - `variant`: `'light' | 'dark'` flag for third-party widgets.
