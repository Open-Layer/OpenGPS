# ADR-0021: Removing the app's Face ID lock: passkeys replace it

- **Status:** Accepted
- **Date:** 2026-11-27
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

ADR-0019 locked the app for iPhone with Face ID: when opening it and when coming back after
5 minutes, with `expo-local-authentication`. Later it was decided that Face ID is for signing
in, not for unlocking: with passkeys on the web and in the apps (ADR-0020). In the app,
passkeys sign in through the system's sign-in window, which asks for Face ID itself (#125).

## Options considered

### Remove the lock in the same change that brings passkeys to the app

- For: the app is never left without Face ID, and there are not two ways of using it left
  for the person to understand.
- Against: the removal adds to the app's change.

### Remove it earlier, in a change of its own

- For: a smaller change.
- Against: the app is left without Face ID until the passkeys arrive.

### Keep the lock alongside the passkeys

- For: whoever has the app open on an unlocked phone stays protected.
- Against: two different uses of Face ID and one more native dependency to maintain.

## Decision

Remove the lock in the same change that brings passkeys to the app (#125). The switch, the
lock screen and `expo-local-authentication` go away. Since the app no longer uses Face ID
by itself, it does not ask for its permission either: `expo-secure-store` goes with
`faceIDPermission: false`. That way the system shows no Face ID prompt from the app; the one
for passkeys is the system's own.

## Consequences

- The app's session is still kept as ADR-0017 says, and the app goes straight in when
  opened, as before ADR-0019.
- Whoever wants to protect the open app depends on the iPhone's own lock.
