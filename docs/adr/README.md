# Architecture Decision Records (ADRs)

Use ADRs to document significant architectural and technical decisions.

## Process

1. Open a decision issue describing the problem, options, trade-offs and recommendation.
2. Obtain maintainer approval before implementing the decision.
3. Record the approved decision in a numbered Markdown file, such as `0001-example-decision.md`.
4. Link the decision issue and related pull requests.
5. Preserve historical ADRs. Supersede an existing decision with a new ADR rather than rewriting its history: the status of the previous one says which ADR changes it, and in which point.

## ADR template

```markdown
# ADR-NNNN: Decision title

- **Status:** Proposed / Accepted / Rejected / Superseded by ADR-NNNN
- **Date:** YYYY-MM-DD
- **Decided by:** Name (@user)

## Context

Describe the problem, constraints and motivation, with the related issue.

## Options considered

Describe the alternatives and their trade-offs.

## Decision

Record the selected option and rationale after approval.

## Consequences

Describe benefits, risks, migration implications and limitations.
```

## Index

The issue numbers in the ADRs up to 0036 are of [afigueroahn/OpenGPS](https://github.com/afigueroahn/OpenGPS/issues?q=is%3Aissue), where the project was developed until v0.19.0.

| ADR | Decision | Status |
|---|---|---|
| [0001](0001-license.md) | License of the project | Accepted |
| [0002](0002-importing-the-existing-code.md) | Importing the existing code of the platform | Accepted |
| [0003](0003-versions-and-releases.md) | Versions, releases and images | Accepted, partly superseded by 0008 and 0038 |
| [0004](0004-updating-from-the-console.md) | Updating from the console | Accepted, partly superseded by 0008 and 0009 |
| [0005](0005-ways-of-installing.md) | Ways of installing | Accepted, partly superseded by 0006, 0009 and 0011 |
| [0006](0006-installation-variables.md) | Installation variables, only the ones that are needed | Accepted, partly superseded by 0012 |
| [0007](0007-way-of-working-according-to-the-platform.md) | Way of working according to the platform that exists | Accepted, partly superseded by 0037 |
| [0008](0008-version-in-the-compose-file.md) | The version of an installation goes in its compose file | Accepted, partly superseded by 0009 |
| [0009](0009-the-platform-restores.md) | The platform restores the backups | Accepted |
| [0010](0010-settings-only-in-the-console.md) | What is set in the console is not an environment variable | Accepted |
| [0011](0011-0.1.x-are-no-longer-migrated.md) | The 0.1.x installations are no longer migrated when updating | Accepted |
| [0012](0012-a-single-address.md) | A single address for the web app and the apps | Accepted |
| [0013](0013-signing-in-with-another-service-from-the-app.md) | Signing in with another service from the mobile app | Accepted, partly superseded by 0014 |
| [0014](0014-confirming-before-going-back-to-the-app.md) | Confirming on the platform before going back to the app | Accepted |
| [0015](0015-expo-55-and-its-audit.md) | The app for iPhone on Expo SDK 55, and the advisories of its audit | Accepted |
| [0016](0016-map-of-the-app-with-maplibre.md) | The map of the app for iPhone, with MapLibre React Native | Accepted |
| [0017](0017-session-of-the-app-in-the-keychain.md) | The session of the app for iPhone, with the cookie in the keychain | Accepted |
| [0018](0018-identifier-of-the-app.md) | The identifier of the app for iPhone, `dev.opengps.app` | Accepted |
| [0019](0019-unlocking-the-app-with-face-id.md) | Unlocking the app for iPhone with Face ID, with `expo-local-authentication` | Superseded by 0021 |
| [0020](0020-passkeys.md) | Passkeys on the web and in the apps, with the better-auth plugin | Accepted |
| [0021](0021-removing-the-face-id-lock.md) | Removing the app's Face ID lock: passkeys replace it | Accepted |
| [0022](0022-name-of-the-platform-in-the-console.md) | The platform's name, in the console | Accepted |
| [0023](0023-creating-passkeys-from-the-app.md) | Creating passkeys from the app: signing in again in the system window | Accepted, partly superseded by 0024 |
| [0024](0024-managing-passkeys-from-the-app.md) | Managing passkeys from the app with its own session | Accepted |
| [0025](0025-the-session-does-not-stay-in-the-browser.md) | The session does not stay in the browser on coming back to the app | Accepted |
| [0026](0026-http-in-the-app-for-android.md) | The app for Android also signs in over HTTP | Accepted |
| [0027](0027-sharing-files-with-expo-sharing.md) | Sharing files from the app with `expo-sharing` | Accepted |
| [0028](0028-changing-the-password.md) | Changing the password while signed in | Accepted |
| [0029](0029-splash-screen-with-expo-splash-screen.md) | The app's splash screen with `expo-splash-screen` | Accepted |
| [0030](0030-publishing-the-apps.md) | Publishing the apps on Google Play and the App Store | Accepted, partly superseded by 0037 |
| [0031](0031-public-site.md) | Public site in `apps/site`, with Vite + React and GitHub Pages | Accepted, partly superseded by 0032 and 0038 |
| [0032](0032-the-site-falls-back-to-english.md) | The public site falls back to English | Accepted |
| [0033](0033-links-to-the-apps.md) | Links to the apps in the stores | Accepted, partly superseded by 0034 and 0037 |
| [0034](0034-built-in-links-of-the-apps.md) | The links of the official apps come built in | Accepted |
| [0035](0035-markdown-of-the-documentation.md) | The documentation is read with `marked` | Accepted |
| [0036](0036-push-with-the-service-of-expo.md) | Push notifications go through Expo's service | Accepted |
| [0037](0037-repository-layout.md) | The repository follows the layout of the Open-Layer projects | Accepted |
| [0038](0038-repository-and-registry-in-open-layer.md) | The project is published from Open-Layer | Accepted |
| [0039](0039-english-as-the-language-of-the-repository.md) | English is the language of the repository | Accepted |
