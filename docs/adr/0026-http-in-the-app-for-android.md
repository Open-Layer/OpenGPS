# ADR-0026: The app for Android also signs in over HTTP

- **Status:** Accepted
- **Date:** 2026-11-27
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The app asks for the platform's address: it suggests `https://` and accepts `http://` if the person
types it. The installation guide allows a platform without a domain, at
`http://SERVER-IP:3000` (`deploy/README.md`). The app for iPhone signs in to an IP that way,
because its transport security allows the local network.

Android blocks HTTP in the app built to install (`usesCleartextTraffic`, since Android 9), and
only the development version lets it through. Its network configuration cannot authorize “IP
addresses only”: it authorizes by domain name or for everything (#152).

## Options considered

### Allow HTTP, with a config plugin of our own

- For: whoever installed without a domain uses the Android app, like the iPhone one. No
  dependencies: the plugin uses `expo/config-plugins`, which already comes with `expo`.
- Against: Android also allows HTTP with a domain, and the app for iPhone does not.

### HTTPS only

- For: stricter.
- Against: whoever installed with an IP has no Android app, and the local demo can only be tried
  in the development version.

### `expo-build-properties`

- For: it is the way Expo documents.
- Against: a new dependency for a single line of the manifest.

## Decision

Allow HTTP. The plugin `apps/mobile/plugins/allow-http.js` sets
`android:usesCleartextTraffic="true"` in the app's manifest, and `app.json` registers it.

## Consequences

- The app still suggests `https://`: only whoever types it uses HTTP.
- With HTTP the session cookie travels unencrypted. It is the same on the web app with that
  installation.
- If installations without a domain are retired, the plugin is deleted.
