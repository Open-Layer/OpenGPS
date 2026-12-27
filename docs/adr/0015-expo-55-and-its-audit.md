# ADR-0015: The app for iPhone on Expo SDK 55, and the advisories of its audit

- **Status:** Accepted
- **Date:** 2026-11-26
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The app for iPhone is made with Expo (ADR-0002). It is built and tested on a 2019 Intel
MacBook Pro that cannot go past macOS 15, and there the newest Xcode is 26.3. Expo SDK 56 and
later ask for Xcode 26.4, which needs macOS 26.

Expo 55 is already at its last version (55.0.32), and the dependency audit the CI requires
finds five advisories in packages it brings:

| Package | Version | Advisory | Where it runs | Fixed in |
|---|---|---|---|---|
| `zod` | 3.25.76 | GHSA-mrhx-c7xc-m3w5 (high) | `@expo/cli`, on the developer's computer | 4.6.6 |
| `glob` | 13.0.7 | GHSA-3g3m-2fjr-6pw4 (moderate) | `@expo/fingerprint`, same | 14.0.2 |
| `minimatch` | 10.2.6 | GHSA-g3hv-75wg-m249 (moderate) | `@expo/fingerprint`, same | 11.0.1 |
| `decode-uri-component` | 0.2.2 | GHSA-qr28-fpjm-wq7f (high) and GHSA-vcc3-ghjq-m6fr (moderate) | `query-string` 7 from `expo-router`, inside the app | 0.5.1 |

## Options considered

### Expo SDK 55; force the fixed versions Expo can take and exclude the rest

- For: it is built and tested in this Mac's simulator, with no new services.
- Against: three packages of Expo's tools run with a major version higher than the one they
  ask for, and two advisories stay excluded.

### Expo SDK 55, excluding the five advisories

- For: simpler.
- Against: it fixes nothing.

### Expo SDK 58, built in the cloud (EAS Build) or on another Mac with macOS 26

- For: no advisories: `expo-router` 58 no longer uses `query-string`.
- Against: it adds a provider and an account, or asks for another Mac, and the app can no
  longer be tested in this Mac's simulator.

## Decision

Expo SDK 55. In `pnpm-workspace.yaml`:

- `overrides` forces `zod` 4.6.6, `glob` 14.0.2 and `minimatch` 11.0.1 or newer. Only Expo's
  tools use them; it was checked that `expo config`, `expo export` and the app in the
  simulator still work.
- `auditConfig.ignoreGhsas` excludes the two advisories of `decode-uri-component`. Its fixed
  version is only published as an ES module, and `query-string` 7 loads it with `require`, so
  forcing it breaks the app.

## Consequences

- Inside the app, a malformed address the app reads, such as an `opengps://` link, could
  leave it stuck for a while. It does not expose data.
- The CI warns again about any new vulnerability, in the app too.
- When moving up to a newer SDK, the `overrides` and the exclusions are removed. Moving up
  asks for building in the cloud or on another Mac, and that is a separate decision.
