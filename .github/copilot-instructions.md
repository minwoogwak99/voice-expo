# Copilot Instructions for AI Agents

## Project Overview
- This is an Expo React Native project using [expo-router](https://docs.expo.dev/router/introduction) for file-based routing.
- The main app code is in the `app/` directory. Tabs and screens are organized as subfolders/files, e.g., `app/(tabs)/index.tsx` and `app/(tabs)/explore.tsx`.
- The project supports Android, iOS, and web platforms. Platform-specific code is handled via file extensions (e.g., `.ios.tsx`).

## Key Architectural Patterns
- **Navigation:** Uses `expo-router` for stack and tab navigation. Layouts are defined in `_layout.tsx` files at each level.
- **Theming:** Light/dark mode is supported via `useColorScheme` and `useThemeColor` hooks. Colors are defined in `constants/Colors.ts`.
- **Component Structure:**
  - Shared UI components are in `components/` (e.g., `HelloWave`, `ParallaxScrollView`).
  - Platform-specific UI (e.g., tab bar backgrounds, icons) is handled with `.ios.tsx` and default `.tsx` shims in `components/ui/`.
- **Animations:** Uses `react-native-reanimated` for animated components (see `components/HelloWave.tsx`).
- **Assets:** Images and fonts are in `assets/`. Font loading is handled in `app/_layout.tsx`.

## Developer Workflows
- **Start the app:** `npx expo start` (or use `npm run start`)
- **Platform targets:**
  - Android: `npm run android`
  - iOS: `npm run ios`
  - Web: `npm run web`
- **Linting:** `npm run lint`
- **Reset project:** `npm run reset-project` (moves current app code to `app-example/` and creates a fresh `app/`)

## Project Conventions
- **File-based routing:** All screens and layouts are defined by their file path in `app/`.
- **Platform-specific code:** Use `.ios.tsx` for iOS-specific components, default `.tsx` for Android/web shims.
- **Component imports:** Use `@/` alias for root imports (e.g., `@/components/HelloWave`).
- **Image assets:** Use `@2x`/`@3x` suffixes for high-DPI images in `assets/images/`.
- **Custom fonts:** Register fonts in `app/_layout.tsx` using `expo-font`.

## Integration Points
- **Navigation:** All navigation is handled by `expo-router` layouts and screens.
- **Icons:** Uses `expo-symbols` for iOS and `@expo/vector-icons` for Android/web, mapped in `components/ui/IconSymbol.*.tsx`.
- **Tab bar background:** Uses `expo-blur` for iOS blur effect, shimmed for other platforms.

## References
- See `README.md` for getting started and links to Expo documentation.
- Example screens: `app/(tabs)/index.tsx`, `app/(tabs)/explore.tsx`
- Example custom component: `components/HelloWave.tsx`
- Theming: `constants/Colors.ts`, `hooks/useThemeColor.ts`, `hooks/useColorScheme.ts`
- Project reset script: `scripts/reset-project.js`

---

**For AI agents:**
- Follow file-based routing and platform conventions.
- Prefer using or extending existing components in `components/` and `components/ui/`.
- When adding new screens, place them in the appropriate subfolder of `app/` and update navigation/layouts as needed.
- Use the provided scripts and commands for builds, linting, and resets.
