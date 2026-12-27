# Google Play

What Play Console asks for to publish the app for Android, in Spanish and English ([ADR-0030](../adr/0030-publishing-the-apps.md)). How to build and sign it is in the main [README](../../README.md), under “Publish the apps”. What App Store Connect asks for is in [app-store](../app-store/README.md).

| File | Where it goes |
|---|---|
| [es.md](es.md), [en.md](en.md) | Play Console → Main store listing, in "es-419" and "en-US": app name, short description and full description. What's new goes in each release. |
| `graphics/icon-512.png` | Listing → App icon (512 × 512). |
| `graphics/feature-graphic-es.png`, `graphics/feature-graphic-en.png` | Listing → Feature graphic (1024 × 500), in each language. |
| `screenshots/es`, `screenshots/en` | Listing → Phone screenshots, in each language. |
| [data.md](data.md) | The answers of "Data safety", ads, target audience and content rating. |
| [../app-store/review.md](../app-store/review.md) | The notes and the account for the review, which go in App content → App access. |

## Screenshots

They were taken with the app built in Release against `app.opengps.dev`, with two demo vehicles moving and a fixed status bar (9:41, full battery): the Android 17 emulator (API 37) with the screen at 1080 × 2160 (`adb shell wm size 1080x2160`), because Google Play accepts at most the 2:1 ratio; `adb exec-out screencap -p` and the demo mode of the status bar.

If the screens of the app change, take them again with the same names.
