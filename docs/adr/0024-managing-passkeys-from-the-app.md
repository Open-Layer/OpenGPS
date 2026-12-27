# ADR-0024: Managing passkeys from the app with its own session

- **Status:** Accepted
- **Date:** 2026-11-27
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The app for iPhone creates passkeys in the system's sign-in window, because creating them
asks for a fresh session (ADR-0023). To see the ones a person has, rename them or delete them,
they had to go to the web. The aim is to do it from the app too (#145).

Listing, renaming and deleting do not ask for a fresh session, not even on the web: the usual
session is enough. The app's lasts 30 days and is almost always more than a day old.

## Options considered

### With the app's session

- For: there is no need to sign in again or open another window. It uses the same routes as the
  web app, and the platform does not change.
- Against: whoever has the phone with the app open can delete or rename a passkey. The same
  happens on the web with an open session, and deleting one gives no other way to sign in.

### In the system window, as when creating them

- For: everything about passkeys asks for signing in again.
- Against: signing in again for something that does not ask for it. The list, renaming and
  deleting would have to be brought to the page.

## Decision

With the app's session.

- **The section:** Account has “Passkeys”, if the platform has them (`passkeys`). It shows each
  one with its name and its date; it is renamed in its row and deleted with a confirmation.
- **The routes:** the web app's, `list-user-passkeys`, `update-passkey` and `delete-passkey`
  under `/api/auth/passkey/`.
- **Creating:** as ADR-0023 says, only where the platform allows it (`passkeysFromApp`).

## Consequences

- A test of the platform makes sure that a session more than a day old lists, renames and
  deletes, and that creating still asks for a fresh one.
- This replaces the consequence of ADR-0023 that viewing, renaming or deleting stays on the web.
