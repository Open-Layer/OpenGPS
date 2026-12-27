# ADR-0029: The app's splash screen with `expo-splash-screen`

- **Status:** Accepted
- **Date:** 2026-11-27
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The app's native splash screen was never set up. `android/` and `ios/` are generated with
`expo prebuild` without `splash` in `app.json`, and they bring Expo's template: a white background
and, on Android, a test logo. Then the app paints its own loading screen, blue `#101623` with a
spinner, while it loads the fonts and asks the platform who the person is. On opening, you see
white, then blue with the spinner, then the map (#170).

## Options considered

### `expo-splash-screen`

- For: it uses the AndroidX splash screen, which looks the same on every version of Android, and
  the iPhone one. The app decides when to remove it, so it can go from the logo to what comes next
  without the spinner screen. It is from Expo, under the MIT license, is published with each SDK
  (55.x) and asks for no permissions.
- Against: a new dependency and a native module.

### The `splash` key of `app.json`, without a package

- For: no dependencies; `prebuild` applies it with the plugin it includes.
- Against: on Android it only paints the window's background, without the attributes of Android 12
  or newer, which almost every phone has. There the system carries on with its own splash. Expo
  keeps it only for compatibility.

### A plugin of our own in `plugins/`

- For: no dependencies, and it controls Android 12+.
- Against: code of our own that repeats what `expo-splash-screen` does and has to be maintained
  with each SDK. It does not decide when the splash is removed either.

## Decision

`expo-splash-screen`, in the version of SDK 55.

- **How it looks:** background `#101623` with the OpenGPS logo, on iPhone and Android, in light and
  dark mode. The logo is the adaptive icon's (`assets/adaptive-icon.png`), which already has that
  background.
- **When it is removed:** when the app has its fonts and, if there is a saved session, the
  platform's answer about who the person is. If the platform takes more than 4 seconds, it is
  removed anyway and the app's loading screen shows, with the spinner, until it answers.

## Consequences

- For the new splash screen to reach the phones, `android/` and `ios/` have to be generated again
  and the apps built.
- When the SDK goes up, `expo-splash-screen` goes up with it.
- MIT license, from Expo.
