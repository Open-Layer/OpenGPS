# ADR-0014: Confirming on the platform before going back to the app

- **Status:** Accepted
- **Date:** 2026-11-26
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

With ADR-0013, on the way back from another service the platform turns the newly created
session into a one-time pass and takes the person to `opengps://oauth?token=…`, without them
doing anything else.

That leaves one case open (#103):
1. A malicious page opens `GET /api/app/oauth/start` in Safari.
2. If the person already had a session in that service and had authorized the platform, the
   service lets them through without asking.
3. A new session is created, and its pass goes to whichever app has `opengps://` registered.

The five-minute limit does not prevent it, because the session really is new.

RFC 8252 §8.6 asks that, when there is no way to check which app receives the way back,
nothing be handed over without the person stepping in, even if they had already authorized
before.

## Options considered

### Confirm on the platform

The way back leads to a page of the web app where the person confirms which account they go
back to the app with. The pass is created only then.

- For:
  - It does not depend on any service.
  - Another page cannot confirm for the person.
  - The page says which account is signing in.
- Against: each sign-in from the app adds one tap.

### Have the service always ask

When starting from the app, the platform adds to the service's address the parameter that
forces it to ask (`prompt=select_account`, `prompt=login`, `auth_type=reauthenticate`).

- For: it adds no taps.
- Against:
  - It depends on each service honoring it, and an OpenID Connect service can ignore it.
  - In the attack, one tap is enough for the person to choose their account, on a page of
    the service that looks legitimate.

### Accept it

- For: nothing changes.
- Against: the case stays open.

Two other ways out were ruled out:
- **Tying the pass to whoever started the sign-in, like PKCE.** It does not help if the page
  and the fake app belong to the same attacker.
- **Universal links.** Each installation has its own domain.

## Decision

Confirm on the platform. This replaces the point of ADR-0013 in which the way back hands
over the pass directly.

- **The way back.** If `GET /api/app/oauth` finds a session created less than five minutes
  ago, it no longer leads to the app: it leads to the web app's `/app-sign-in` page. The
  service's errors, and the lack of a session, still reach the app as before.
- **The page.** It says which account is signing in and offers “Back to the app” or
  “Cancel”.
- **The pass.** It is created only with `POST /api/app/oauth` from that page. The page then
  leads to `opengps://oauth?token=…`, and the pass follows the rules of ADR-0013.
- **Cancel.** It leads to `opengps://oauth?error=access_denied`.

## Consequences

- Each sign-in with another service from the app adds one tap. The app does not change: it
  still waits for `opengps://oauth`.
- Another page cannot create the pass for the person:
  - the web app does not let itself be shown inside another page (`frame-ancestors 'none'`);
  - a `POST` from another site does not carry the session cookie (`SameSite=Lax`);
  - the platform rejects changes that come from another origin.
- The open case still depends on the person not confirming a page they did not ask for. But
  now they have to tap “Back to the app” and also accept Safari's prompt, and the page tells
  them which account.
- `docs/API.md` documents the new route.
