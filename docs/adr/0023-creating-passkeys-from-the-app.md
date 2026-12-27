# ADR-0023: Creating passkeys from the app: signing in again in the system window

- **Status:** Accepted. Superseded by ADR-0024 in one point: passkeys are also viewed, renamed and deleted in the app
- **Date:** 2026-11-27
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

Passkeys were created only on the web; the app only signed in with one already created
(ADR-0020). Creating them from the app has three conditions (#140):

- They are created in the system's sign-in window, as when signing in, because native
  passkeys do not work with the domains of self-hosted installations.
- That window does not have the app's session, which lives in its keychain (ADR-0017).
- Creating a passkey asks for a fresh session, less than a day old, so that an old or
  stolen session does not add a permanent way to sign in. The app's lasts 30 days and is
  almost always more than a day old.

## Options considered

### Sign in again in the system window

- For: it keeps the session fresh, does not touch the platform and works for any account.
- Against: the person signs in again, although with the autofill and Face ID of iOS it is a
  few taps.

### Pass the app's session to the window with a pass

- For: on the first day after signing in to the app, there is no need to sign in again.
- Against: after that it ends up the same as the first option, and it adds a route that
  takes the app's session to the browser.

### A pass that opens a new session

- For: there is never a need to sign in again.
- Against: whoever has the phone with the app open adds a passkey without knowing the
  password. The protection of the fresh session is lost.

## Decision

Sign in again in the system window.

- **The button:** the app has “Create a passkey” in Account, if the platform says it can be
  done (`passkeysFromApp`).
- **The window:** it opens `/app-passkey` in ephemeral mode, without the app's session or
  the browser's.
- **The page:** without a session, it leads to signing in the usual ways and comes back. Once
  signed in, it creates the passkey with a name that can be changed. Then it ends that browser
  session and goes back to `opengps://passkey?created=1`, or to `?error=` with the reason
  (`access_denied`, `unavailable`).
- **The platform** only adds `passkeysFromApp` to `GET /api/config`. An earlier platform does
  not have the page, and without that flag the app does not offer the button.

## Consequences

- The app's session does not change, and the browser's is not left open.
- Viewing, renaming or deleting passkeys is still a matter for the web.
