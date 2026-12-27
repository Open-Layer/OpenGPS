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
| [0001](0001-licencia.md) | License of the project | Accepted |
| [0002](0002-importar-codigo-existente.md) | Importing the existing code of the platform | Accepted |
| [0003](0003-versiones-y-releases.md) | Versions, releases and images | Accepted, partly superseded by 0008 and 0038 |
| [0004](0004-actualizar-desde-la-consola.md) | Updating from the console | Accepted, partly superseded by 0008 and 0009 |
| [0005](0005-formas-de-instalar.md) | Ways of installing | Accepted, partly superseded by 0006, 0009 and 0011 |
| [0006](0006-variables-de-instalacion.md) | Installation variables, only the ones that are needed | Accepted, partly superseded by 0012 |
| [0007](0007-forma-de-trabajo-segun-la-plataforma.md) | Way of working according to the platform that exists | Accepted, partly superseded by 0037 |
| [0008](0008-version-en-el-compose.md) | The version of an installation goes in its compose file | Accepted, partly superseded by 0009 |
| [0009](0009-la-plataforma-restaura.md) | The platform restores the backups | Accepted |
| [0010](0010-ajustes-solo-en-la-consola.md) | What is set in the console is not an environment variable | Accepted |
| [0011](0011-las-0.1.x-ya-no-se-migran.md) | The 0.1.x installations are no longer migrated when updating | Accepted |
| [0012](0012-una-sola-direccion.md) | A single address for the web app and the apps | Accepted |
| [0013](0013-entrar-con-otro-servicio-desde-la-app.md) | Signing in with another service from the mobile app | Accepted, partly superseded by 0014 |
| [0014](0014-confirmar-antes-de-volver-a-la-app.md) | Confirming in the platform before going back to the app | Accepted |
| [0015](0015-expo-55-y-su-auditoria.md) | The app for iPhone on Expo SDK 55, and the advisories of its audit | Accepted |
| [0016](0016-mapa-de-la-app-con-maplibre.md) | The map of the app for iPhone, with MapLibre React Native | Accepted |
| [0017](0017-sesion-de-la-app-en-el-llavero.md) | The session of the app for iPhone, with the cookie in the keychain | Accepted |
| [0018](0018-identificador-de-la-app.md) | The identifier of the app for iPhone, `dev.opengps.app` | Accepted |
| [0019](0019-desbloquear-la-app-con-face-id.md) | Unlocking the app for iPhone with Face ID, with `expo-local-authentication` | Superseded by 0021 |
| [0020](0020-passkeys.md) | Passkeys in the web app and the apps, with the plugin of better-auth | Accepted |
| [0021](0021-quitar-el-bloqueo-con-face-id.md) | Removing the Face ID lock of the app: passkeys replace it | Accepted |
| [0022](0022-nombre-de-la-plataforma-en-la-consola.md) | The name of the platform, in the console | Accepted |
| [0023](0023-crear-passkeys-desde-la-app.md) | Creating passkeys from the app, by signing in again in the system window | Accepted, partly superseded by 0024 |
| [0024](0024-administrar-passkeys-desde-la-app.md) | Managing passkeys from the app with its own session | Accepted |
| [0025](0025-la-sesion-no-queda-en-el-navegador.md) | The session does not stay in the browser when going back to the app | Accepted |
| [0026](0026-http-en-la-app-para-android.md) | The app for Android also signs in over HTTP | Accepted |
| [0027](0027-compartir-archivos-con-expo-sharing.md) | Sharing files from the app with `expo-sharing` | Accepted |
| [0028](0028-cambiar-la-contrasena.md) | Changing the password from inside | Accepted |
| [0029](0029-pantalla-de-arranque-con-expo-splash-screen.md) | Splash screen of the app with `expo-splash-screen` | Accepted |
| [0030](0030-publicar-las-apps.md) | Publishing the apps on Google Play and the App Store | Accepted, partly superseded by 0037 |
| [0031](0031-sitio-publico.md) | Public site in `apps/site`, with Vite + React and GitHub Pages | Accepted, partly superseded by 0032 and 0038 |
| [0032](0032-el-sitio-cae-en-ingles.md) | The public site falls back to English | Accepted |
| [0033](0033-enlaces-a-las-apps.md) | Links to the apps in the stores | Accepted, partly superseded by 0034 and 0037 |
| [0034](0034-enlaces-de-las-apps-de-fabrica.md) | The links of the official apps come built in | Accepted |
| [0035](0035-markdown-de-la-documentacion.md) | The documentation is read with `marked` | Accepted |
| [0036](0036-push-con-el-servicio-de-expo.md) | Push notifications go through the service of Expo | Accepted |
| [0037](0037-repository-layout.md) | The repository follows the layout of the Open-Layer projects | Accepted |
| [0038](0038-repository-and-registry-in-open-layer.md) | The project is published from Open-Layer | Accepted |
