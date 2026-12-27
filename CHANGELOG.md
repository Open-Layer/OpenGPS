# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Changed

- The repository is in English (ADR-0039, #10): the README, this changelog, the API contract
  (`docs/API.md`), `deploy/README.md` and the ADRs, whose files take English names. What they say
  does not change. The documentation of `docs/es/` and `docs/en/`, the texts of the product and
  the store listings stay in Spanish and English.

## [0.20.0] - 2026-12-27

### Changed

- OpenGPS is published from [Open-Layer/OpenGPS](https://github.com/Open-Layer/OpenGPS), and its
  images from `ghcr.io/open-layer/` (ADR-0038, #8). The console looks there for new versions
  (`UPDATE_REPOSITORY`), and the installation guide, the site and the help page link to that
  repository. The versions up to 0.19.0 are still in `afigueroahn/OpenGPS`, with their images in
  `ghcr.io/afigueroahn/`.
- **An installation with 0.19.0 or earlier moves to this version by hand, only once:** its console
  still looks at the previous repository and registry, so it does not offer it. The steps are in
  “Updating” → “Move from 0.19.0 or earlier to 0.20.0”. With Dokploy and Coolify it is enough to
  change the address of the repository and deploy again.
- The repository follows the layout of the other Open-Layer projects (ADR-0037, #6). The brand
  is in `docs/brand/`, as the `@opengps/brand` package: the web app and the site use it from there,
  with no copies. The store listings are in `docs/app-store/` and `docs/play-store/`. The
  contributing guide, the security policy and the issue and PR templates are the organization's, and
  how to publish a version is in `docs/releases.md`. `docs/README.md` and `docs/adr/README.md` are
  the indexes of the documentation and of the ADRs, and `NOTICE` names Grupo EFE, S.A.

### Security

- `domutils` is updated to 4.1.2, which fixes six new advisories from the audit
  (GHSA-42h4-gpjh-8xhf, GHSA-67qx-9g9r-35qr, GHSA-qx47-vpjg-465w, GHSA-f3vc-4w2g-4762,
  GHSA-5pwf-qwq7-cwxj and GHSA-pvqx-4ghw-x6gp). It only comes in through `react-native-svg`, in the
  mobile app, in the part that reads style sheets, which the app does not use (#4).

## [0.19.0] - 2026-12-21

### Added

- Help page at `/support`, in Spanish and in English, which opens without an account: the email to
  ask for support, the most common questions, each with its guide, and where to report a bug. The
  email is the contact email of “Legal details”; without it, the page says who to ask. The sign-in
  and sign-up pages link to it, and it is the support address of the App Store listing (#283).

### Changed

- The iPhone app is called “OpenGPS: rastreo vehicular” in Spanish and “OpenGPS: vehicle tracking”
  in English on the App Store, because “OpenGPS” is already the name of another app in the store. On
  the phone's screen it still says “OpenGPS”. The subtitles and the keywords no longer repeat the
  words of the name: the subtitles are “Mapa en vivo, viajes y alertas” and “Live map, trips and
  alerts”.

### Security

- `css-what` is updated to 8.1.0, `semver` to 7.8.6 and `minimatch` to 11.0.19, which fix five new
  advisories from the audit: three in `css-what` (GHSA-4x64-245j-54h4, GHSA-2xp8-p559-r942 and
  GHSA-9j36-46c5-8qff), one in `semver` (GHSA-rfgr-cjwv-66j6) and one in `minimatch`
  (GHSA-3924-r96c-gp9w). Only the mobile app uses them, and `css-what` does not even reach it
  (#279).
- `plist` is updated to 5.2.2, which fixes an unbounded recursion when reading binary property lists
  (GHSA-rwwr-mcmf-whxp). Only the tools that generate the iPhone project use it (#281).

## [0.18.0] - 2026-12-02

### Added

- “Administration” → “Messages”: whoever has the new `messages.send` permission (“Messages”) writes
  a title and a text and sends them right away, as written, through one or more channels (email,
  SMS, push and custom), to everyone, to certain roles or to certain people of the account, with the
  picker the notifications use. Before sending, every channel is checked: if one is off, has nobody
  to reach or would go over its limit, nothing goes out and the error says which channel and why.
  The message is not kept: each delivery stays in the log with the origin `message`, and the
  activity records who sent it. The owner and the administrators have the permission; Operator and
  Viewer do not. Routes `GET /api/messages` and `POST /api/messages` (#273).
- The push channel now sends: each notification reaches the phones where the person signed in to the
  app and allowed notifications, through Expo's notification service, which passes it on to Apple or
  Google. The app registers its phone with `PUT /api/me/push` and removes it with
  `DELETE /api/me/push`; the phone is tied to the session, so signing out, or deleting the person,
  removes it. A phone that Apple or Google say no longer has the app is forgotten on its own, when
  sending or when reading the receipts every 15 minutes. The log names the person and their phone,
  never the identifier. “Test” on a push notification reaches the phones of its people. A
  notification for a group goes out together: one message per language with all its phones, in
  requests of up to 100 phones, and each one keeps its line in the log and its retries (#270). The
  privacy policy names Expo, Apple and Google (ADR-0036, #266).
- The app receives push notifications. After signing in, it explains what they are for and asks for
  the permission; if the person says no, it carries on the same and they turn them on later in
  “Account” → “Notifications on this phone”. It registers the phone with the platform on sign-in and
  when its token changes, removes it on sign-out or when changing platform, and without a network it
  tries later. With the app open the notification shows all the same; tapping it opens the vehicle
  it is about, or “Alerts” if it is a test. On Android they arrive on the “Alerts” channel, with the
  OpenGPS icon. The Android app reads Firebase's `google-services.json` from outside the repository
  (`OPENGPS_GOOGLE_SERVICES_FILE`); without it, it builds without push (ADR-0036, #267).

## [0.17.0] - 2026-12-01

### Added

- The public site has documentation, at `/es/docs/` and `/en/docs/`: an index and, for now, “What
  OpenGPS is”. It is written in Markdown in `docs/es/` and `docs/en/`, and the site turns it into
  HTML with `marked` when building. The build fails if a page is missing its version in the other
  language. The site's header and footer lead to it (ADR-0035, #219).
- The documentation adds, in “Getting started”, “Create an account” and “Add your first GPS” (#221).
- The documentation adds the section “Using the platform”, with “The live map”, “The history” and
  “Share the location” (#227), and then “Geofences”, “Alerts and events” and “Notifications” (#229).
- The documentation adds the section “Modules”, with “Anti-theft and commands”, “Driver” and
  “Diagnostics” (#233), then “Fleet”, “Maintenance” and “Fuel” (#239), and finally “Reports and
  dashboards”, “Routes and logistics” and “Integrations” (#241).
- The documentation adds the section “The apps”, with “The iPhone and Android app” (#243).
- The documentation adds the section “Managing an account”, with “Users and invitations”, “Roles and
  permissions” and “Vehicle groups” (#245), and then “Activity” and “Your profile”. The permissions
  table now fits on a phone (#247).
- The documentation adds the section “GPS devices”, with “Compatible devices” and “Set up the
  device” (#249).
- The installation guide starts moving to the documentation, in Spanish and English: “Before
  installing”, “Prepare the server” and “The variables” (#251), and then “The ways to install” and
  “After installing” (#253), and finally “Updating”, “Backups and restoring”, “Move an installation”
  and “If something does not work” (#255). `deploy/README.md` stays as a short page that leads to
  the guide. The site, the console (Updates), `README.md` and AGENTS.md point to the documentation.
- The documentation adds the section “Running the platform”, with “Accounts”, “Settings” and
  “Sign-in” (#257), and then “Notification channels”, “System notifications”, “Storage, backups and
  updates” and “The simulator and the logs” (#259).
- The documentation adds the section “Public API”, with “Public API” and “Webhooks”, in Spanish and
  English. `docs/API.md` is still the contract, with the list of its routes, and leads to them for
  the rest (#261).

### Changed

- The public site's footer says “Live GPS tracking”, and in Spanish “Rastreo GPS en vivo” (#216).
- On phones and tablets (below 1024 px), the documentation's menu comes collapsed: it shows the
  section and the title of the page, and opens when tapped. Before, it went in full above the
  article. On desktop it stays open at the side. It is a `<details>`, with no JavaScript (#235).
- On desktop, when the documentation's menu is taller than the window, it scrolls on its own, and
  its last links are reached without going down to the end of the page. It stays fixed beside the
  article, with no JavaScript (#237).

### Fixed

- In the web app, the note under the list of Alerts said that the ones with an envelope also arrive
  by email, but the list shows no envelope and an alert does not send emails by itself. Now it says
  that all of them notify in the platform and that the messages outside it (email, SMS or custom),
  and who they reach, are set up in Administration → Notifications, with a link to that section
  (#231).

### Security

- `cross-spawn` is updated to 7.1.2, which fixes command execution when launching `.bat` files on
  Windows (GHSA-ghv9-86vm-4v8m). Only the mobile app's tools use it (#225).

## [0.16.0] - 2026-11-28

### Added

- The console has, in Settings → General, the links of the app on the App Store and on Google Play.
  The sign-in and sign-up pages show the two buttons, which say “Coming soon” while there is no
  link. `GET /api/config` returns them in `apps` (ADR-0033, #206).
- The link of the app on Google Play comes built in, and the console can change it or clear it. The
  App Store one is added when Apple publishes the app. The site uses these links if
  `app.opengps.dev` does not answer or does not send them yet (ADR-0034, #212).
- The public site shows the App Store and Google Play buttons on the cover and in the apps section.
  It takes the links from `app.opengps.dev` when building; without them, they say “Coming soon”. The
  cover no longer has the “Free and open · Apache-2.0” label (ADR-0033, #207).
- On the sign-in and sign-up pages, the logo leads to `opengps.dev`, the apps' buttons have no title
  and the terms and privacy links are centered. The language is chosen with the flags of Spain and
  the United States (#210).
- The public site `opengps.dev`, in `apps/site`, in Spanish (`/es/`) and English (`/en/`). For now
  it has the home page's header, with the buttons to create an account and to see it on GitHub. Each
  page is written as HTML when building, with no JavaScript. It is not part of the platform or of
  its releases (ADR-0031, #192).
- The public site is published to GitHub Pages when a change that shows in it is merged into `main`,
  and also by hand. Addresses that do not exist show their own page, in both languages (#196).

### Changed

- The public site's header changes the language with a dropdown, which works without JavaScript, and
  shows the GitHub icon with the project's stars. The stars are read when building, and the site is
  published again once a day. If the browser speaks neither Spanish nor English, the site opens in
  English (ADR-0032, #199).
- The public site's home page has a dark cover with real screenshots of the app and the key facts:
  what the core brings, in a grid, and the history, the alerts and the anti-theft, each with its
  screenshot. The header turns dark, like the cover (#195).
- The public site's home page also shows the nine modules, each with a line that says what it is
  for; which GPS devices it works with (the 522 models the platform knows and their main brands);
  and the apps for iPhone and Android. The list of models moves from the platform to
  `packages/shared` so that the site reads it without copying it (#200).
- The public site's home page ends with how to install it on your own server (the five ways,
  updating and backups from the console), six frequently asked questions that open without
  JavaScript, a strip to get started and a footer with the links of the product, the project and the
  platform (#201).

## [0.15.1] - 2026-11-28

### Fixed

- In the web app, “Delete” deleted on the first click in the dialogs of automations, sensors,
  workshops, parts, planned routes, points of interest and dashboards. Now it asks first, in the
  same red strip that webhooks, orders and dispatches already used, and says what is lost (#183).
- In the web app, several lists deleted on the first click: removing a person, withdrawing an
  invitation, deleting a role or a group, revoking a shared link, removing an assignment or a
  document from the fleet profile, deleting a file from an order or an expiration, and removing the
  photo or the phone from the profile. Now they ask first and say what is lost, and so does “Leave
  this account”, which took away access without warning (#184).

## [0.15.0] - 2026-11-27

### Added

- The apps are built and signed for Google Play and the App Store on the project's Mac:
  `store:android` generates the `.aab` with the upload key, which stays outside the repo, and
  `store:ios` archives the iPhone app with the paid team. The app goes out as 1.0.0 and declares
  that it only uses the system's encryption (ADR-0030, #175).
- The listings of the apps on Google Play and the App Store, in Spanish and English, in
  `apps/mobile/store/`: texts, iPhone and Android screenshots, the icon and the feature graphic of
  Google Play, the notes for the review and the answers about the app's data (ADR-0030, #176).

### Changed

- The app for iPhone and Android opens with its own splash screen: the OpenGPS logo on its blue,
  instead of Expo's white sample screen. It stays in view until the app has something to show,
  without going through the spinner screen, unless the platform takes more than 4 seconds to answer
  (ADR-0029, #171).

### Fixed

- The console lets you enter the platform's legal owner and their country in Settings → General →
  “Legal details”. The terms of use and the privacy policy already used them, but there were no
  fields to enter them (#179).
- In the app, when it cannot connect to the platform, the “Change platform” button looked empty in
  light mode: its text was the same blue as the background (#173).

## [0.14.0] - 2026-11-27

### Added

- An email tells the person when their password changes, from their profile or with the “I forgot my
  password” link: when, in UTC, and how to choose another one if it was not them. It goes out in
  their language and can be rewritten in the console like the other emails (#164).
- Changing the password from the web app's profile, with the current one and the new one, which
  meets the platform's policy. “Sign out on your other devices”, checked by default, closes the
  other sessions and leaves the one of that tab open. Whoever signs in with another service or with
  a passkey gets by email the link to create one (ADR-0028, #162).
- The same in the app for iPhone and Android: in Account, “Password” opens a screen to change it,
  with “Sign out on your other devices” on by default; the app stays signed in with the new session.
  Whoever has no password asks for the link there (#163).

## [0.13.0] - 2026-11-27

### Added

- The app for Android: the same app as the iPhone one, with the `dev.opengps.app` package, the icon
  adapted to Android and only the permissions it uses (without the location the map asked for). It
  also signs in to a platform with `http://`, as the iPhone one does to an IP (ADR-0026, #153).
- On Android, choosing from a list (the group, the driver, the vehicle of an incident, the export
  format, the photo or the evidence) opens a sheet from the bottom, and the profile photo also
  offers the camera. The passkey texts name the fingerprint and Google's password manager instead of
  Face ID and the keychain (#154).
- Exporting the history and opening the evidence of an incident share the file with the system's
  sheet on Android too, with `expo-sharing` (ADR-0027, #156).

### Changed

- On confirming “Back to the app”, the platform deletes the session's cookie in that browser,
  without closing the session, which moves to the app. On Android the sign-in window shares cookies
  with Chrome, and the session no longer stays open there. “Sign in with a passkey” from the app
  always asks for the passkey, even if the browser already has a session of the web app (ADR-0025,
  #150).

## [0.12.0] - 2026-11-27

### Added

- The app for iPhone has “Passkeys” in Account, like the web app's profile: it shows each passkey
  with its name and its date, and each one is renamed in its row and deleted with a confirmation.
  “Create a passkey” stays in the same section. Renaming and deleting use the app's session;
  creating still asks to sign in again (ADR-0024, #145).

## [0.11.0] - 2026-11-27

### Added

- The app for iPhone creates passkeys: “Create a passkey” in Account opens the platform in the
  system's sign-in window. There you sign in again, create the passkey with Face ID and go back to
  the app, which says whether it was created. The app's session does not change. It is only offered
  where the platform allows it: `GET /api/config` adds `passkeysFromApp` (ADR-0023, #141).

## [0.10.1] - 2026-11-27

### Changed

- The platform's name is changed in the console, in Settings, and applies as soon as it is saved: in
  the web app, the app, the emails, the notifications and the new passkeys. It starts out with
  `APP_NAME`, or “OpenGPS”. With Dokploy the internal name of the compose file showed
  (`opengps-opengps-…`): its compose file no longer passes `APP_NAME`, and on updating the platform
  is called “OpenGPS” until the owner renames it (ADR-0022, #133).
- In the console, the logo at the top of the sidebar leads to the home page (#134).
- The avatar with a photo no longer has the white ring: only the photo shows, and if it has a
  transparent background it lets what is behind show through, in the web app and in the app (#131).

## [0.10.0] - 2026-11-27

### Added

- The app for iPhone signs in with passkeys: “Sign in with a passkey” opens the platform in the
  system's sign-in window, which asks for Face ID or the QR code of another phone, and goes back to
  the app with the session. The passkeys created in the web app work. The Face ID lock of the app,
  which was never released, is removed: passkeys replace it, and the app no longer asks for the Face
  ID permission (ADR-0021, #125).
- In the web app, each person creates, names and deletes their passkeys in their profile, and signs
  in with one from the sign-in page: with “Sign in with a passkey” or by choosing it among the
  browser's suggestions in the email field. The console has the passkeys switch in “Sign-in”; if the
  address does not have HTTPS and a domain, it cannot be turned on and says why. `GET /api/config`
  adds `passkeysSupported` (#124).
- The platform accepts passkeys (FIDO2/WebAuthn): registering several per person, signing in with
  them without a password, and naming and deleting them. Each one asks for Face ID, a fingerprint or
  a PIN, and the session they open is the usual one. They only work with HTTPS and a domain, and the
  console can turn them off (ADR-0020, #123).

### Fixed

- A PNG or WebP profile photo with a transparent background keeps its transparency, in the web app
  and in the app for iPhone: it is uploaded as PNG, and the other photos are still uploaded as JPEG.
  Before, both converted it to JPEG and the background came out white. The avatar with a photo no
  longer has a color fill and has a white ring around it; the one with the initials does not change.
  Photos already saved do not change: for the transparency they have to be uploaded again (#117).

## [0.9.0] - 2026-11-26

### Added

- The app for iPhone enters the repository, in `apps/mobile/`: choosing the platform, signing in and
  signing up, the live map, the vehicles, the history, the alerts, the incidents and the account, in
  Spanish and English. It builds with Expo SDK 55 on the simulator, and `pnpm lint`,
  `pnpm typecheck` and `pnpm test` check it too. It is not on the App Store yet (ADR-0015, ADR-0016,
  ADR-0017, ADR-0018, #111).

### Fixed

- In a new installation, the mail server's sender comes empty and the Email channel, off. Before,
  the sender carried the platform's name with `no-reply@localhost` (on Dokploy, the internal name of
  the compose file) and Email showed as on without a server to send with. As long as nobody turns it
  on or off in the console, Email follows the mail server, so an installation that already sends
  emails keeps sending them. The sender example becomes `OpenGPS <no-reply@opengps.dev>` (#112).

### Security

- The dependency audit forces the fixed versions of `zod`, `glob` and `minimatch` that the Expo 55
  tools bring, and excludes the two `decode-uri-component` advisories of `expo-router`, which have
  no fix in Expo 55 (ADR-0015).

## [0.8.0] - 2026-11-26

### Added

- The mobile app can sign in and sign up with the services the platform has (Google, GitHub,
  Facebook, Apple or OpenID Connect). The app opens the service in the system's sign-in window and
  the platform gives it back a one-time pass, which lasts one minute, to exchange for the session:
  `GET /api/app/oauth/start`, `GET /api/app/oauth` and `POST /api/auth/one-time-token/verify`
  (ADR-0013, #101).
- Before going back to the app, the person confirms on a page of the platform which account they are
  signing in with, and only then is the pass created (`POST /api/app/oauth`). This way, a page from
  another site that starts that sign-in in the browser cannot take the session to another app
  (ADR-0014, #103).

## [0.7.1] - 2026-11-26

### Fixed

- An order to lock or unlock the engine start reaches the device only once. If the request and the
  vehicle's next position tried to send it at the same time, the device received the cut-off twice
  and two “Engine start locked” events were left, with their notifications (#95).
- The web app's history no longer goes back to the start while playing a period that reaches up to
  now, such as “Today”. Every minute, when the new points arrived, the playback stopped, went back
  to the initial speed and the cursor returned to the beginning of the day (#96).

## [0.7.0] - 2026-11-25

### Removed

- `api.<domain>` is no longer needed: the web app and the apps use a single address, the one of
  `PUBLIC_URL`, and the API for the apps is `https://<domain>/api`. `deploy/caddy/` stops serving
  `api.` under the domain, and the guide no longer asks for it as a DNS record or as a name of the
  Cloudflare tunnel. Whoever created it can delete it (ADR-0012, #91).

## [0.6.0] - 2026-11-25

### Changed

- What is set in the administration console can no longer be given with environment variables: the
  outgoing mail, the map, the address and route services, the time limits and the retention of
  devices and history, the notifications to the owner and the details of the legal texts. No way of
  installing passed those variables, so an installation made with the guide does not change; whoever
  passed them on their own writes those values in the console. In the mail server, “off” now says
  what happens: the platform sends no email (ADR-0010, #79).
- A 0.1.x installation no longer updates with the console's button: it answers that it could not
  prepare the files and changes nothing. It is updated once by hand, with the steps of the
  installation guide, and from then on it uses the button again. Installations from 0.2.0 on do not
  change (ADR-0011, #76).

## [0.5.2] - 2026-11-25

### Changed

- The web app has a new icon, square, with a bigger pin and a brighter green: in the browser tab, in
  the logo of every screen and when saving it to an iPhone's home screen (#72).

### Fixed

- The documentation says again what the platform does: the simulator has no limit on devices,
  `build.yml` works with the Docker Compose ways, backups and updates are in Administration →
  System, and `SECURITY.md` says which version is supported. `AGENTS.md` and ADRs 0004, 0005 and
  0008 reflect what changed with ADR-0009 (#74).

## [0.5.1] - 2026-11-25

### Changed

- The web app's icon no longer has the dark square in the background: in the browser tab and in the
  logo of every screen only the pin with its orbit is left. The icon when saving it to an iPhone's
  home screen does not change (#68).

## [0.5.0] - 2026-11-25

### Changed

- If a new version does not start and the previous one does not either, the helper asks to restore
  the backup made before updating with the same request the console leaves, instead of restoring it
  on its own. The result is the same, and the end-to-end test of the updates now covers that case
  (#60).
- Restoring a backup no longer needs the helper: the platform restores it by itself. It restores on
  the side without stopping service, restarts for a moment to swap the databases, restarts the
  device entry point and returns to what there was if it does not start with the backup. The
  “Restore” button shows whenever the platform has access to the databases. The helper is left only
  for installing versions and no longer sees the files folder (ADR-0009, #61).
- Dokploy and Coolify no longer carry the helper or its access to Docker: there it only restored
  backups, and now the platform does it. If the `helper` container still shows after deploying
  again, it can be stopped and deleted (#62).

### Fixed

- The console's “Update” button works again in an installation in `/opt/opengps`, the guide's
  folder. Versions 0.2.0 to 0.4.0 could not be installed there: the helper answered “The files could
  not be prepared” and changed nothing. The version with the fix installs with the button from any
  earlier version (#58).

## [0.4.0] - 2026-11-25

### Changed

- A new installation ends up on the latest version without writing its number: each compose file in
  `deploy/` has the version of its images written in it, and the `OPENGPS_VERSION` variable no
  longer exists. With Coolify there are no variables to write anymore, and with Dokploy and Coolify
  updating is deploying again. An existing installation keeps working: its `OPENGPS_VERSION` is no
  longer read, and the helper removes it from `.env` on the next update (ADR-0008, #54).

## [0.3.0] - 2026-11-25

### Changed

- The platform accepts signing in and saving changes from any address it is opened at (an IP,
  another domain), with nothing to configure, and still rejects pages from other sites (ADR-0006,
  #44).
- GPS devices always point to `gw.` + the domain, or to the same IP when the platform is opened at
  an IP. The IP shown to whoever sets up a device comes from the DNS record of that name (#44).
- `deploy/caddy/` serves the address of `PUBLIC_URL` and `api.` under its domain, each with its
  certificate (#44).
- `deploy/docker-compose/` always publishes the web app to the whole network. A 0.1.x installation
  without a tunnel that updates starts publishing port 3000 (#44).
- The console's simulator no longer has a limit on devices at once (#44).
- `AGENTS.md` and `CONTRIBUTING.md` describe the platform as it is: it is installed with `deploy/`,
  work is done with the pnpm scripts and the CI runs the checks that are asked for. The rules that
  were not needed are removed (ADR-0007, #50).
- The web app uses the platform's official icon, the pin with its orbit: in the browser tab, in the
  logo of every screen and when saving it to an iPhone's home screen (#46).
- The console's version section says less: the sentence under its title is now “Current version,
  latest available and what's new.” and the card no longer shows which repository it is compared
  with or when it was checked (#48).

### Removed

- The variables `WEB_BIND`, `CADDY_SITES`, `DEVICE_GATEWAY_HOST`, `DEVICE_GATEWAY_IP`,
  `TRUSTED_ORIGINS` and `SIMULATOR_MAX_DEVICES`. Whoever has them in their `.env` can delete them:
  they are no longer read (ADR-0006, #44).

## [0.2.0] - 2026-11-25

### Added

- `deploy/cloudflare/`: installing with Docker Compose and a Cloudflare tunnel is a way of its own,
  with its compose file (ADR-0005, #36).
- `deploy/caddy/`: installing with Docker Compose and Caddy, which sets up the domain with HTTPS and
  gets the certificate on its own. `CADDY_SITES` adds other names, such as `api.`. It updates from
  the console and each release attaches `docker-compose.caddy.yml` (#38).
- `deploy/coolify/`: installing on Coolify, which generates the secrets and sets up the domain. It
  only asks for `OPENGPS_VERSION` (#38).
- `TRUSTED_ORIGINS` and `SIMULATOR_MAX_DEVICES` can be set in an installation: the five compose
  files pass them to the platform (#40).

### Changed

- `deploy/docker-compose/` publishes the web app on a port of the server (`WEB_PORT`, 3000;
  `WEB_BIND`) and no longer brings the Cloudflare tunnel as an optional profile: `COMPOSE_PROFILES`
  is no longer used (#36).
- The helper keeps the way of installing when updating: each compose file carries its mark and the
  helper's image brings the compose file of each way. A 0.1.x installation is assigned its way on
  its own: `cloudflare` if it used the tunnel, and otherwise `docker-compose` with
  `WEB_BIND=127.0.0.1` (#36).
- Each release also attaches `docker-compose.cloudflare.yml`.
- `deploy/docker-compose/build.yml` moves to `deploy/build.yml` and works for any way.
- `deploy/.env.example` is now ordered by way of installing, and the CI checks with
  `.github/scripts/env-check.sh` that it explains the variables the compose files read, and no
  others (#40).

## [0.1.2] - 2026-11-25

### Changed

- The confirmation of “Update to X.Y.Z” says only that the platform could be out of service for a
  few seconds and that it will come back on its own (#32).
- After updating from the console, Updates shows a single message, “The platform was updated to
  version X.Y.Z”, for one hour, instead of that one plus “This installation has the latest version”
  forever. A failure shows as long as that version is still the one offered (#32).

## [0.1.1] - 2026-11-25

### Changed

- The confirmation of “Update to X.Y.Z” uses the main button instead of the red one of the actions
  that delete: installing a version deletes nothing and goes back on its own if it fails (#30).

## [0.1.0] - 2026-11-25

### Added

- The project's way of working in `AGENTS.md` and `CLAUDE.md`.
- Repository governance: Apache-2.0 license (ADR-0001), `README.md`, `CONTRIBUTING.md`,
  `SECURITY.md`, `CODEOWNERS`, issue and PR templates, `.gitignore` and `.editorconfig` (#1).
- `NOTICE` file with the project's attribution (#3).
- The platform: core (live map, history, alerts, notifications, reports, accounts and
  administration), nine optional modules, device simulator and installation with Docker Compose or
  Dokploy, imported from the repository where it was built (ADR-0002).
- CI on GitHub Actions for every PR and every change in `main`: lint, types, build, dependency
  audit, tests against PostgreSQL with TimescaleDB, building the Docker images and secret scanning
  (#9).
- The platform knows its version: the one of its release when the image is built to publish it, or
  the repository's with `-dev` when it is built from the code. `GET /api/config` and
  `GET /api/health` return it, and the web app shows it instead of “x.x.x” (ADR-0003, #12).
- `Release` workflow: when `main` brings a new version with its section in this file, it publishes
  the images for amd64 and arm64 to `ghcr.io/afigueroahn/` and then creates the tag and the GitHub
  release (#14).
- New version notification for the platform's owner: the server compares the installed version with
  the latest release of `UPDATE_REPOSITORY`, at most once an hour, and the owner sees “New version”
  in their account's menu and at the bottom of Administration. The System → Updates section shows
  the two versions, the notes of the new one and how to install it (#20).
- The helper installs new versions when asked to: it downloads their images, takes the
  `docker-compose.yml` of the new version, brings it up and goes back to the previous one if it does
  not answer, or restores the backup made before if not even that one starts. An end-to-end test
  checks it with Docker in the CI (ADR-0004, #22).
- “Update to X.Y.Z” button in System → Updates: it first makes a backup of everything (“Before
  updating”), leaves the request for the helper and shows how it is going; the page reloads on its
  own with the new version, or says why it was not installed. With Dokploy it shows the steps by
  hand (#24).

### Changed

- The installation downloads the published images instead of building them: the compose files use
  `ghcr.io/afigueroahn/` with the tag of `OPENGPS_VERSION`, a new required variable that
  `generate-env.sh` sets on its own. Each release attaches the files to install without the code,
  and `deploy/docker-compose/build.yml` builds from the code. The guide explains how to move an
  installation made with git to images (#18).
- The `restorer` helper is renamed `helper`, with `deploy/helper.sh` and `deploy/helper.Dockerfile`,
  because besides restoring it is going to update the platform. Its sign of life is `helper.alive`.
  When updating an installation with Docker Compose, `--remove-orphans` removes the old service
  (#16).
- The Administration menu no longer shows “GPS management” under the logo, and at its bottom only
  the version is left, without the person's details.
- §7 of `AGENTS.md` requires new dependencies to have a license compatible with Apache-2.0 (#3).
- §10 of `AGENTS.md` lists `NOTICE` in the repository structure (#5).

### Fixed

- The `Release` workflow also joined the digests of `opengps-postgres` and `opengps-helper` under
  the tag of `opengps`, and failed when publishing (#28).
