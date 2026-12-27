# App Store

What App Store Connect asks for to publish the app for iPhone, in Spanish and English ([ADR-0030](../adr/0030-publishing-the-apps.md)). How to build and sign it is in the main [README](../../README.md), under “Publish the apps”. What Play Console asks for is in [play-store](../play-store/README.md).

| File | Where it goes |
|---|---|
| [es.md](es.md), [en.md](en.md) | App Store Connect → the app → the version, in "Spanish (Mexico)" and "English (U.S.)": name, subtitle, promotional text, description, keywords, what's new, support and privacy. The category is in "App Information". |
| `screenshots/es`, `screenshots/en` | The version → "Previews and Screenshots" → iPhone 6.9", in each language. They are 1320 × 2868. |
| [review.md](review.md) | The notes and the account for the review. Play Console uses them too. |
| [data.md](data.md) | What the app sends and the permissions it asks for, and the answers of "App Privacy". |

The App Store uses the 1024 px icon of the app (`apps/mobile/assets/icon.png`), which goes inside the build.

## Screenshots

They were taken with the app built in Release against `app.opengps.dev`, with two demo vehicles moving and a fixed status bar (9:41, full battery): the iPhone 17 Pro Max simulator (iOS 26.3) and `xcrun simctl io <simulator> screenshot`, with `xcrun simctl status_bar <simulator> override`.

If the screens of the app change, take them again with the same names.
