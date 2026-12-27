# ADR-0033: Links to the apps in the stores

- **Status:** Accepted. Superseded by ADR-0034 in one point: the links of the official apps come
  built in. Superseded by ADR-0037 in another: the stores' logos are in `docs/brand/`
- **Date:** 2026-11-28
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The apps for iPhone and Android are ready for the stores (ADR-0030), but neither the web app nor
the public site says that they exist or where to get them. Their links are only known when each
store publishes the app, and it has to be possible to set them without changing the code (#206,
#207).

## Options considered

### Where the links are written

- **In the console** (Settings → General), like the legal details. For: they are changed without a
  PR or a new version. Against: each installation sets them on its own.
- **In the code.** For: they apply to every installation. Against: changing them takes a PR and a
  version.

### Where they show on the web app

- **On signing in and on creating an account**: that is where whoever does not have the app yet
  arrives.
- **In the account's menu or in the profile**: whoever already uses the web app sees it.

### Where the site takes them from

- **From `app.opengps.dev`**, when building: the same ones that are written in its console.
  Against: the site depends on the platform answering.
- **Fixed in the site's code.** Against: a PR every time they change.

### What shows without a link

- **The buttons with “Coming soon”**, without a link: they announce the apps right away.
- **Nothing**, until there is a link.

## Decision

- **Console:** Settings → General has the “Mobile apps” card, with the link on the App Store
  (`appStoreUrl`) and the link on Google Play (`googlePlayUrl`).
  - They are optional.
  - They only accept `https` addresses of `apps.apple.com` and of `play.google.com`, respectively.
- **Public configuration:** `GET /api/config` returns them in `apps: { appStore, googlePlay }`,
  with `null` where there is no link. An earlier platform does not send `apps`.
- **Web app:** the sign-in and sign-up pages show the App Store and Google Play buttons, under the
  form.
- **Site:** when building, it takes the links from `app.opengps.dev/api/config`, as it takes the
  GitHub stars, and they are updated with the daily publication. It shows the buttons on the home
  page and in the apps section.
- **Without a link,** the button says “Coming soon” and leads nowhere. On the site the same
  happens if the platform does not answer, and the build does not fail.

## Consequences

- When a store publishes the app, it is enough to write its link in the console of
  `app.opengps.dev`: the web app shows it right away, and the site, in its next publication.
- A self-hosted installation shows “Coming soon” until its owner writes the links of the apps,
  which are the same for every installation.
- The stores' logos live in `packages/shared/brand/`, so that the web app and the site use them
  without copying them.
