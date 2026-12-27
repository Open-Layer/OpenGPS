# ADR-0013: Signing in with another service from the mobile app

- **Status:** Accepted. Superseded by ADR-0014 in one point: the way back no longer hands over the pass without the person confirming it
- **Date:** 2026-11-26
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The platform lets people sign in and sign up with Google, GitHub, Facebook, Apple or any
OpenID Connect service its owner connects. The web app does it by taking the person to the
service's page and back: on the way back, the session library leaves the cookie in the
browser.

The mobile app keeps its own session cookie and sends it with every request. If it opens that
same round trip in the system's browser, the session stays in the browser and the app does
not receive it. A way for the session to reach the app is needed.

## Options considered

### The system's browser and a one-time pass

The app opens the system's secure sign-in window (`ASWebAuthenticationSession` on iOS) at an
address of the platform that starts the trip to the service. On the way back, the platform
turns the newly created session into a one-time code and takes the person to the app's
address (`opengps://`). The app exchanges the code for the session.

- For: it works for every service the platform has, with nothing else to set up in them or
  in the console. The person sees the service's real page. It uses a plugin the session
  library already ships (`oneTimeToken`), with no new packages on the server.
- Against: the app adds a native module (`expo-web-browser`) and is rebuilt. Another app can
  register the app's address (`opengps://`); see “Consequences”.

### Native sign-in from Apple and Google

The app uses the phone's own buttons, gets a token from the service and sends it to
`POST /api/auth/sign-in/social`.

- For: it looks and feels like part of the system, without opening any page.
- Against: only Apple and Google. It asks for a client ID for iOS in the console, the
  “Sign in with Apple” capability in the Apple Developer account and two native dependencies.

### Only email and password in the app

- For: nothing changes in the platform.
- Against: whoever signed up with a service has no password and cannot sign in to the
  app.

## Decision

The system's browser and a one-time pass.

- The platform uses the session library's `oneTimeToken` plugin: the code lasts one minute,
  is stored encrypted, works only once and cannot be requested from outside the platform.
- New route `GET /api/app/oauth/start?provider=…`: the app opens the window there, and the
  trip to the service starts in that browser. It has to be this way because the session
  library checks that the browser that comes back is the same one that left.
- New route `GET /api/app/oauth`: it is the way back the service is asked to use. If there
  is a session created less than five minutes ago, it leads to `opengps://oauth?token=…`. If
  the service returned an error, it leads to `opengps://oauth?error=…`. An older session is
  not handed over.
- The app exchanges the code with `POST /api/auth/one-time-token/verify`, which gives it back
  the session cookie.
- The app opens the browser in ephemeral mode: it does not share cookies with Safari, so the
  platform's session is not kept in the browser.
- Signing up with a service from the app follows the web app's rules: the app shows the terms
  next to the buttons and sends the version it showed (`&legalVersion=`); the platform passes
  it as `additionalData` and creates the account only if it is the current one.

## Consequences

- A page can open `GET /api/app/oauth` in the browser of someone who already has a session
  on the web. That is why the way back only hands over sessions created less than five
  minutes ago, which in practice are those of a round trip to the service the person has
  just made.
- Another app can register `opengps://`. When the OpenGPS app opens the system's secure
  window, the way back is delivered only to it, so nobody else ends up with that pass.
- One case stays open. A page can open `GET /api/app/oauth/start` in Safari, and if the
  service lets the person in without asking (they already had a session in it and had
  authorized the platform), a new session is created whose pass goes to whichever app has
  `opengps://` registered. For that, the person has to have installed an app that poses as
  OpenGPS and accept Safari's prompt before opening it. Universal links (`https://`) would
  close it completely, but each installation has its own domain and the app would have to
  know them all.
- If the service fails before coming back to the platform, the session library shows the web
  app's sign-in page inside the window; the person closes it and goes back to the app.
- `docs/API.md` documents the new route and those of `/api/auth/one-time-token/`.
- The app uses `expo-web-browser`, which Expo 55 ships.
