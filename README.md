# `@codexporer.io/expo-app-theme`

Dynamic theme management and theming system for Expo and React Native applications. Supports light, dark, and system themes with full TypeScript type safety and customizable color tokens.

---

## Peer Dependencies

All of the following peer dependencies must be installed in the consuming project:
- `react`: `*`
- `react-native`: `*`

---

## Installation

```bash
yarn add @codexporer.io/expo-app-theme
```

---

## Quick Start

### 1. Mount `ThemeProvider` at Application Root

Use the pre-packaged `defaultThemeConfig` or supply a custom configuration:

```tsx
import React from 'react';
import {
  ThemeProvider,
  defaultThemeConfig,
  AppTheme
} from '@codexporer.io/expo-app-theme';

export function App() {
  return (
    <ThemeProvider theme={AppTheme.System} themeConfig={defaultThemeConfig}>
      {/* App components */}
    </ThemeProvider>
  );
}
```

### 2. Custom Theme Configuration

Use `createAppTheme()` to define custom light and dark color palettes:

```tsx
import { createAppTheme, type AppThemeColors } from '@codexporer.io/expo-app-theme';

export const myThemeConfig = createAppTheme({
  lightColors: {
    variant: 'light',
    primary: '#01579B',
    accent: '#890817',
    background: '#ffffff',
    appbarBackground: '#f4f4f5',
    placeholder: '#999999',
    text: '#000000',
    border: '#383838ff',
    overlay: 'rgba(0, 0, 0, 0.4)',
    shadow: '#000000',
    surface: '#f4f4f5',
    surfaceSecondary: '#e4e4e7',
    inputBackground: '#ffffff',
    inputText: '#000000',
    info: '#01579B',
    warning: '#f59e0b',
    error: '#ef4444',
    danger: '#ef4444',
    custom: {}
  },
  darkColors: {
    variant: 'dark',
    primary: '#38bdf8',
    accent: '#ff4d6d',
    background: '#121212',
    appbarBackground: '#27272a',
    placeholder: '#999999',
    text: '#ffffff',
    border: '#afafafff',
    overlay: 'rgba(0, 0, 0, 0.6)',
    shadow: '#000000',
    surface: '#27272a',
    surfaceSecondary: '#3f3f46',
    inputBackground: '#212121ff',
    inputText: '#ffffff',
    info: '#38bdf8',
    warning: '#fbbf24',
    error: '#f87171',
    danger: '#f87171',
    custom: {}
  }
});
```

### 3. Consume Theme in Components

```tsx
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';
import { useAppTheme } from '@codexporer.io/expo-app-theme';

export function Header() {
  const theme = useAppTheme();

  return (
    <View style={[styles.header, { backgroundColor: theme.appbarBackground }]}>
      <Text style={{ color: theme.text }}>Welcome</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  header: {
    padding: 16,
  },
});
```

---

## API Reference

### `AppTheme` (Enum)
```typescript
export enum AppTheme {
  System = 'system',
  Light = 'light',
  Dark = 'dark',
}
```

### Functions & Components

#### `<ThemeProvider />`
Context provider resolving active system/light/dark color scheme. Automatically listens to system appearance changes via `useColorScheme()`.

| Prop | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `theme` | `AppTheme` | `AppTheme.System` | Selected theme mode (`System`, `Light`, or `Dark`) |
| `themeConfig` | `AppThemeConfig` | *Required* | Theme configuration containing `lightColors` and `darkColors` |
| `children` | `React.ReactNode` | *Required* | Child component tree |

#### `useAppTheme(): AppThemeColors`
Hook returning active `AppThemeColors`. Throws `Error('useAppTheme must be used within a ThemeProvider')` if invoked outside `<ThemeProvider>`.

#### `createAppTheme(config: { lightColors?: AppThemeColors; darkColors?: AppThemeColors }): AppThemeConfig`
Helper factory returning `{ lightColors, darkColors }`.

#### `defaultThemeConfig: AppThemeConfig`
Pre-packaged complete theme configuration with light and dark semantic color tokens.

#### `getLabelForAppTheme(theme: AppTheme): string`
Returns user-facing label string:
- `AppTheme.System` $\rightarrow$ `'System'`
- `AppTheme.Light` $\rightarrow$ `'Light'`
- `AppTheme.Dark` $\rightarrow$ `'Dark'`

---

### `AppThemeColors` Tokens

| Token | Type | Description |
| :--- | :--- | :--- |
| `variant` | `'light' \| 'dark'` | Active color mode variant |
| `primary` | `string` | Primary branding color |
| `accent` | `string` | Accent highlight color |
| `background` | `string` | Screen background color |
| `surface` | `string` | Card / dialog surface color |
| `surfaceSecondary` | `string` | Secondary surface background |
| `text` | `string` | Main text color |
| `border` | `string` | Border and divider stroke color |
| `placeholder` | `string` | Placeholder text and inactive icon color |
| `appbarBackground` | `string` | Navigation and top header background |
| `inputBackground` | `string` | Text input background color |
| `inputText` | `string` | Text input font color |
| `overlay` | `string` | Modal backdrop overlay color |
| `shadow` | `string` | Drop shadow color |
| `info` | `string` | Informational status color |
| `warning` | `string` | Warning status color |
| `error` | `string` | Error status color |
| `danger` | `string` | Destructive action red |
| `custom` | `{ [key: string]: string; }` | Extensible key-value dictionary for app-specific color tokens |

---

## License

MIT