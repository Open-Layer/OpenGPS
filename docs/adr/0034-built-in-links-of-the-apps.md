# ADR-0034: The links of the official apps come built in

- **Status:** Accepted
- **Date:** 2026-11-28
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

ADR-0033 left the apps' links in the console, empty by default: each installation showed “Coming
soon” until its owner wrote them. The app for Android is already on Google Play
(`https://play.google.com/store/apps/details?id=dev.opengps.app`), and it is the same for every
installation, because on opening it you choose which platform to connect to (#212).

## Options considered

- **Keep them empty by default**, as ADR-0033 says. Against: each owner has to look up and write
  the link of an app that is the same for everyone.
- **Filled with those of the official apps**, and the console can change or clear them. For: every
  installation shows them without doing anything. Against: a change in a store takes a new version
  for the built-in value, although the console can correct it sooner.

## Decision

- The links of the official apps are in `OFFICIAL_APPS`, in `packages/shared`.
  - For now: Google Play with the address above, and the App Store empty until Apple publishes the
    app.
- The platform starts with them. Settings → General → “Mobile apps” shows them already written, and
  the owner can change or clear them. “Reset” brings them back.
- Without a link, the button still says “Coming soon”. With a link, it leads to the store.
- The site uses these built-in links if `app.opengps.dev` does not answer, or if it does not send
  `apps` yet.
- Voids the point of ADR-0033 according to which an installation shows “Coming soon” until its
  owner writes the links.

## Consequences

- When Apple publishes the app, its link is added to `OFFICIAL_APPS` in a PR, and the installations
  get it with the next version. In the meantime, each owner can write it in the console.
- An installation that has saved the general settings with an empty link keeps it empty: what is
  saved takes precedence over what is built in.
