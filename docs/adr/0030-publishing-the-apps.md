# ADR-0030: Publishing the apps on Google Play and the App Store

- **Status:** Accepted. Superseded by ADR-0037 in one point: the listings are in `docs/app-store/`
  and `docs/play-store/`
- **Date:** 2026-11-27
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The apps for iPhone and Android work, but they are not in the stores (#175, #176). Submitting them
takes signing them with paid accounts, giving them a version, preparing each store's listing and
an account for Apple and Google to review them. Angel already has the Apple Developer Program and
Google Play Console.

## Options considered

### Where they are built and signed

- **On the project's Mac.** For: no new services; Xcode archives and Gradle generates the `.aab`.
  Against: the Intel Mac does not go past Xcode 26.3, so a new Expo SDK will require another Mac or
  the cloud (ADR-0015); and the Android upload key is left in Angel's care.
- **Expo's EAS Build.** For: it builds in the cloud, keeps the signing credentials and can submit
  to the stores. Against: a new service and a new account, the `eas-cli` dependency and the limits
  of the free plan.

### Where the materials of the listings live

- **In the repo** (`apps/mobile/store/`): versioned and reviewed in a PR. Against: the screenshots
  add up to a few MB.
- **Outside the repo:** they add no weight, but nobody reviews them and they get lost.

## Decision

- **Build and sign on the project's Mac.**
  - **iPhone:** it is signed with the paid team, which goes in `ios.appleTeamId` so that
    `expo prebuild` writes it in each new `ios/`.
  - **Android:** it is signed with an upload key that Angel creates and keeps outside the repo, and
    that Gradle reads from `~/.gradle/gradle.properties` (plugin `plugins/upload-signing.js`).
    Google Play keeps the key that signs the app for people (Play App Signing).
- **Version:** the app comes out as 1.0.0 and its version is separate from the platform's.
  `ios.buildNumber` and `android.versionCode` go up with every submission to a store.
- **Encryption:** the app declares that it only uses the system's encryption (HTTPS), so App Store
  Connect does not ask about it on every submission.
- **Listings:** in `apps/mobile/store/`, in Spanish and English, in the Navigation category.
- **Review:** Apple and Google use the account `demo@opengps.dev` on `app.opengps.dev`. Its
  password is typed only in each store's console, never in the repo.

## Consequences

- If the upload key is lost, Google Play lets you ask for another one from Play Console; the app
  stays signed with the key Google keeps.
- Uploading to the stores and publishing is done by Angel from App Store Connect and Play Console.
- When Apple requires an Xcode that this Mac cannot install, the iPhone app will have to be built
  on another Mac or in the cloud, and that decision recorded.
