# ADR-0018: The identifier of the app for iPhone, `dev.opengps.app`

- **Status:** Accepted
- **Date:** 2026-11-26
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

Apple recognizes each app by its identifier (bundle ID), which cannot be changed once the app
is published. It is written with a domain of whoever publishes it, reversed. The project's
domain is `opengps.dev`: the app already suggests `app.opengps.dev` as the platform. The app
said `org.opengps.mobile`, a domain that is not the project's.

## Options considered

### `dev.opengps.app`

- For: short, from the project's domain, and it works just as well as the package of the
  Android app.

### `dev.opengps.mobile`

- For: also from the domain.
- Against: “mobile” names the repository's folder, not the app.

### `io.github.afigueroahn.opengps`

- For: it does not depend on a domain.
- Against: it ties the app to a personal GitHub account.

## Decision

`dev.opengps.app`, in `ios.bundleIdentifier` of `apps/mobile/app.json`.

## Consequences

- The app's address for coming back from another service is still `opengps://` (ADR-0013).
- Publishing it on the App Store asks for registering this identifier in the project's Apple
  Developer account.
