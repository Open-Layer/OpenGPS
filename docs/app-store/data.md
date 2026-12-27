# Data of the app

The answers for "App Privacy" in App Store Connect. The ones for "Data safety" in Play Console are in [play-store/data.md](../play-store/data.md). Both come from what the app does today: if what it sends to the platform changes, they have to change.

## What the app sends

To the platform: the email and the password when signing in or creating the account; the name and, if the person wants, their phone number and their profile photo; and what they do in it (adding a GPS, reporting an incident, locking an engine). If the person allows notifications, also the notification token of the phone, so that the platform sends them push notifications through the service of Expo, which passes them to Apple or Google ([ADR-0036](../adr/0036-push-with-the-service-of-expo.md)).

It uses no advertising, analytics, tracking or error reports of third parties. It does not use or ask for the location of the phone: the positions of the map are sent by the GPS devices to the platform, not by the app.

## Permissions

- Internet and the state of the network.
- Camera and photos, only for the profile photo.
- Storage, only on Android 12 or earlier, to choose that photo.
- Notifications, for the push notifications, which the app asks for after signing in.

## App Store Connect — App Privacy

Do you collect data from this app? **Yes.**

| Data type | Linked to the person? | Used for tracking? | Purpose |
|---|---|---|---|
| Contact Info → Name | Yes | No | App Functionality |
| Contact Info → Email Address | Yes | No | App Functionality |
| Contact Info → Phone Number (if they add it) | Yes | No | App Functionality |
| User Content → Photos or Videos (profile photo) | Yes | No | App Functionality |
| Identifiers → User ID | Yes | No | App Functionality |
| Identifiers → Device ID (the notification token, if they allow notifications) | Yes | No | App Functionality |

Do not mark: Location (the app does not send the phone's), Usage Data, Diagnostics, Purchases, Financial Info, Health, Contacts, Browsing History, Search History.
