# OpenGPS

A free and open vehicle GPS tracking platform: web app, Android app and iPhone app. Any person or company creates an account and adds their own GPS devices. They see on the map where their vehicles are, live and in their history, and get alerts and reports. They also turn on the modules they need: anti-theft, drivers, diagnostics, fleet, maintenance, fuel, reports, routes and integrations.

## How it works

1. **Traccar** receives the signals from the GPS devices over the internet. Each brand speaks its own protocol.
2. **The platform** (the backend) reads those positions and stores them. It works out trips and alerts, sends the notifications and serves the web app and the apps.
3. **The web app** is what you see in the browser, and **the iPhone and Android apps** are what you see on the phone.

Everything is stored in PostgreSQL, with TimescaleDB for the position history.

## Documents

| Document | Contents |
|---|---|
| [docs/en/install/](docs/en/install/before.md) | Installing it on a server, in whatever way suits you: its variables, updating it, restoring a backup and moving it. In Spanish, in [docs/es/install/](docs/es/install/before.md) |
| [docs/API.md](docs/API.md) | The API contract for the web app and the apps |
| [docs/adr/](docs/adr/README.md) | The architecture decisions, one per file |
| [docs/releases.md](docs/releases.md) | How a version is released |
| [docs/](docs/README.md) | The index of all the documentation |
| [AGENTS.md](AGENTS.md) and the [Open-Layer guide](https://github.com/Open-Layer/.github/blob/main/CONTRIBUTING.md) | How we work and how to contribute |

## Status

What is built: the core (live map, history, alerts, notifications, reports, accounts and administration), the nine optional modules and the iPhone and Android apps, which are not on the App Store or Google Play yet.

## Structure

| Folder | What it is for |
|---|---|
| `apps/server/` | The platform (backend, Fastify). See the table below |
| `apps/web/` | The web app (React + Vite). It holds the screens (`src/app`), the sign-in, sign-up and legal text pages (`src/routes`), those legal texts (`src/legal`), the texts in Spanish and English (`src/locales`) and what loads before the page (`public`) |
| `apps/site/` | The public site, `opengps.dev` (React + Vite). Each page is written as HTML at build time, without JavaScript, and is published to GitHub Pages on merge to `main` (`.github/workflows/site.yml`, ADR-0031). It holds the pages (`src`) and the step that writes them (`scripts/prerender.ts`) |
| `apps/mobile/` | The iPhone and Android apps (Expo). It holds the screens (`src/app`), their parts (`src/components`), the map (`src/map`), the connection to the platform (`src/lib`), the texts in Spanish and English (`src/locales`) and the images (`assets`) |
| `packages/shared/` | What the platform, the web app and the app share: the rules for each piece of data and the common texts, so that they all validate the same way |
| `db/migrations/` | The steps that create and update the database, in order: `core` for the core and one folder per module (`a_antitheft` … `i_integrations`) |
| `deploy/` | The ways of installing it, one folder for each (`docker-compose/`, `caddy/`, `cloudflare/`, `dokploy/`, `coolify/`), the recipes for the images of the platform, the database and the helper, and the variables. See [deploy/README.md](deploy/README.md) |
| `docs/` | The API contract (`API.md`), the decisions (`adr/`), the documentation of the public site, in Spanish (`es/`) and English (`en/`), the brand: colors, fonts and icons (`brand/`), which the web app and the site use from there, and what the stores ask for (`app-store/` and `play-store/`) |

Inside `apps/server/`:

| Folder | What it holds |
|---|---|
| `src/core` | The core: vehicles, devices, alerts, notifications, backups and settings |
| `src/modules` | The nine optional modules |
| `src/api` | The API routes and the live channel |
| `src/ingest` | The reading of positions from Traccar |
| `src/simulator` | The administration's device simulator |
| `src/locales` | The texts of the emails and the reports |
| `test` | The automated tests |

At the root:

- `package.json`, `pnpm-lock.yaml` and `pnpm-workspace.yaml`: the libraries each part uses, with their exact version.
- `tsconfig.base.json`: the common TypeScript rules.
- `.gitignore`: what is not pushed to GitHub.
- `.dockerignore`: what does not go into the images.
- `.editorconfig`: the editor's formatting.

**What is not pushed to GitHub** is regenerated on each computer:

- `node_modules`: the libraries, which `pnpm install` downloads according to `pnpm-lock.yaml`. There is one folder for each part of the project, but the one at the root keeps each library only once and the others just point to it.
- `dist`: the compiled output.
- `apps/mobile/ios`: the app's Xcode project, which Expo generates when building it.
- `apps/mobile/android`: the app's Android project, which Expo generates when building it.
- The variable files with real values: `apps/server/.env.local` in development and `deploy/docker-compose/.env` when bringing the platform up from the code. A server installed with the guide does not have the repository: its `.env` is in `/opt/opengps`.

## Requirements

Node 26 and pnpm 12. Docker is only needed to deploy.

```bash
pnpm install
```

## Development and tests

The platform and its tests use a test database: Postgres with TimescaleDB on `127.0.0.1:5434`, prepared with `deploy/postgres-init.sh`. It starts on any machine with Docker:

```bash
docker run -d --name gps-test-pg -p 127.0.0.1:5434:5432 -e POSTGRES_PASSWORD=postgres-local -e POSTGRES_DB=opengps -v "$PWD/deploy/postgres-init.sh:/docker-entrypoint-initdb.d/010-traccar.sh:ro" timescale/timescaledb:2.32.1-pg18
```

If it runs on another server, start it without `-p` and reach it through an SSH tunnel:

```bash
ssh -f -N -L 5434:CONTAINER-IP:5432 user@server
```

The backend's variables, with test values:

```bash
cp apps/server/.env.example apps/server/.env.local
```

The tests create their own accounts and delete them when they finish. Traccar and email are simulated.

```bash
pnpm test
```

If the database is far away, through a tunnel, with more time per test:

```bash
pnpm --filter @opengps/server exec vitest run --testTimeout 180000 --hookTimeout 300000
```

Type and style checks:

```bash
pnpm typecheck
```

```bash
pnpm lint
```

Backend and web app, each in its own terminal. With `DISABLE_BACKGROUND=1` the backend does not wait for Traccar.

```bash
pnpm --filter @opengps/server dev
```

```bash
pnpm --filter @opengps/web dev
```

| Service | Local address |
|---|---|
| Web app | http://localhost:5173 |
| API | http://localhost:3000/api |
| Public site (`pnpm --filter @opengps/site dev`) | http://localhost:5174 |

## iPhone app

It is built on a Mac with Xcode 26.3 and CocoaPods, in the iPhone simulator. The app uses Expo SDK 55, the latest one that this Xcode builds (ADR-0015).

```bash
pnpm --filter @opengps/mobile ios
```

The first time, it generates `apps/mobile/ios`, builds the app, installs it in the simulator and leaves Metro running. After that, Metro is enough:

```bash
pnpm --filter @opengps/mobile start
```

When it opens, it asks for the platform's address, with `app.opengps.dev` already filled in. For a local platform, `http://localhost:3000`: the simulator reaches the computer at `localhost`.

## Android app

It is the same app. It is built with Android Studio, which comes with the Android SDK and the emulator, and with Java 17, which React Native 0.83 requires (the Java in Android Studio is newer): for example Eclipse Temurin 17, from adoptium.net. In **Device Manager**, create a phone with the **Google Play** image: it comes with Chrome, where the app signs in with another service and with passkeys. With the emulator open:

```bash
export ANDROID_HOME="$HOME/Library/Android/sdk"
export JAVA_HOME="$(/usr/libexec/java_home -v 17)"
pnpm --filter @opengps/mobile android
```

The first time, it generates `apps/mobile/android`, builds the app, installs it in the emulator and leaves Metro running. After that, Metro is enough, as on iPhone. For a local platform, `http://10.0.2.2:3000`: the emulator reaches the computer at that address.

## Publish the apps

The apps are built and signed on the Mac, and uploaded from App Store Connect and Play Console (ADR-0030).

**The first time:**

- **iPhone:** in Xcode → Settings → Accounts, sign in with the Apple Developer Program account. Its Team ID goes in `ios.appleTeamId` in `apps/mobile/app.json`.
- **Android:** create the upload key outside the repo, with passwords of your own, and keep a separate copy:

  ```bash
  "$JAVA_HOME/bin/keytool" -genkeypair -v -storetype PKCS12 -keystore ~/opengps-upload.p12 -alias opengps-upload -keyalg RSA -keysize 2048 -validity 10000
  ```

  Then add to `~/.gradle/gradle.properties`, which is not in the repo:

  ```properties
  OPENGPS_UPLOAD_STORE_FILE=/Users/YOUR_USER/opengps-upload.p12
  OPENGPS_UPLOAD_STORE_PASSWORD=…
  OPENGPS_UPLOAD_KEY_ALIAS=opengps-upload
  OPENGPS_UPLOAD_KEY_PASSWORD=…
  ```

  Without those values, the release build is signed with the debug key, which Google Play rejects.

- **Push notifications (ADR-0036):** the app asks the Expo project in `extra.eas.projectId` in `apps/mobile/app.json` for its tokens. The APNs key and the FCM service account are uploaded to Expo, not to the repo. For Android, download the app's `google-services.json` from Firebase, keep it outside the repo and add its path to `~/.gradle/gradle.properties` (or to an environment variable with the same name):

  ```properties
  OPENGPS_GOOGLE_SERVICES_FILE=/Users/YOUR_USER/google-services.json
  ```

  Without it, the Android app still builds, but without push. With the path set and the file missing, the build stops.

**Each submission:** raise `ios.buildNumber` and `android.versionCode` in `apps/mobile/app.json`, and `version` when what people see changes. With the variables of the iPhone app and the Android app already set:

- **Android:** `pnpm --filter @opengps/mobile store:android` leaves `apps/mobile/android/app/build/outputs/bundle/release/app-release.aab`, which is uploaded in Play Console.
- **iPhone:** `pnpm --filter @opengps/mobile store:ios` leaves `apps/mobile/ios/build/OpenGPS.xcarchive`. Open it in Xcode (Window → Organizer) and upload it with **Distribute App → App Store Connect**.

## Simulator

To test without devices, the platform comes with a simulator in **Administration → System → Simulator**, which only its owner sees. Each simulated device connects to the receiver just like a real GPS and sends it its brand's frames, so it follows the same path: the receiver decodes it, the platform stores it, and its rules, alerts and notifications fire.

1. In the simulator, create a device: its brand, an identifier (the “Generate” button gives a valid one), the server and the port it connects to, how many seconds between reports and which route it travels.
2. Add that GPS to an account with “Add GPS”, with the same identifier and the same brand. The receiver rejects the devices it does not know, and the simulator says so.
3. Start it. The vehicle moves on the map; the simulator's panel shows what was sent, whether the platform received it and how long it took.

- **Brands:** Teltonika and H02 (SinoTrack, MiCODUS).
- **Routes:** in the “Routes” tab, they are built on the map. Search for an address or tap the map to mark where it goes, drag the points, and the path is traced along the streets, with the driving time of each one, or with straight lines. You can also take the path of a real trip of one of your own vehicles. Each route is saved and works for any simulated device.
- **Route options:** what happens to the vehicle on the way, to see how the platform responds: stops with the engine on or off, fuel fill-ups and drains, speeding, the engine start disabled, movement with the engine off, device alarms, signal loss (it keeps its reports and uploads them when it is back), a driver change and fault codes. Only what each brand carries is offered. There are ready-made scenarios: trip with stops, theft, fuel, speeding and signal loss.
- **Live control:** with the device running, its panel triggers right away an alarm, the engine start disabled, a theft, a fuel fill-up or drain, or a disconnection. “Send the route as a past trip” uploads a whole lap with the times of another day, like a device unloading its memory: the trip is in the history without waiting for the device to travel it.
- **Where it connects:** as on a real GPS, you enter the server and the port. They come filled in with the platform's public address and the brand's port, and can be changed to send to another server.
- **Commands:** the simulated device obeys the ones it receives. If the platform cuts its engine start, it stops and reports it until the start is given back.
- **When the server restarts,** what was running carries on where it was.

## Deployment

It installs with Docker, from the `deploy/` folder, which has one folder for each way of doing it: on a port of the server, with Caddy, with a Cloudflare tunnel, with Dokploy or with Coolify. The step by step, from a freshly created server, is in [the installation guide](docs/en/install/before.md) ([in Spanish](docs/es/install/before.md)).

## License

[Apache License 2.0](LICENSE).
