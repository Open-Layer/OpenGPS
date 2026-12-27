# ADR-0022: The platform's name, in the console

- **Status:** Accepted
- **Date:** 2026-11-27
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The platform's name came from the `APP_NAME` variable, which the five ways to install pass to
the platform. Dokploy writes the compose's internal name into `APP_NAME`: on `app.opengps.dev`
the platform was called `opengps-opengps-skdmgp`. That name shows on the web, in the app, in
the emails, in the notifications and in the Face ID prompt of the passkeys (ADR-0020). It has
the same origin as the sender of #112 (#132).

ADR-0010 moved to the console the settings that were changed from the environment, but the name
stayed in the environment.

## Options considered

### The name in the console, and Dokploy stops passing `APP_NAME`

- For: any installation sets its name without touching the server, like the other settings. It
  fixes Dokploy on update.
- Against: more code: the setting, its field and rebuilding the session library when it changes.

### Only Dokploy stops passing `APP_NAME`

- For: one line.
- Against: with Dokploy another name cannot be set without editing the compose.

### Another variable, `PLATFORM_NAME`, in the five ways

- For: each way still sets the name from the environment.
- Against: one more variable, and `APP_NAME` as a fallback anyway.

## Decision

The name in the console, and Dokploy stops passing `APP_NAME`.

- **Where it is changed:** “Platform name” in Settings, `appName` in the `general` section, from
  1 to 60 letters. It applies as soon as it is saved.
- **What it starts with:** with `APP_NAME`, and “OpenGPS” if it is not set. Resetting to factory
  values leaves it that way. An installation that had `APP_NAME` set does not change its name
  when updating.
- **Dokploy:** its compose does not pass `APP_NAME`. An installation with Dokploy is called
  “OpenGPS” until the owner changes it.
- **Who uses it:** the web app and the app read it from `GET /api/config`, and the emails and
  the notifications from the live configuration. The session library is rebuilt when the general
  settings are saved, so that its emails and the new passkeys take the name.

## Consequences

- Passkeys already created keep the name they had; new ones, the current one.
- `APP_NAME` is still optional in the other ways: it only gives the name it starts with.
