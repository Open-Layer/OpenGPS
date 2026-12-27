# Notes for the review

They are pasted in:

- **App Store Connect →** the version → App Review Information → **Notes**. The user and the password go in their own fields ("Sign-in required").
- **Play Console →** App content → **App access** → "All or some functionality is restricted": user, password and these instructions.

The account is `demo@opengps.dev` at `app.opengps.dev`. Its password is written only in those fields, never in the repository. Before sending, that account must have vehicles with recent positions, for example with the simulator of the platform (README, “Simulator”): that way the reviewers see the map moving.

---

OpenGPS is a client for an OpenGPS tracking platform. People see the GPS tracking devices installed in their vehicles on a live map, with their history and alerts. The platform is open source and anyone can create a free account at app.opengps.dev or install their own.

How to review:

1. Open the app. The platform address field already says app.opengps.dev: tap Continue.
2. Sign in with the demo account provided in the sign-in fields.
3. Map: the demo vehicles and their live position. Tap a vehicle to open its sheet: status, address, history, sharing and, on devices that support it, remote engine lock.
4. Vehicles, Alerts and Incidents tabs: the lists for the account.
5. Account: profile, password, passkeys, language, theme and "Delete my account", which deletes the account and all its data.

Notes:

- The app does not use the phone's location and does not ask for it. The positions on the map come from the GPS devices installed in the vehicles, which send them to the platform.
- The camera and the photo library are used only to set a profile photo.
- There is no advertising, no analytics and no tracking.
