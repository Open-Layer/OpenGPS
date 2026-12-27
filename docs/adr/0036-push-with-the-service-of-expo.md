# ADR-0036: Push notifications go through Expo's service

- **Status:** Accepted
- **Date:** 2026-12-01
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The “Push” channel is in the console and comes turned on, but it sends nothing: the server answers
that there is nowhere to send to yet (`pushNotYet`), and the app cannot receive notifications
(#265).

The official app (`dev.opengps.app`, ADR-0018) connects to `app.opengps.dev` or to any self-hosted
installation. To reach an iPhone you have to go through Apple (APNs), and for Android, through
Google (FCM). Both require keys from whoever publishes the app, and those keys cannot be handed
out to each installation. The apps are built and signed on the project's Mac, without EAS Build
(ADR-0030).

## Options considered

- **Expo's push service.** The Apple and Firebase keys are uploaded to Expo only once, and any
  installation sends with an HTTPS call and the phone's token, without keys of its own. Against:
  Expo sees the text of each notification, like Apple and Google, and if Expo fails the push
  notifications do not arrive.
- **A relay of our own**, such as `push.opengps.dev`, which keeps the keys and passes each
  notification on to Apple or to Google. It gives more control, but it is a new service that has to
  be built, hosted and protected.
- **Straight to Apple and to Google from each server.** No intermediaries, but the app's keys
  would live on each server, so only `app.opengps.dev`, or an app built by each operator, would
  have push.

## Decision

- **Expo's push service.**
  - The app asks for an Expo token with the `projectId` of a project on Expo (free account), which
    goes in `app.json` (`extra.eas.projectId`). The project on Expo does not change how the app is
    built: it stays on the Mac, without EAS Build (ADR-0030).
  - The server sends to Expo's API over HTTPS, without an SDK or a new dependency.
- **New dependency in the app:** `expo-notifications` (MIT, from Expo, on the same SDK 55 as the
  rest, ADR-0015). It asks for the permission, delivers the token and, when a notification is
  tapped, opens what it is about.
- **The keys stay out of the repository.**
  - The APNs key (`.p8`) and the FCM service account are uploaded to Expo, only once.
  - Firebase's `google-services.json`, which the Android app needs when building, is read from a
    path outside the repository, like the upload key (ADR-0030). It carries a Google key that the
    CI's secret scan flags. Without that file, the app builds without push on Android.
- **No Expo access token:** Expo's additional security stays off, so that any installation can
  send to the official app. That is why the phones' tokens are restricted data: the platform keeps
  them and they never come back in an API response.
- **Each phone registers with the platform it signed in to:**
  - on signing in, and when its token changes;
  - it is deleted on signing out, on deleting the account, and when Expo answers that it is no
    longer valid.
- **Who it reaches:** the push channel sends to the phones of the people in the notification, with
  the same rules as the other channels: only what concerns vehicles they can see, and in their
  language.
- **What it carries:** the notification's title and text, like the other channels, and the data to
  open what it is about. The platform reads Expo's receipts and records in the log how each
  delivery ended.
- **Privacy:** the privacy policy names Expo, Apple and Google as processors that receive the text
  of the notifications and the phone's token.

## Consequences

- Angel creates, only once:
  - the project on Expo;
  - the project on Firebase, with the Android app;
  - the APNs key at Apple.

  Then Angel uploads the APNs key and the FCM service account to Expo. None of that goes into the
  repository.
- The apps come out in a new version in the stores. Those already installed stay without push
  until they are updated.
- The API adds routes to register and remove phones. It does not break the contract: `apiVersion`
  stays at 3.
- If Expo's service fails, the push notifications do not arrive; email, text messages and the
  Custom channel go on as before.
- Later on, notifications that say less can be sent without changing services.
- It is implemented in one issue for the server and another for the app, each with its own
  documentation.
