# ADR-0020: Passkeys on the web and in the apps, with the better-auth plugin

- **Status:** Accepted
- **Date:** 2026-11-27
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The aim is to sign in with passkeys (FIDO2/WebAuthn) on the web and in the apps: Face ID,
Touch ID, Windows Hello, a fingerprint or a physical key, and also from another phone with a
QR code. They have to live alongside email and password, Google and Apple, and work in
self-hosted installations, each with its own domain (#122).

What the passkeys of each installation ask for:

- A passkey is tied to the RP ID, the platform's domain. WebAuthn requires HTTPS and a domain
  name; `localhost` is valid for development.
- On iOS, native passkeys require the domain in the app's Associated Domains, written when it
  is built. A single app cannot list the domains of every installation.
- The system's browser (`ASWebAuthenticationSession`, Custom Tabs) does WebAuthn with the
  platform's own origin, on any domain with HTTPS.

## Options considered

### better-auth's passkey plugin, and the system's browser in the apps

- For: the session a passkey opens is the same as always, with the same lifetime and the
  same sign-out. The plugin goes in the same version as the session library and relies on
  SimpleWebAuthn, with no cryptography of our own. In the apps it works with any domain,
  reusing the one-time pass of ADR-0013 and ADR-0014.
- Against: in the app a browser sheet opens instead of a system button. It adds two
  dependencies.

### The same plugin, with native passkeys in the apps

- For: in the app it looks native.
- Against: on iOS it only works with domains written into the app and asks for Apple's paid
  account. The first option is needed anyway for the other domains.

### SimpleWebAuthn directly, without the plugin

- For: full control of the table and the routes.
- Against: creating the session by hand and maintaining what the plugin already does and
  tests.

## Decision

The `@better-auth/passkey` plugin, in the session library's version, and the system's
browser in the apps.

- **Where there are passkeys** (`apps/server/src/core/passkeys.ts`): the RP ID is the domain
  of `PUBLIC_URL` and the origin, `PUBLIC_URL`. With HTTP or an IP there are none:
  `GET /api/config` says `passkeys: false` and the API does not let `/api/auth/passkey/*`
  through.
- **Switch:** passkeys come turned on, and the console can turn them off (`passkeysEnabled`
  in the general settings).
- **What each passkey asks for:** it has to be discoverable, to sign in without typing the
  email, and it asks for Face ID, a fingerprint or a PIN every time: it replaces the
  password.
- **What is stored:** in the `auth.passkey` table, only the public key and its data. They
  are deleted with the account.
- **Registering a passkey:** it asks for a session less than a day old, like deleting the
  account.
- **How each person signed in:** the console shows it as `passkey`.
- **Web:** it uses `@simplewebauthn/browser` (second delivery, #124).
- **Apps:** they sign in through the system's browser (third delivery, #125).

## Consequences

- An installation that changes its domain leaves its people's passkeys unusable. They sign
  in with their password or with another service and create new ones.
- Native passkeys in the apps can be added later only for the official domain, with their
  own decision.
- MIT licenses: `@better-auth/passkey` (better-auth) and SimpleWebAuthn.
