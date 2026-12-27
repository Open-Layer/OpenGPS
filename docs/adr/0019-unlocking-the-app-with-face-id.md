# ADR-0019: Unlocking the app for iPhone with Face ID, with `expo-local-authentication`

- **Status:** Superseded by ADR-0021: the app no longer locks; Face ID comes with the passkeys for signing in
- **Date:** 2026-11-26
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The app for iPhone keeps the session in the keychain (ADR-0017) and, when opened, goes
straight in. Whoever picks up the unlocked phone sees the live map, the vehicles and their
history. The aim is to be able to unlock the app with Face ID, or with Touch ID depending on
the iPhone, and with the iPhone's passcode as a fallback (#119). The library that asks for it
has to be chosen (#118).

## Options considered

### `expo-local-authentication`

- For: the app decides when it asks for Face ID (when it is opened and when coming back
  after a while). If Face ID fails, it offers the iPhone's passcode. It knows whether the
  phone has Face ID or Touch ID and whether a face or a fingerprint is saved. It brings its
  permission text (`faceIDPermission`) and works the same on Android.
- Against: it is a new dependency and a native module, so the app is rebuilt.

### `expo-secure-store` with `requireAuthentication`

- For: it is already in the app, and without Face ID the session cannot be read.
- Against: it does not offer the iPhone's passcode as a fallback. If the registered faces
  change, the session is lost. Reading it blocks the app until Face ID passes, and the app
  reads it at startup.

### A native module of our own on top of Apple's `LocalAuthentication`

- For: no third-party dependencies.
- Against: native code of our own to maintain and test on every version of iOS, to do the
  same as the first option.

## Decision

`expo-local-authentication`, in the version of Expo SDK 55. Unlocking with Face ID is a
preference of the phone, kept in the keychain and turned off to start with. Turned on, the
app asks for Face ID when it opens and when coming back to it after 5 minutes or more away
(`apps/mobile/src/lib/lock.ts`). While it is locked it draws no screen of the account.
Signing out or changing platforms turns it off.

## Consequences

- The session is still kept as ADR-0017 says. Face ID locks the app, not the cookie.
- The system's Face ID permission prompt goes in Spanish in `app.json`, also for
  `expo-secure-store`, which declares the same permission.
- MIT license, from Expo (#118).
