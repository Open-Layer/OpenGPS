# ADR-0017: The session of the app for iPhone, with the cookie in the keychain

- **Status:** Accepted
- **Date:** 2026-11-26
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The platform signs people in with a cookie from the session library, meant for the browser.
In the app for iPhone, that cookie can be kept by the system, as a browser does, or by the
app itself. The person also chooses which platform they connect to (`app.opengps.dev` or
another installation) and can change it.

## Options considered

### The app keeps the session cookie in the keychain

- For: the platform does not change, the session stays encrypted in the iPhone's keychain
  and sessions do not get mixed when changing platforms.
- Against: the app reads the `Set-Cookie` header itself.

### The session library's `bearer` plugin

- For: a token in `Authorization` is the usual thing in an app.
- Against: it changes the platform: every route would also accept a token, and that is a
  new way to sign in that has to be looked after.

### The session library's client for Expo (`@better-auth/expo`)

- For: it comes ready-made.
- Against: two new dependencies, in the platform and in the app, to do the same as the
  first option.

### Leave the cookie to the system

- For: there is nothing to write.
- Against: the cookie stays in the system's cookie store, outside the keychain, and the
  app does not decide which platform it goes to or when it is deleted.

## Decision

The app keeps the session cookie in the keychain (`expo-secure-store`) and sends it with
every request, only to the platform that gave it:

- From each `Set-Cookie` it keeps only the platform's session cookies, the ones that start
  with `gps.` (with or without `__Secure-`), and deletes the ones the platform declares
  expired (`apps/mobile/src/lib/cookies.ts`, with its tests).
- The system's cookies are not used.
- On changes (everything that is not `GET` or `HEAD`) it sends `Origin` and `Referer` with
  the platform's address, as the web app does, because the session library only accepts
  changes that come from it.
- If the platform answers 401, the app forgets the cookie and goes back to the sign-in
  screen.

## Consequences

- The platform serves the app the same as the web app. Any change in the names of its
  cookies has to reach `cookies.ts` too.
- Signing in with another service (ADR-0013) ends the same way: the app exchanges the pass
  for the cookie and keeps it in the keychain.
