---
name: expo-app-theme
description: Instructions and guidelines for using @codexporer.io/expo-app-theme (Expo App Theme) in React Native and Expo applications.
---

# `@codexporer.io/expo-app-theme` Skill

## Overview
`@codexporer.io/expo-app-theme` is the central design system and theming provider for React Native and Expo applications. It manages light, dark, and system themes, reacts to OS color scheme changes, and exposes semantic color tokens.

---

## Peer Dependencies

All peer dependencies must be installed in the consuming project:
- `react`: `*`
- `react-native`: `*`

---

## When to Use
- Styling all React Native components and views across the app.
- Dynamically responding to device dark mode switches.
- Providing consistent semantic tokens (`primary`, `surface`, `text`, `border`, `danger`, etc.).

---

## Required Setup
Mount `<ThemeProvider>` at the very top of your application:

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
      <RootNavigator />
    </ThemeProvider>
  );
}
```

---

## Usage Example

```tsx
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';
import { useAppTheme } from '@codexporer.io/expo-app-theme';

export function CardItem({ title }: { title: string }) {
  const theme = useAppTheme();

  return (
    <View style={[styles.card, { backgroundColor: theme.surface, borderColor: theme.border }]}>
      <Text style={[styles.title, { color: theme.text }]}>{title}</Text>
      <Text style={{ color: theme.placeholder }}>Secondary text description</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    padding: 16,
    borderRadius: 8,
    borderWidth: 1
  },
  title: {
    fontSize: 16,
    fontWeight: '600'
  }
});
```

---

## API Reference

### Enums
- **`AppTheme`**:
  - `System = 'system'`
  - `Light = 'light'`
  - `Dark = 'dark'`

### Functions & Components

#### `<ThemeProvider />`
Context provider resolving active system/light/dark color scheme. Automatically listens to system appearance changes via React Native's `useColorScheme()`.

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
| `variant` | `'light' \| 'dark'` | Active theme mode |
| `primary` | `string` | Primary brand/accent color |
| `accent` | `string` | Secondary accent highlight color |
| `background` | `string` | Screen root background |
| `surface` | `string` | Surface background for cards, modals, sheets |
| `surfaceSecondary` | `string` | Secondary surface/group background |
| `appbarBackground` | `string` | Navigation bar background |
| `text` | `string` | Primary text color |
| `placeholder` | `string` | Placeholder and inactive text |
| `border` | `string` | Border and divider stroke color |
| `overlay` | `string` | Modal backdrop color |
| `shadow` | `string` | Elevation shadow tint |
| `inputBackground` | `string` | Text field background |
| `inputText` | `string` | Text field typed text |
| `info` | `string` | Information accent |
| `warning` | `string` | Warning accent |
| `error` | `string` | Error highlight |
| `danger` | `string` | Destructive action red |
| `custom` | `{ [key: string]: string; }` | Extensible key-value dictionary for app-specific color tokens |

---

## Critical Rules & Guidelines
1. **Never Hardcode Colors**: Do not use raw hex strings like `'#000000'` or `'#ffffff'`. Always consume `useAppTheme()`.
2. **Context Requirement**: `useAppTheme()` must be called within children of `<ThemeProvider>`, otherwise an error is thrown.
