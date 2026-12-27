# Data of the app

The answers for "Data safety" and the other questions of Play Console. What the app sends, the permissions it asks for and the answers for App Store Connect are in [app-store/data.md](../app-store/data.md). If what the app sends to the platform changes, these answers have to change.

## Play Console — Data safety

- Does your app collect or share any of the required user data types? **Yes.**
- Is all of the user data collected by your app encrypted in transit? **No.** The app also connects over `http://` to the platforms installed on an IP address without a domain ([ADR-0026](../adr/0026-http-in-the-app-for-android.md)). At `app.opengps.dev` everything goes over HTTPS.
- Do you provide a way for users to request that their data is deleted? **Yes:** from the app (Account → Delete my account) and from the profile on the web. Address: `https://app.opengps.dev/privacy`.

| Category → type | Collected | Shared | Optional? | Purpose |
|---|---|---|---|---|
| Personal info → Name | Yes | No | No | App functionality, Account management |
| Personal info → Email address | Yes | No | No | App functionality, Account management |
| Personal info → Phone number | Yes | No | Yes | App functionality |
| Personal info → User IDs | Yes | No | No | App functionality, Account management |
| Photos and videos → Photos | Yes | No | Yes | App functionality |
| Device or other IDs (the notification token) | Yes | No | Yes | App functionality |

The data is processed ephemerally: **No** (it is kept in the platform).

## Other questions of Play Console

- **Ads:** the app does not contain ads.
- **Target audience:** 18 and over. It is not directed to children.
- **Content rating (IARC):** category "Utility, Productivity, Communication, or Other". No violence, sex, language, drugs or gambling. Do users interact or exchange content? No. Does it share the user's current physical location with others? No: it shares the location of a vehicle, with a link that expires.
- **Government, financial or health apps:** not applicable.
