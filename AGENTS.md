# AGENTS.md — `@codexporer.io/expo-app-theme`

## Package Overview
Core theming infrastructure for the entire mobile codebase. Provides `<ThemeProvider />`, `useAppTheme()`, `AppTheme` enum (`System`, `Light`, `Dark`), `getLabelForAppTheme()`, `createAppTheme()`, and default semantic theme tokens.

## Peer Dependencies
All peer dependencies must be installed in consuming projects:
- `react`: `*`
- `react-native`: `*`

## Key Exports
- `ThemeProvider`: Context provider resolving active system/light/dark color scheme.
  - Props: `theme?: AppTheme` (default: `AppTheme.System`), `themeConfig: AppThemeConfig` (required), `children: React.ReactNode` (required).
  - Automatically updates when the OS appearance changes via React Native's `useColorScheme()`.
- `useAppTheme()`: Hook returning `AppThemeColors`. Throws `Error('useAppTheme must be used within a ThemeProvider')` if used outside `<ThemeProvider>`.
- `AppTheme`: Enum (`System = 'system'`, `Light = 'light'`, `Dark = 'dark'`).
- `getLabelForAppTheme(theme: AppTheme): string`: Maps `AppTheme.System` to `'System'`, `AppTheme.Light` to `'Light'`, `AppTheme.Dark` to `'Dark'`.
- `createAppTheme({ lightColors, darkColors }): AppThemeConfig`: Factory helper returning `{ lightColors, darkColors }`.
- `defaultThemeConfig: AppThemeConfig`: Default theme configuration containing `lightColors` and `darkColors`.

## Available Semantic Tokens (`AppThemeColors`)
All tokens in `AppThemeColors` are strictly typed:
- `variant`: `'light' | 'dark'` (active mode)
- `primary`: Primary brand/accent color
- `accent`: Secondary brand/highlight color
- `background`: Screen root background color
- `surface`: Surface background for cards, modals, sheets
- `surfaceSecondary`: Secondary surface/group background
- `appbarBackground`: Navigation bar and top header background
- `text`: Primary body and heading text color
- `placeholder`: Placeholder text and inactive icon color
- `border`: Border and divider stroke color
- `overlay`: Modal backdrop overlay color
- `shadow`: Elevation shadow tint color
- `inputBackground`: Text input background color
- `inputText`: Text input font color
- `info`: Informational status color
- `warning`: Warning status color
- `error`: Error status color
- `danger`: Destructive action color
- `custom`: `{ [key: string]: string; }` (extensible dictionary for custom color tokens)

## Critical Guidelines for AI Agents
- **STRICT REPOSITORY RULE**: Always derive all UI colors (backgrounds, text, borders, placeholders, icons) from `useAppTheme()`.
- **NO HARDCODED HEX**: Never hardcode hex strings (e.g. `'#ffffff'`, `'#000000'`, `'#9ca3af'`) or `rgba(...)` in component styles or props inside apps.
- **PROVIDER REQUIREMENT**: Always ensure any component using `useAppTheme()` is mounted inside `<ThemeProvider>`.
