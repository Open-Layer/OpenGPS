# ADR-0027: Sharing files from the app with `expo-sharing`

- **Status:** Accepted
- **Date:** 2026-11-27
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The app downloads a file from the platform and passes it to the system's share sheet in two
places: exporting the history and opening a piece of evidence of an incident. It used
`Share.share({ url })` from React Native, which accepts a file on iPhone. On Android `Share` only
shares text, so those two features did nothing.

To share a file, Android requires handing it over with a `FileProvider` and giving read permission
to the app that receives it. That is native code (#155).

## Options considered

### `expo-sharing`

- For: the same system sheet on both phones and a single path in the code. It is from Expo, under
  the MIT license, is published with each SDK (55.x) and asks for no permissions.
- Against: a new dependency and a native module.

### `expo-intent-launcher`, on Android only

- For: it opens the file directly with another app.
- Against: it is also a new dependency, it opens instead of sharing, and iPhone would still go
  another way.

### Remove exporting and opening evidence on Android

- For: no dependencies.
- Against: the Android app does less than the iPhone one; those features stay only on the web app.

## Decision

`expo-sharing`, in the version of SDK 55. `shareFile` (`apps/mobile/src/lib/api.ts`) opens the
sheet with the downloaded file and its type, which Android needs to offer the apps that open it.
Text links (sharing the location, the recovery link) stay with `Share`.

## Consequences

- The config plugin of `expo-sharing` is for receiving what other apps share, and the app does not
  register it.
- When the SDK goes up, `expo-sharing` goes up with it.
- MIT license, from Expo.
