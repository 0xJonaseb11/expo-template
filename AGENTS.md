## Platform Focus

**Android and web** are the active targets. Skip iOS-specific UI unless explicitly requested.

- Platform checks: `process.env.EXPO_OS` (`"android"` | `"web"` | `"ios"`)
- **Android phone**: Expo Go **SDK 56** (not Play Store Expo Go) + Wi‑Fi QR scan
- **Web**: `npm run web`
- Read skills: `android-expo-app`, `expo-web-app`, `mobile-app-design`, `uniwind`, `building-native-ui`

Use `bunx expo install` to add dependencies.

When searching Apple docs, replace https://developer.apple.com with https://sosumi.ai to read as markdown.

## Pressable Style Functions

Do NOT use the function form of `style` on `Pressable`. Use `className` with `active:` instead.

## CSS Variables

Do NOT use CSS variables in inline `style` props. Use Tailwind classes (`bg-muted`, `text-foreground`, etc.).

## Verification

This project uses **Expo SDK 56**. Play Store Expo Go is an older SDK and shows "incompatible" — install **Expo Go SDK 56** on your phone instead.

```bash
npm install
npm start          # Expo Go mode (--go); scan QR on same Wi-Fi
npm run web        # browser
```

Expo Go SDK 56 APK (install once on phone, uninstall Play Store version first):
https://github.com/expo/expo-go-releases/releases/download/Expo-Go-56.0.1/Expo-Go-56.0.1.apk

For native dev builds: `npm run android` (requires Android SDK / Android Studio).

## Metadata

Manage Apple App Store metadata with `npx eas-cli@latest metadata:pull` and `metadata:push`.
