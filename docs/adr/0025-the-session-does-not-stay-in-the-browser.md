# ADR-0025: The session does not stay in the browser on coming back to the app

- **Status:** Accepted
- **Date:** 2026-11-27
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The app signs in with another service and with passkeys in the system's sign-in window, and the
platform hands it the session with a one-time pass when the person confirms “Back to the app”
(ADR-0013, ADR-0014, ADR-0020). On iPhone the window is ephemeral: when it closes, it forgets its
cookies.

On Android the window is Chrome Custom Tabs, and `expo-web-browser` 55 does not open it as
ephemeral: it shares its cookies with Chrome (#149). That brings two problems:

- The session cookie stays in Chrome for 30 days. Whoever opens the web app in Chrome on that
  phone signs in without a password.
- If the person already used the web app in Chrome, “Sign in with a passkey” finds that session
  and does not ask for the passkey. The platform only gives the pass with a session less than five
  minutes old, so the app gets `no_session`.

## Options considered

### The platform deletes the browser's cookie when it gives the pass

- For: a small change in the platform and the web app, with no dependencies. On iPhone nothing
  changes.
- Against: whoever had the web app open in Chrome is signed out of the web app on signing in to the
  app with another service or with a passkey.

### Accept it and document it

- For: the platform does not change.
- Against: the app's session also stays in Chrome, within reach of whoever picks up the phone.

### A native module of our own with ephemeral Custom Tabs

- For: it behaves as on iPhone.
- Against: Kotlin code of our own to maintain on every version of Android. It requires Chrome 136
  or newer and does not work if the phone uses another browser.

## Decision

The platform deletes the browser's cookie when it gives the pass.

- **The pass.** The response of `POST /api/app/oauth` deletes (`Max-Age=0`) the platform's cookies
  that the browser brought: those that start with `gps.`, with or without `__Secure-`. The session
  is not closed: it is the one the pass hands to the app.
- **Sign in with a passkey.** With `?via=passkey`, the `/app-sign-in` page asks for the passkey even
  if the browser already has a session. That way the session is new and the platform gives the
  pass.

## Consequences

- On coming back to the app, no browser keeps the session, on iPhone or on Android.
- The old web session that Chrome had before stays open on the platform until it expires or is
  closed from the profile, although Chrome no longer has its cookie.
- Creating a passkey from the app (ADR-0023) already closed the window's session when it finished.
  On Android, that also signs the person out of the web app in Chrome if they signed in with that
  session.
