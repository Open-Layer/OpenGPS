# OpenGPS API — contract for the apps

**Contract version:** 3 · **Types and schemas:** [packages/shared/src](../packages/shared/src)

The web app and the mobile apps talk to the platform through this API. This document sets which routes exist, who can use them and what they take and return. An automated test ([contract.test.ts](../apps/server/test/contract.test.ts)) compares the list of routes in this document with the ones the server actually serves: if a route is added, removed or renamed without updating it here, the test fails.

The exact shape of each piece of data lives in [packages/shared/src](../packages/shared/src), with one file per topic. The apps import those same types and schemas from `@opengps/shared`, so there is no second definition to maintain.

## General rules

| Topic | Rule |
|---|---|
| Address | `https://<domain>/api`, the same for the web app and the apps |
| Format | JSON in UTF-8, in requests and responses |
| Session | A 30-day session cookie. Without a session, the routes answer 401, except the ones marked as public |
| Active account | Each session works on one account. It is changed with `POST /api/accounts/active` |
| Permissions | Each route states the permission it requires. Without it, it answers 403 |
| Group scope | Whoever only sees some groups gets 404 when asking for a vehicle of another group, the same as if it did not exist |
| Another account | What belongs to another account always answers 404 |
| Dates | ISO 8601 in UTC: `2026-11-22T05:47:32.000Z` |
| Identifiers | Text. Those of vehicles, groups, geofences, alerts and links are UUIDs |
| Size | The body of a request takes up to 256 KB; an incident's evidence, up to 8 MB |
| Modules | `GET /api/me` carries in `account.modules` the modules enabled in the account. The routes of a module the account does not have answer 404 |
| Origin | Requests that change data from a browser are only accepted from the web app itself, at any of the addresses it is opened at |
| Language | The texts a response carries (errors, labels, reports, exported files, the OpenAPI description) come in the language the `X-Language` header asks for (`es` or `en`). Without it, the language the person chose, the first one in `Accept-Language` that the platform speaks and, failing that, the platform's default language. Emails and notifications arrive in the language of whoever receives them |

### Errors

Every error response has the same body. `message` is written to be shown to the person as is, in the language of the request; `code` does not change with the language.

```json
{ "error": { "code": "not_found", "message": "Not found" } }
```

| Status | When |
|---|---|
| 400 | The data sent is not valid |
| 401 | There is no session |
| 403 | The session does not have permission, or the account is suspended (`account_suspended`) |
| 404 | It does not exist, belongs to another account or is outside the scope of whoever asks |
| 409 | It conflicts with something that already exists (`device_taken`, `group_exists`, `driver_key_taken`) |
| 429 | Too many requests in a row |
| 500 | The server failed |

## Compatibility

`GET /api/config` returns `apiVersion`. Within the same version:

- No route in this document disappears or changes what it means.
- No field of a response is removed or changes its type.
- No field that was optional in a request becomes required.
- New routes, new fields in the responses and new values in lists such as the event or alert types can appear. An app must ignore what it does not know.

A change that breaks any of those rules raises `apiVersion`, and the previous version keeps being served for as long as it takes for the published apps to update.

The versions before 3 were retired without a period of coexistence, because there were no published apps yet.

## Routes

### Status and configuration

| Route | Who | Returns |
|---|---|---|
| `GET /api/health` | Public | `{ ok, version, ingest, live }`; 503 if the database does not respond |
| `GET /api/config` | Public | `PublicConfig`: name, base map, device server, version of the terms, the services people can sign in with (`signIn`, in the order of their buttons), whether there are passkeys (`passkeys`), whether the address allows them even if they are turned off (`passkeysSupported`), whether the app can create them there (`passkeysFromApp`; an earlier platform does not send it), the app's links in each store (`apps: { appStore, googlePlay }`, `null` where it is not available yet; an earlier platform does not send it; ADR-0033), `apiVersion` and `version`: the platform's, that of its release (`0.1.0`) or that of the repository with `-dev` if it was built from the code |

### Session and account

| Route | Who | Takes | Returns |
|---|---|---|---|
| `GET /api/auth/*` | Public | | Session routes; see "Session" below |
| `POST /api/auth/*` | Public | | Session routes; see "Session" below |
| `GET /api/app/oauth/start` | Public | `?provider=` (one of `signIn` from `GET /api/config`) and, to sign up as well, `&legalVersion=`: the version of the terms the app showed next to the buttons | The mobile app opens it in the system's sign-in window, in ephemeral mode on iPhone (ADR-0013); on Android it shares Chrome's cookies (ADR-0025). The trip to the service starts there and leads to its page. The way back arrives at `GET /api/app/oauth`. A service the platform does not have leads to `opengps://oauth?error=unknown_provider` |
| `GET /api/app/oauth` | Public | `?error=` and `?error_description=`, if they come from the service | The mobile app's way back from another service (ADR-0013, ADR-0014): if the browser carries a session created less than five minutes ago, it leads to the web app's `/app-sign-in` page, where the person confirms which account they go back to the app with; if not, to `opengps://oauth?error=no_session`. The service's error reaches the app as it came: `opengps://oauth?error=…` |
| `POST /api/app/oauth` | With a session | `{}`, from the `/app-sign-in` page | The person confirmed (ADR-0014): `{ url }`, the app's address with a one-time pass that lasts one minute (`opengps://oauth?token=…`). The page takes the person there. The response deletes the `gps.*` cookies in the browser without ending the session, which moves to the app (ADR-0025). Only with a session created less than five minutes ago; if not, 401 |
| `GET /api/me` | With a session | | `Me`: person (with `photoUrl`, the address of their photo or `null`), active account, permissions, groups they see, accounts and preferences |
| `PUT /api/me/settings` | With a session | `{ name?, theme?, language?, phone? }`: only what is sent changes. `name` is the person's name, the same in all their accounts; `theme` is `system`, `light` or `dark`; `language` is `es`, `en` or `null` (the platform's); `phone` is the phone where they get text messages, with its country code, or `null` | 204 |
| `PUT /api/me/photo` | With a session | The image as is (JPG, PNG or WebP, up to 512 KB), with its type in `Content-Type`. The web app and the app send it already cropped to a 256 px square: as PNG if the chosen image was PNG or WebP, which can have a transparent background, and otherwise as JPEG | `{ photoUrl }`. The address changes with each photo |
| `GET /api/me/photo` | With a session | | The image; 404 if the person has no photo |
| `DELETE /api/me/photo` | With a session | | 204 |
| `PUT /api/me/push` | With a session | `pushDeviceSchema`: the phone's Expo token (`ExponentPushToken[…]`) and its platform, `ios` or `android` | 204. That phone gets the person's push notifications for as long as this session lasts; if the token belonged to another session, it moves to this one. The token never comes back in a response (ADR-0036) |
| `DELETE /api/me/push` | With a session | | 204. This session's phone stops getting them. The app calls it before signing out; ending the session another way, or deleting the account, also removes it |
| `PATCH /api/account` | Owner or administrator of the account | `{ name }` | 204. Changes the account's name and records it in its activity |
| `POST /api/consent` | With a session | `{ version }` | 204 |
| `POST /api/accounts/active` | With a session | `{ accountId }` | 204 |
| `POST /api/accounts/leave` | With a session | | 204 |

### Vehicles and devices

| Route | Permission | Takes | Returns |
|---|---|---|---|
| `GET /api/device-models` | With a session | | `{ models: DeviceModel[] }`: each device family with its protocol, its port, the models known to belong to it (`models`) |
| `GET /api/vehicles` | With a session | | `{ vehicles: Vehicle[] }` |
| `POST /api/vehicles` | `vehicles.manage` | `createVehicleSchema`. `modelId` is the family; `modelName`, optional, one of its models | 201 `{ vehicle }` |
| `GET /api/vehicles/:id` | With a session | | `{ vehicle }` |
| `PATCH /api/vehicles/:id` | `vehicles.manage` | `updateVehicleSchema` | `{ vehicle }` |
| `DELETE /api/vehicles/:id` | `vehicles.manage` | | 204 |
| `POST /api/vehicles/:id/device` | `vehicles.manage` | `attachDeviceSchema` | 201 `{ vehicle }` |
| `DELETE /api/vehicles/:id/device` | `vehicles.manage` | | `{ vehicle }` |
| `POST /api/vehicles/:id/park` | `vehicles.manage` | `{ parked }` | `{ vehicle }` |
| `GET /api/vehicles/:id/track` | With a session | `?minutes&limit` | `{ points: TrackPoint[] }` |
| `GET /api/vehicles/:id/address` | With a session | | `{ address }` |
| `POST /api/geocode` | With a session | `{ lat, lon }` | `{ address }` |

### History

| Route | Permission | Takes | Returns |
|---|---|---|---|
| `GET /api/vehicles/:id/history` | With a session | `?from&to` (up to 31 days) | `{ history: VehicleHistory }` |
| `GET /api/vehicles/:id/history/export` | With a session | `?from&to&format&zone` | The file: `xlsx`, `pdf`, `csv`, `gpx` or `kml` |

### Geofences, alerts and events

| Route | Permission | Takes | Returns |
|---|---|---|---|
| `GET /api/geofences` | With a session | | `{ geofences: Geofence[] }` |
| `POST /api/geofences` | `geofences.manage` | `geofenceSchema`. It applies to the whole account, to some groups (`groupIds`) or to some vehicles chosen one by one (`vehicleIds`); both lists at once are rejected | 201 `{ geofence }` |
| `PUT /api/geofences/:id` | `geofences.manage` | `geofenceSchema` | `{ geofence }` |
| `DELETE /api/geofences/:id` | `geofences.manage` | | 204 |
| `GET /api/alerts` | With a session | | `{ alerts: AlertRule[] }` |
| `POST /api/alerts` | `alerts.manage` | `alertRuleSchema` | 201 `{ alert }` |
| `PUT /api/alerts/:id` | `alerts.manage` | `alertRuleSchema` | `{ alert }` |
| `DELETE /api/alerts/:id` | `alerts.manage` | | 204 |
| `GET /api/events` | With a session | `?limit&before&vehicleId&geofenceId&alerts` | `{ events: VehicleEvent[] }`, from the most recent to the oldest |

### Shared location

| Route | Permission | Takes | Returns |
|---|---|---|---|
| `GET /api/vehicles/:id/shares` | `links.share` | | `{ links: ShareLink[] }`, only the ones still valid |
| `POST /api/vehicles/:id/shares` | `links.share` | `shareSchema` | 201 `{ link, token }`. `token` is not given again |
| `DELETE /api/shares/:id` | `links.share` | | 204 |
| `POST /api/share/view` | Public | `{ token }` | `{ view: SharedView }`; 404 if it does not exist, expired or was revoked |

The address sent to the other person is `https://<domain>/shared#<token>`.

### Module A · Anti-theft and commands

Locking the engine start takes two steps. The first returns the vehicle's situation and a check that is valid for two minutes; the second sends it back together with the word the person types (`BLOQUEAR` or `DESBLOQUEAR`). A lock command does not go out while the vehicle is going faster than 10 km/h: it waits for up to 30 minutes and, if that moment does not come, it expires.

| Route | Permission | Takes | Returns |
|---|---|---|---|
| `GET /api/vehicles/:id/security` | With a session | | `{ security: VehicleSecurity }` |
| `POST /api/vehicles/:id/lock/prepare` | `commands.send` | `lockPrepareSchema` | `{ check: LockCheck }` |
| `POST /api/vehicles/:id/lock` | `commands.send` | `lockSchema` | `{ security }` |
| `DELETE /api/vehicles/:id/lock` | `commands.send` | | `{ security }`; cancels the command that is waiting. 409 if it was already sent |
| `POST /api/vehicles/:id/recovery` | `commands.send` | `{ on }` | `{ security, shareToken }`. `shareToken` is the link for the authorities and is not given again |
| `GET /api/incidents` | With a session | `?open&limit` | `{ incidents: Incident[] }`, the priority ones first |
| `POST /api/incidents` | `incidents.manage` | `incidentCreateSchema` | 201 `{ incident: IncidentDetail }` |
| `GET /api/incidents/:id` | With a session | | `{ incident: IncidentDetail }`, with its timeline |
| `POST /api/incidents/:id/attend` | `incidents.manage` | | `{ incident }` |
| `POST /api/incidents/:id/notes` | `incidents.manage` | `{ text }` | `{ incident }` |
| `POST /api/incidents/:id/close` | `incidents.manage` | `incidentCloseSchema` | `{ incident }` |
| `POST /api/incidents/:id/files` | `incidents.manage` | `?name` and the file as the body, with its `Content-Type` | 201 `{ incident }`. JPG, PNG, WebP or PDF |
| `GET /api/incidents/:id/files/:fileId` | With a session | | The file |

### Module B · Driver

| Route | Permission | Takes | Returns |
|---|---|---|---|
| `GET /api/drivers` | With a session | | `{ drivers: Driver[] }` |
| `POST /api/drivers` | `drivers.manage` | `driverSchema` | 201 `{ driver }` |
| `PUT /api/drivers/:id` | `drivers.manage` | `driverSchema` | `{ driver }` |
| `DELETE /api/drivers/:id` | `drivers.manage` | | 204 |
| `GET /api/drivers/settings` | With a session | | `{ settings: DriverSettings }` |
| `PUT /api/drivers/settings` | `drivers.manage` | `driverSettingsSchema` | `{ settings }` |
| `GET /api/drivers/ranking` | With a session | `?from&to&groupId` (up to 31 days) | `{ ranking: DriverRank[] }`, from the best score to the worst |
| `GET /api/drivers/:id/report` | With a session | `?from&to&zone` | `{ report: DriverReport }` |
| `GET /api/vehicles/:id/driver` | With a session | | `VehicleDriver`: who is driving and the last key that belongs to nobody |
| `PUT /api/vehicles/:id/driver` | `drivers.manage` | `{ driverId }`, or `null` to leave it without a driver | `VehicleDriver` |

### Module C · Diagnostics

| Route | Permission | Takes | Returns |
|---|---|---|---|
| `GET /api/vehicles/:id/diagnostics` | With a session | | `{ diagnostics: DiagStatus }`: the latest the device read from the vehicle, the fault codes, the values that cannot be named, the alert limits, and the odometer and the engine hours |
| `GET /api/vehicles/:id/diagnostics/series` | With a session | `?param&from&to` (up to 31 days); `param` is one of the keys of `DIAG_PARAMS` | `{ series: DiagSeries }`: the points of the chart, minimum, maximum, average, how much it went up if it is a counter, and the alert limit |
| `GET /api/vehicles/:id/diagnostics/faults` | With a session | | `{ faults: DiagFault[] }`: the active ones first, then the resolved ones |
| `PUT /api/vehicles/:id/diagnostics/limits` | `vehicles.manage` | `diagLimitsSchema`: the vehicle's own limits; the ones not sent go back to being the account's, and `null` turns that alert off | `{ diagnostics }` |
| `GET /api/diagnostics/settings` | With a session | | `{ settings: DiagSettings }`: the account's limits and time zone |
| `PUT /api/diagnostics/settings` | `vehicles.manage` | `diagSettingsSchema` | `{ settings }` |
| `GET /api/vehicles/:id/meters` | With a session | | `{ meters: VehicleMeters }`: odometer and engine hours, and where they come from. The account needs module C or module E |
| `PUT /api/vehicles/:id/meters` | `vehicles.manage` | `vehicleMetersSchema`: what the dashboard shows now | `{ meters }` |

### Module D · Fleet

| Route | Permission | Takes | Returns |
|---|---|---|---|
| `GET /api/fleet` | With a session | | `{ fleet: FleetVehicle[] }`: each vehicle's profile, its availability, whether it is active, who it is assigned to, its odometer, its documents about to expire and its useful life |
| `GET /api/vehicles/:id/fleet` | With a session | | `{ vehicle: FleetDetail }`: the same, with its documents and the record of changes |
| `PUT /api/vehicles/:id/fleet` | `vehicles.manage` | `fleetProfileSchema` | `{ vehicle }` |
| `PUT /api/vehicles/:id/fleet/status` | `vehicles.manage` | `{ status, note }`: `available`, `workshop` or `out_of_service` | `{ vehicle }`. “On route” is not set: an available vehicle that is moving is on route |
| `PUT /api/vehicles/:id/fleet/state` | `vehicles.manage` | `{ state, note }`: `active`, `suspended` or `retired` | `{ vehicle }` |
| `POST /api/vehicles/:id/fleet/documents` | `vehicles.manage` | The file as is (JPG, PNG, WebP or PDF), with its type in the header, and `?name&kind&expiresOn&note` | 201 `{ vehicle }`. With `kind=photo` it becomes the vehicle's photo |
| `GET /api/fleet/documents/:id` | With a session | | The file |
| `DELETE /api/fleet/documents/:id` | `vehicles.manage` | | `{ vehicle }` |
| `GET /api/vehicles/:id/fleet/assignments` | With a session | | `{ assignments: FleetAssignments }`. With module B, the history is that of its drivers and is changed from there |
| `POST /api/vehicles/:id/fleet/assignments` | `vehicles.manage` | `fleetAssignmentSchema` | 201 `{ assignments }`. Without module B |
| `DELETE /api/fleet/assignments/:id` | `vehicles.manage` | | `{ assignments }` |
| `GET /api/fleet/expenses` | With a session | `?from&to&vehicleId&zone`, dates like `2026-11-22` | `{ expenses: FleetExpenses }`: the expenses and their totals by currency and category. With module F, the fill-ups recorded with their total come in on their own (`id` null) |
| `POST /api/fleet/expenses` | `vehicles.manage` | `fleetExpenseSchema` | 201 `{ expense }` |
| `PUT /api/fleet/expenses/:id` | `vehicles.manage` | `fleetExpenseSchema` | `{ expense }` |
| `DELETE /api/fleet/expenses/:id` | `vehicles.manage` | | 204 |
| `GET /api/fleet/utilization` | With a session | `?from&to&zone` (up to 31 days) | `{ utilization: FleetUtilization }`: per vehicle, the distance covered, the time on trips and idling, the days with use and the share of days without use |
| `GET /api/fleet/groups` | With a session | | `{ groups: VehicleGroup[] }`, each one with the group it hangs from |
| `PUT /api/fleet/groups/:id/parent` | `vehicles.manage`, and seeing the whole account | `{ parentId }`, or `null` to leave it on its own | `{ groups }`. What applies to a group applies to the ones that hang from it |

### Module E · Maintenance

These routes only exist for accounts with module E. The routes that return `overview` or apply a plan accept `?zone` (the time zone of whoever asks, to count “today” by their clock); without it, the one saved in the settings applies. The service and expiry alerts go out as events (`service_soon`, `service_due`, `expiry_soon`, `expiry_due`) with `detail.subject` and `detail.reason`.

| Route | Permission | Takes | Returns |
|---|---|---|---|
| `GET /api/maintenance` | With a session | | `{ overview: MaintOverview }`: each vehicle's scheduled services with what they have left, the expirations and how many work orders are open. With module D, the fleet documents with a date come in (`source: "fleet"`) |
| `GET /api/maintenance/settings` | With a session | | `{ settings: MaintSettings }` |
| `PUT /api/maintenance/settings` | `vehicles.manage` | `maintSettingsSchema` | `{ settings }` |
| `GET /api/maintenance/plans` | With a session | | `{ plans: MaintPlan[] }` |
| `POST /api/maintenance/plans` | `vehicles.manage` | `maintPlanSchema`: how often it is due (km, engine hours or days), how far ahead it alerts and which vehicles it applies to | 201 `{ plans }`. A vehicle new to the plan is counted from today, with its odometer and its hours |
| `PUT /api/maintenance/plans/:id` | `vehicles.manage` | `maintPlanSchema` | `{ plans }` |
| `DELETE /api/maintenance/plans/:id` | `vehicles.manage` | | 204 |
| `PUT /api/maintenance/schedules/:id` | `vehicles.manage` | `maintBaselineSchema`: when the service was last done | `{ overview }` |
| `POST /api/maintenance/expiries` | `vehicles.manage` | `maintExpirySchema` | 201 `{ overview }` |
| `PUT /api/maintenance/expiries/:id` | `vehicles.manage` | `maintExpirySchema` | `{ overview }` |
| `DELETE /api/maintenance/expiries/:id` | `vehicles.manage` | | `{ overview }` |
| `GET /api/maintenance/orders` | With a session | `?status&vehicleId&from&to`; `status=pending` means the open ones and the ones in progress; the dates filter by when it was completed | `{ orders: MaintOrder[] }` |
| `POST /api/maintenance/orders` | `vehicles.manage` | `maintOrderSchema` | 201 `{ order }`. Completed without a date or an odometer, it takes today's. If it fulfills a scheduled service, its count starts over |
| `GET /api/maintenance/orders/:id` | With a session | | `{ order }` |
| `PUT /api/maintenance/orders/:id` | `vehicles.manage` | `maintOrderSchema` | `{ order }` |
| `DELETE /api/maintenance/orders/:id` | `vehicles.manage` | | 204 |
| `POST /api/maintenance/orders/:id/files` | `vehicles.manage` | The file as is (JPG, PNG, WebP or PDF) with its `Content-Type`, and `?name` | 201 `{ order }` |
| `GET /api/maintenance/files/:id` | With a session | | The file |
| `DELETE /api/maintenance/files/:id` | `vehicles.manage` | | `{ order }` |
| `GET /api/maintenance/workshops` | With a session | | `{ workshops: MaintWorkshop[] }` |
| `POST /api/maintenance/workshops` | `vehicles.manage` | `maintWorkshopSchema` | 201 `{ workshops }` |
| `PUT /api/maintenance/workshops/:id` | `vehicles.manage` | `maintWorkshopSchema` | `{ workshops }` |
| `DELETE /api/maintenance/workshops/:id` | `vehicles.manage` | | 204 |
| `GET /api/maintenance/parts` | With a session | | `{ parts: MaintPart[] }`, with how much of each one was used in completed orders |
| `POST /api/maintenance/parts` | `vehicles.manage` | `maintPartSchema` | 201 `{ parts }` |
| `PUT /api/maintenance/parts/:id` | `vehicles.manage` | `maintPartSchema` | `{ parts }` |
| `DELETE /api/maintenance/parts/:id` | `vehicles.manage` | | 204 |

### Module F · Fuel

| Route | Permission | Takes | Returns |
|---|---|---|---|
| `GET /api/vehicles/:id/fuel` | With a session | | `{ fuel: FuelStatus }`: tank, current level and data the device sends |
| `PUT /api/vehicles/:id/fuel` | `vehicles.manage` | `fuelTankSchema` | `{ fuel }` |
| `DELETE /api/vehicles/:id/fuel` | `vehicles.manage` | | 204 |
| `GET /api/vehicles/:id/fuel/report` | With a session | `?from&to` (up to 31 days) | `{ report: FuelReport }`: consumption, fill-ups, drains (with `engineOff` if it was with the engine off), idling, what was paid by currency and cost per kilometer |
| `GET /api/vehicles/:id/fuel/fills` | With a session | `?from&to` (up to 31 days) | `{ fills: FuelFill[] }`: the recorded fill-ups, each one with how much the tank went up according to the sensor (`detectedL`), and the detected fill-ups that were not recorded (`id` null) |
| `POST /api/vehicles/:id/fuel/fills` | `vehicles.manage` | `fuelFillSchema` | 201 `{ fill }`. 409 `fill_repeated` if it is already recorded |
| `PUT /api/fuel/fills/:id` | `vehicles.manage` | `fuelFillSchema` | `{ fill }` |
| `DELETE /api/fuel/fills/:id` | `vehicles.manage` | | 204 |
| `POST /api/fuel/fills/import` | `vehicles.manage` | `{ csv, zone }`: the text of a CSV file with headers in the first row (Vehicle or Plate, Date, Liters; and, if it has them, Time, Total, Currency, Odometer, Station, Note) and the time zone of its dates | `{ result: FuelImportResult }`: how many it recorded, how many were already there and which rows it did not understand, with their line number |
| `GET /api/fuel/settings` | With a session | | `{ settings: FuelSettings }`: the account's currency and time zone |
| `PUT /api/fuel/settings` | `vehicles.manage` | `fuelSettingsSchema` | `{ settings }` |

### Module G · Reports and dashboards

All reports return the same shape, `ReportDocument`: totals, an optional chart and tables with the type of each column. Dates go in ISO, durations in seconds, distances in meters and speeds in km/h; whoever displays it formats them. Trips count on the day they started, in the time zone asked for with `zone`.

`:type` is one of `trips`, `stops`, `mileage`, `speed`, `geofences`, `alarms`, `utilization`, `drivers` (requires module B) or `fuel` (requires module F). A report of a module the account does not have answers 404.

| Route | Permission | Takes | Returns |
|---|---|---|---|
| `GET /api/reports/:type` | With a session | `?from&to&zone` (up to 31 days) and, optionally, `groupId`, `vehicleIds` separated by commas, `speedLimitKmh` and `minStopMin` | `{ report: ReportDocument }` |
| `GET /api/reports/:type/export` | With a session | The same, plus `format` (`xlsx` or `pdf`) | The file, with its name in `Content-Disposition` |
| `GET /api/reports/schedules` | `reports.schedule` | | `{ schedules: ReportSchedule[], people }`. `people` are the people of the account who can receive a report |
| `POST /api/reports/schedules` | `reports.schedule` | `reportScheduleSchema` | 201 `{ schedule }` |
| `PUT /api/reports/schedules/:id` | `reports.schedule` | `reportScheduleSchema` | `{ schedule }` |
| `DELETE /api/reports/schedules/:id` | `reports.schedule` | | 204 |
| `POST /api/reports/schedules/:id/send` | `reports.schedule` | | `{ sentTo, schedule }`. Sends right now the report for the period that is due; 429 if it was just sent |
| `GET /api/dashboards` | With a session | | `{ dashboards: Dashboard[] }`, the person's own in that account |
| `POST /api/dashboards` | With a session | `dashboardSchema`. It shows all the vehicles, those of a group (`groupId`) or some chosen one by one (`vehicleIds`) | 201 `{ dashboard }` |
| `PUT /api/dashboards/:id` | With a session | `dashboardSchema` | `{ dashboard }` |
| `DELETE /api/dashboards/:id` | With a session | | 204 |
| `GET /api/dashboards/data` | With a session | `?from&to&zone` and, optionally, `groupId` or `vehicleIds` (separated by commas) | `{ data: DashboardData }`: totals for the period and for the previous one, each day, each vehicle and the alerts by type |

A scheduled report carries what whoever scheduled it can see, and only reaches people of the account. Whoever sees all the groups manages all the reports; the rest, only their own.

### Module H · Routes and logistics

These routes only exist for accounts with module H. The “With the link” routes do not ask for a session: the link's key goes in the body (or in the `X-Route-Token` header when uploading an image), and they have a limit of requests per address. A link that does not exist, was changed or expired always answers 404.

| Route | Permission | Takes | Returns |
|---|---|---|---|
| `GET /api/routes/pois` | With a session | | `{ pois: Poi[] }` |
| `POST /api/routes/pois` | `geofences.manage` | `poiSchema` | 201 `{ pois }` |
| `PUT /api/routes/pois/:id` | `geofences.manage` | `poiSchema` | `{ pois }` |
| `DELETE /api/routes/pois/:id` | `geofences.manage` | | 204 |
| `GET /api/routes/plans` | With a session | | `{ plans: RoutePlan[] }` |
| `POST /api/routes/plans` | `geofences.manage` | `routePlanSchema`: the path, the tolerance and the stops | 201 `{ plans }` |
| `PUT /api/routes/plans/:id` | `geofences.manage` | `routePlanSchema` | `{ plans }` |
| `DELETE /api/routes/plans/:id` | `geofences.manage` | | 204 |
| `GET /api/routes/line` | With a session | `?vehicleId&from&to` | `{ line, lengthM }`: the path the vehicle took in that period, simplified, to use it as a route |
| `GET /api/routes/nearest` | With a session | `?lat&lon` | `{ vehicles: NearbyVehicle[] }`: from the nearest to the farthest in a straight line; the available ones first |
| `GET /api/routes/trips` | With a session | `?from&to` | `{ trips: RouteTrip[] }`: the dispatches not closed yet and those of the period |
| `POST /api/routes/trips` | `geofences.manage` | `routeTripSchema`; with `planId`, the stops and the path come from the planned route | 201 `{ trip }` |
| `GET /api/routes/trips/:id` | With a session | | `{ trip }` |
| `PUT /api/routes/trips/:id/status` | `geofences.manage` | `{ status }`: `in_progress`, `done` or `cancelled` | `{ trip }` |
| `DELETE /api/routes/trips/:id` | `geofences.manage` | | 204 |
| `POST /api/routes/trips/:id/link` | `geofences.manage` | | `{ token }`: the key of the driver link; the previous one stops working |
| `PUT /api/routes/stops/:id` | `geofences.manage` | `routeStopUpdateSchema` | `{ trip }` |
| `POST /api/routes/stops/:id/link` | `geofences.manage` | | `{ token }`: the key of that delivery's public link; the previous one stops working |
| `GET /api/routes/stops/:id/proof/:kind` | With a session | `kind`: `photo` or `signature` | The image |
| `POST /api/routes/driver/view` | With the link | `{ token }` | `{ view: DriverTripView }` |
| `POST /api/routes/driver/status` | With the link | `{ token, status }`: `in_progress` or `done` | `{ view }` |
| `POST /api/routes/driver/stop` | With the link | `{ token, stopId, status, recipient, note }` | `{ view }` |
| `POST /api/routes/driver/proof` | With the link | The image as is (JPG, PNG or WebP), `?stopId&kind` and the key in `X-Route-Token` | 201 `{ view }` |
| `POST /api/routes/track/view` | With the link | `{ token }` | `{ view: DeliveryView }`: the delivery's status and, while it is on the way, where the vehicle is |

### Module I · Integrations

These routes only exist for accounts with module I. Managing it requires the `integrations.manage` permission. The keys (the API's, a sensor's, a webhook's secret) are returned only once, when they are created or changed: afterwards only their fingerprint is stored.

| Route | Permission | Takes | Returns |
|---|---|---|---|
| `GET /api/integrations/keys` | `integrations.manage` | | `{ keys: ApiKey[] }` |
| `POST /api/integrations/keys` | `integrations.manage` | `apiKeySchema` | 201 `{ keys, secret }`: `secret` is the whole key |
| `DELETE /api/integrations/keys/:id` | `integrations.manage` | | 204; the key stops working right away |
| `GET /api/integrations/webhooks` | `integrations.manage` | | `{ webhooks: Webhook[] }` |
| `POST /api/integrations/webhooks` | `integrations.manage` | `webhookSchema` | 201 `{ webhooks, secret }`: `secret` signs each notice |
| `PUT /api/integrations/webhooks/:id` | `integrations.manage` | `webhookSchema`; without `headers`, the headers that were there stay | `{ webhooks }` |
| `DELETE /api/integrations/webhooks/:id` | `integrations.manage` | | 204 |
| `POST /api/integrations/webhooks/:id/secret` | `integrations.manage` | | `{ secret }`; the previous one stops being valid |
| `GET /api/integrations/webhooks/:id/deliveries` | `integrations.manage` | | `{ deliveries: WebhookDelivery[] }`: the last 50 deliveries |
| `POST /api/integrations/webhooks/:id/test` | `integrations.manage` | | `{ deliveries }`, with the test notice already sent |
| `GET /api/integrations/automations` | `integrations.manage` | | `{ automations: Automation[] }` |
| `POST /api/integrations/automations` | `integrations.manage` | `automationSchema`. The action is to notify some emails or phones through a channel (`notify`), to notify one of the account's webhooks (`webhook`) or to open a work order (`order`). Through the Custom channel the destinations are optional: each one fills in its person variables, and with none it is sent once | 201 `{ automations }` |
| `PUT /api/integrations/automations/:id` | `integrations.manage` | `automationSchema` | `{ automations }` |
| `DELETE /api/integrations/automations/:id` | `integrations.manage` | | 204 |
| `GET /api/integrations/automations/:id/runs` | `integrations.manage` | | `{ runs: AutomationRun[] }`: the last 50 times it acted |
| `GET /api/integrations/sensors` | With a session | | `{ sensors: Sensor[] }` |
| `POST /api/integrations/sensors` | `integrations.manage` | `sensorSchema` | 201 `{ sensors, secret }`: `secret` is the sensor's key |
| `PUT /api/integrations/sensors/:id` | `integrations.manage` | `sensorSchema` | `{ sensors }` |
| `DELETE /api/integrations/sensors/:id` | `integrations.manage` | | 204 |
| `POST /api/integrations/sensors/:id/key` | `integrations.manage` | | `{ secret }`; the previous key stops being valid |
| `GET /api/integrations/sensors/:id/readings` | With a session | `?from&to` | `{ series: SensorSeries }` |
| `GET /api/integrations/export/:kind` | With a session | `kind`: `vehicles`, `drivers` or `geofences`; `?format=csv` or `xlsx` | The file |
| `POST /api/integrations/import/:kind` | `integrations.manage` | `{ csv }`, with the columns of `TRANSFER_INFO` | `{ result: ImportResult }`: what was created, what already existed and the failures row by row |

#### How a webhook arrives

What arrives in each notice, its headers, how the signature is checked and the retries are in [Webhooks](en/api/webhooks.md) ([in Spanish](es/api/webhooks.md)).

#### Public API · `/api/v1`

Another system uses it with an account key (`Authorization: Bearer gps_…`), without a session. How it is used (the key, the limit of 120 requests per minute, the errors and the events without repeats) is in [Public API](en/api/public-api.md) ([in Spanish](es/api/public-api.md)), and its full description, in OpenAPI format, at `/api/v1/openapi.json`.

| Route | Key | Takes | Returns |
|---|---|---|---|
| `GET /api/v1` | None | | Name, version and where the documentation is |
| `GET /api/v1/openapi.json` | None | | The OpenAPI 3 description |
| `GET /api/v1/vehicles` | Read | | `{ vehicles }`, with device, status, last position, odometer and engine hours |
| `GET /api/v1/vehicles/:id` | Read | | `{ vehicle }` |
| `GET /api/v1/vehicles/:id/positions` | Read | `?from&to` | `{ positions }` |
| `GET /api/v1/vehicles/:id/trips` | Read | `?from&to` | `{ summary, trips }` |
| `GET /api/v1/events` | Read | `?after&limit&vehicleId&type&alerts` | `{ events, last }`: from the oldest to the most recent; `last` is sent as `after` in the next request |
| `GET /api/v1/geofences` | Read | | `{ geofences }` |
| `GET /api/v1/groups` | Read | | `{ groups }` |
| `GET /api/v1/drivers` | Read; module B | | `{ drivers }` |
| `GET /api/v1/maintenance/orders` | Read; module E | `?status&vehicleId&from&to` | `{ orders }` |
| `GET /api/v1/routes/trips` | Read; module H | `?from&to` | `{ trips }` |
| `POST /api/v1/routes/trips` | Write; module H | `routeTripSchema` | 201 `{ trip }` |
| `POST /api/v1/vehicles/:id/fuel/fills` | Write; module F | `fuelFillSchema` | 201 `{ fill }` |
| `POST /api/v1/sensors/readings` | The sensor's (`sns_…`) | A reading `{ value, at? }` or a list of up to 500 | 201 `{ stored }` |

### Notifications

Each notification of the account says who is notified, about what and through which channel. Whoever administers the platform connects the channels; the account only uses the ones that are connected. A person only gets what concerns vehicles they can see.

| Route | Permission | Takes | Returns |
|---|---|---|---|
| `GET /api/notifications` | `notifications.manage` | | `{ notifications: AccountNotification[], options: NotificationOptions }`: the notifications and what their screen needs (connected channels, people and whether they have a phone, roles, alerts and the usage of the channels with a cap) |
| `POST /api/notifications` | `notifications.manage` | `accountNotificationSchema`: channel (`email`, `sms`, `webhook` or `push`), who (`everyone`, `roles`, `userIds` and, only in `email` and `sms`, `addresses`), about what (`events`, `ruleIds`) and about which vehicles (`groupIds` or `vehicleIds`) | 201 `{ notifications }` |
| `PUT /api/notifications/:id` | `notifications.manage` | `accountNotificationSchema` | `{ notifications }` |
| `DELETE /api/notifications/:id` | `notifications.manage` | | 204 |
| `POST /api/notifications/:id/test` | `notifications.manage` | | `{ deliveries: Delivery[] }`: sends a test message now to all its destinations and returns how it went |
| `GET /api/notifications/deliveries` | `notifications.manage` | | `{ deliveries: Delivery[] }`: the account's latest messages, where they went and how they ended |

Only whoever sees the whole account changes the addresses typed by hand (`addresses`). The Custom channel (`webhook`) calls the system that whoever administers the platform set up: if its address, headers or body use the person's data (`{{name}}`, `{{email}}`, `{{phone}}`, `{{phone_digits}}`, `{{language}}`), each person of the notification gets their own message; if not, a single one is sent per notification, and `options.customPerPerson` says so. Whoever sees only some groups or vehicles creates notifications for those, and sees and changes the ones that cover nothing else. Emails have a cap per hour and account; Twilio text messages, a monthly cap per account that the platform sets: what does not go out because of a cap stays in the log as rejected. Push reaches the people of the account who have the mobile app; while the app does not receive push notifications, nobody gets it and its test says so.

### Messages

Someone in the account writes a title and a text and sends them now, as is, through one or more channels, to everyone, to some roles or to some people of the account. The message is not kept: each delivery stays in the account's log with `source: "message"`, and the activity records who sent it, the title, the channels and to how many recipients.

| Route | Permission | Takes | Returns |
|---|---|---|---|
| `GET /api/messages` | `messages.send` | | `{ options: MessageOptions }`: the connected channels, the people (and whether they have a phone) and the roles |
| `POST /api/messages` | `messages.send` | `messageSchema`: `title` (up to 120 characters), `body` (up to 500), `channels` (one or more of `email`, `sms`, `webhook` and `push`) and who (`everyone`, `roles`, `userIds`) | `{ deliveries: Delivery[] }`: how each delivery went |

It only reaches people of the account, with the rules of the notifications: a confirmed email, and not disabled or blocked. Each channel reaches whoever can receive it there: their email, the phone in their profile, the phones where they signed in to the app (push, with `data.type = "message"`) or the system of the Custom channel. Before sending, all the channels are checked: if one is off, has nobody to reach or would go over its cap, it answers 400 without sending anything, and the error says which channel and why.

### Groups, users and roles

| Route | Permission | Takes | Returns |
|---|---|---|---|
| `GET /api/groups` | With a session | | `{ groups: VehicleGroup[] }` |
| `POST /api/groups` | `vehicles.manage` | `groupSchema` | 201 `{ group }` |
| `PATCH /api/groups/:id` | `vehicles.manage` | `groupSchema` | `{ groups }` |
| `DELETE /api/groups/:id` | `vehicles.manage` | | 204 |
| `GET /api/members` | `members.manage` | | `{ members, invitations, roles }` |
| `POST /api/members/invitations` | `members.manage` | `inviteSchema`. With `groups` as `null` the person sees the whole account; with a list they see those groups and, in addition, the standalone vehicles in `vehicles` | 201 `{ invitation }` |
| `DELETE /api/members/invitations/:id` | `members.manage` | | 204 |
| `PATCH /api/members/:id` | `members.manage` | `memberUpdateSchema`: the role, the groups (`groups`), the standalone vehicles (`vehicles`) or the block | 204 |
| `DELETE /api/members/:id` | `members.manage` | | 204 |
| `POST /api/roles` | `members.manage` | `roleSchema` | 201 `{ roles }` |
| `PATCH /api/roles/:id` | `members.manage` | `roleSchema` | `{ roles }` |
| `DELETE /api/roles/:id` | `members.manage` | | 204 |
| `GET /api/invitations/:id` | Public | | `{ invitation: InvitationPreview }` |
| `POST /api/invitations/:id/accept` | With a session | | 204 |
| `GET /api/audit` | `audit.view` | `?limit&before` | `{ entries: AuditEntry[] }` |
| `GET /api/account/summary` | | | `{ summary: AccountSummary }`: vehicles, the ones reporting, people and events of the last day, counting only what the person can see |

Creating, renaming and deleting groups also requires seeing all the groups of the account.

### Platform console

Only for whoever administers the platform: the first person who signed up and confirmed their email. For everyone else these routes answer 404.

| Route | Takes | Returns |
|---|---|---|
| `GET /api/admin/stats` | | `{ stats: PlatformStats }` |
| `GET /api/admin/audit` | `?limit&before` | `{ entries: AuditEntry[] }`: what was done from the platform's administration |
| `GET /api/admin/accounts` | `?search&limit&offset` | `{ accounts: AdminAccount[] }` |
| `GET /api/admin/accounts/:id` | | `{ account: AdminAccountDetail }` |
| `PATCH /api/admin/accounts/:id` | `accountAdminSchema` | `{ account }` |
| `POST /api/admin/users/:id/ban` | `{ banned, reason }` | 204 |
| `POST /api/admin/accounts/:id/delete` | `{ word: "ELIMINAR" }` (or `DELETE`) | 204. Deletes the account with its vehicles, devices, history, files and activity log; its people stay. 403 if its owner administers the platform |
| `POST /api/admin/users/:id/delete` | `{ word: "ELIMINAR" }` (or `DELETE`) | 204. Deletes the person and the accounts they own; they only leave the other ones. 403 if they administer the platform |
| `GET /api/admin/settings` | | `{ settings: PlatformSettings }`. The keys do not come: only whether one is saved |
| `PUT /api/admin/settings/:section` | The section's schema: `general`, `passwords`, `mail`, `storage`, `backups`, `channels`, `oauth` or `mailTemplates` | `{ settings }`. It applies from that moment. In `backups`, `cron` is a five-field schedule expression, in UTC, with at least one hour between backups. In `storage`, `provider` is one from the list of providers and `flags` are the additional arguments for rclone, one per element: the ones the platform does not accept and the ones rclone does not know are rejected. In `channels.webhook` (Custom), `method` is `POST`, `GET` or `PUT`; `url`, `headers` (without the field the saved ones are kept, and of them only the names come back in `headerNames`) and `body` can carry `{{name}}` variables from `CUSTOM_VARIABLES`, except in the server of the address; an empty body sends all the variables as JSON. In `oauth`, each service (`google`, `github`, `facebook`, `apple`, `custom`) carries its client ID and its secret (in Apple, the contents of the `.p8` file, with `teamId` and `keyId`; in `custom`, `name`, `issuer` and `scopes`); the secrets do not come back, only `hasSecret`. In `mailTemplates`, per email (`MAIL_TEMPLATES`) and per language, `subject`, `heading`, `body` and `action` (the button's text): only what was changed; what is missing goes out with the default text. Each field can use the `{{name}}` variables of that email (`MAIL_TEMPLATE_VARIABLES`) and no other |
| `DELETE /api/admin/settings/:section` | | `{ settings }`. The section goes back to its defaults and its saved keys are deleted |
| `POST /api/admin/settings/mail/test` | | `{ sentTo }`: sends a test email to whoever asks for it |
| `GET /api/admin/settings/mail/templates` | | `{ templates }`: each email the platform writes, with its variables, whether it has a button and its default text in each language |
| `POST /api/admin/settings/storage/test` | Optional: the `storage` data as it is in the form, to test it without saving it. Without `secretAccessKey` the saved key applies. Without a body, what is saved is tested | 204 if it writes, reads and deletes in the external storage; 400 with the reason if not |
| `POST /api/admin/channels/:channel/test` | `{ to }`: an email or a phone, depending on the channel (`email`, `sms`); in `webhook`, optional, an email or a phone that fills in its person variables. `push` answers 400 until the mobile app receives push notifications | `{ sentTo }`: sends a test message now with what is saved. 400, with the reason the service gave, if it did not go out |
| `GET /api/admin/notifications` | | `{ notifications: SystemNotification[], deliveries: Delivery[] }`: the system notifications and their latest messages |
| `POST /api/admin/notifications` | `systemNotificationSchema`: channel (`email`, `sms` or `webhook`), destination (in `webhook`, optional: an email or a phone for its variables) and what it notifies about (`SYSTEM_EVENTS`) | 201 `{ notifications }` |
| `PUT /api/admin/notifications/:id` | `systemNotificationSchema` | `{ notifications }` |
| `DELETE /api/admin/notifications/:id` | | 204 |
| `POST /api/admin/notifications/:id/test` | | `{ deliveries }`: sends a test message now to that destination |
| `GET /api/admin/backups` | | `{ info: BackupsInfo }`: the backups, whether one is running, when the next one is due, whether restoring is possible (`canRestore`: the platform has access to the databases) and how the last restore is going (`restore`) |
| `POST /api/admin/backups` | | 202 `{ info }`: starts a backup. 409 if one is already running |
| `POST /api/admin/backups/discover` | | `{ found, added, info }`. It searches the `backups/` folder of the external storage for the complete backups that are not in the list and adds them as `imported`. `found` are the ones that are there; `added`, the new ones. 400 if the storage is not set up or does not respond |
| `POST /api/admin/backups/:id/restore` | `{ word: "RESTAURAR" }` | 202 `{ info }`. It first makes a backup of everything as it is and leaves the request, which the platform restores on its own (ADR-0009): it restores on the side without stopping serving and restarts for a moment to swap the databases; `info.restore` says how it is going. 400 if this server has no access to the databases or the backup is not complete; 409 if a restore or a backup is already running |
| `DELETE /api/admin/backups/:id` | | 204. Deletes it from the server and from the external storage |
| `GET /api/admin/backups/:id/files/:name` | | One of the backup's files |
| `GET /api/admin/updates` | | `{ updates: UpdateStatus }`: the version that is running (`current`), the latest release of the repository in `UPDATE_REPOSITORY` (`latest`, with its name, notes, address and date), whether it is newer (`available`), when it was checked and why the last check failed (`error`: `unreachable`, `rate_limited`, `unexpected`). `install` says how it is installed (`mode`: `console`, from the console; `manual`, by hand, as with Dokploy; `source`, built from the code) and how the last requested installation is going or how it ended (`last`). It checks GitHub if the last time was more than an hour ago |
| `POST /api/admin/updates/check` | | `{ updates }`: checks now, unless it was checked less than a minute ago |
| `POST /api/admin/updates/install` | `{ version }`, the latest published one | 202 `{ updates }`. It first makes a backup of everything (kind `pre_update`) and leaves the request to the helper, which installs the version and goes back to the previous one if it does not start (ADR-0004). 400 if it is not the latest version newer than the installed one, or if the installation is not updated from the console; 409 if an update, a restore or a backup is already running |
| `GET /api/admin/simulator/meta` | | `{ meta: SimulatorMeta }`: the brands the simulator speaks (with the format of their identifier and what each one carries), the address given to real devices to reach this platform (`host`, which each simulated device starts with), and how many simulated devices are running (`running`). `routing` says whether there is a routing service to trace along streets and `placeSearch`, whether the address service searches for places |
| `GET /api/admin/simulator/routes` | | `{ routes: SimRouteSummary[] }`: the routes the simulated devices travel |
| `POST /api/admin/simulator/routes` | `simRouteSchema`: name, the points marked (`waypoints`), whether it goes along streets (`snapped`), the path (`line`) and the seconds accumulated at each point (`secs`, or `null` to go at cruising speed) | 201 `{ route: SimRoute }` |
| `GET /api/admin/simulator/routes/:id` | | `{ route: SimRoute }`: the route with its points and its path, to edit it |
| `PUT /api/admin/simulator/routes/:id` | `simRouteSchema` | `{ route }`. The simulated devices that travel it start again on the changed path |
| `DELETE /api/admin/simulator/routes/:id` | | 204. 409 `route_in_use` if a simulated device travels it |
| `POST /api/admin/simulator/route-line` | `{ points: [{ lon, lat }] }`, from 2 to 25 | `{ trace: SimTrace }`: the path along streets that goes through those points, with its seconds and its length, requested from the routing service. It saves nothing. 400 `routing_off` if the service is off and `no_route` if there is no way; 502 `routing_failed` if it did not respond |
| `GET /api/admin/simulator/trip-line` | `?vehicleId=&from=&to=` | `{ line, lengthM }`: the path a vehicle of the owner's account took in that period, to use it as a route. 400 if there is no trip |
| `GET /api/admin/simulator/places` | `?q=` | `{ places: SimPlace[] }`: places that match a typed address, the most likely one first. It is requested on submit, never while typing. 400 `places_off` if the address service is off; 502 `places_failed` if it did not respond |
| `GET /api/admin/simulator/simulations` | | `{ simulations: SimulationSummary[] }`: each simulated device with its status |
| `POST /api/admin/simulator/simulations` | `simulationSchema`: name, brand (`modelId`), identifiers, the server and the port it connects to (`host` and `port`), seconds between reports, route and how it travels it (`scenario`: speed, end of the route, pauses, what the device reports —fuel, driver key, numbered parameters— and `actions`, what happens on the way: stops, fuel fill-ups and drains, speeding, the engine start disabled, towing, alarms, signal loss, a driver change and fault codes, each thing at its meters from the start) | 201 `{ simulation: SimulationDetail }`. 409 if an identifier is already in another simulation. 400 `not_carried` if the route asks for something that brand does not carry. The identifier is registered separately, with `POST /api/vehicles`, like a real GPS |
| `GET /api/admin/simulator/simulations/:id` | | `{ simulation: SimulationDetail }`: whether its server is this platform (`toPlatform`), its route with the place of each thing that happens on it (`route.marks`), where each device is, its fuel, what was sent and what it keeps while without signal, what the platform received and how long it took, and its log |
| `PUT /api/admin/simulator/simulations/:id` | `simulationSchema` | `{ simulation }`. If it was running, it starts again with what changed |
| `DELETE /api/admin/simulator/simulations/:id` | | 204. If it was running, it stops it first. The vehicle and its history are not touched |
| `POST /api/admin/simulator/simulations/:id/run` | `{ run }` | `{ simulation }`: starts it or stops it. 400 when starting if the simulator does not speak its brand yet or its route no longer exists |
| `POST /api/admin/simulator/simulations/:id/inject` | `simInjectSchema`: `{ kind: "alarm", alarm }`, `{ kind: "engineLock", on }`, `{ kind: "theft", seconds }`, `{ kind: "fuel", pct, seconds }` (negative drains) or `{ kind: "disconnect", seconds }` | `{ simulation }`: it does it right away on the devices of that simulation. 409 `not_running` if it is stopped; 400 `not_carried` if the brand does not carry it and `no_tank` if the device does not report fuel |
| `POST /api/admin/simulator/simulations/:id/backfill` | `{ hoursAgo }`, from 0 to 720; 24 by default | `{ simulation, reports }`: sends a whole lap of its route as a trip that ended that many hours ago, with the time each report would have had. 409 `not_running` or `not_connected`; 400 `backfill_too_long` if it would be more than 5000 reports |
| `POST /api/admin/simulator/run` | `{ run }` | `{ simulations }`: starts or stops all of them; the ones that cannot start, because of their brand or their route, stay stopped |

### Live channel

| Route | Who | What it is |
|---|---|---|
| `GET /api/live` | With a session | WebSocket. The server sends `LiveMessage` messages; the client sends nothing |

Messages that arrive through the channel:

| `type` | When | What to do |
|---|---|---|
| `hello` | On connecting | Nothing |
| `position` | A vehicle reported | Update its `state` |
| `device` | A vehicle's device changed | Update its `device` |
| `vehicles_changed` | A vehicle or a group was created, edited or deleted | Request the vehicles and the groups again |
| `geofences_changed` | A geofence changed | Request the geofences again |
| `event` | An event occurred | Show it if it calls for attention (`ALERT_EVENTS`) |
| `incidents_changed` | Module A: an incident was opened or changed | Request the incidents again |
| `security_changed` | Module A: a vehicle's lock or recovery mode changed | Request its `security` again |
| `drivers_changed` | Module B: the drivers or who is driving changed | Request the drivers again |

If the server closes the channel with code 4001, the person's access changed: connect again and request `GET /api/me` again. On any other drop, reconnect with a growing wait and request the vehicles again.

## Session

The routes under `/api/auth/` are served by the session library. The ones the web app and the apps use:

| Route | What for |
|---|---|
| `POST /api/auth/sign-up/email` | Sign-up. It carries `name`, `email`, `password` and `legalVersion`, the version of the terms the person accepted |
| `POST /api/auth/sign-in/email` | Sign in with email and password |
| `POST /api/auth/sign-in/social` | Sign in with another service: `provider` (one of `signIn` from `GET /api/config`), `callbackURL` and `errorCallbackURL`. It returns the service's address (`url`) to take the person to. Only whoever already has an account signs in, unless it carries `requestSignUp: true` and `additionalData: { legalVersion }`: that is how the web app's sign-in and sign-up ask for it, which show the terms next to the buttons, and whoever had no account gets one on the way back. If something fails, the service sends the person back to `errorCallbackURL` with `?error=` (`signup_disabled`, `account_not_linked`, `LEGAL_NOT_ACCEPTED`, `REGISTRATION_CLOSED`…) |
| `GET /api/auth/callback/:provider` | The return address that is registered in each service |
| `POST /api/auth/one-time-token/verify` | The mobile app exchanges the pass from `POST /api/app/oauth` (`{ token }`) for its session's cookie. A pass works only once: the second attempt answers 400. `GET /api/auth/one-time-token/generate` cannot be used from outside: it answers 400 |
| `POST /api/auth/sign-out` | Sign out |
| `GET /api/auth/passkey/generate-register-options` | Options to create a passkey (WebAuthn), with a session less than a day old. It leaves a cookie with the challenge, which comes back in the verification |
| `POST /api/auth/passkey/verify-registration` | Saves the passkey: `response`, what the browser returned, and `name`, optional |
| `GET /api/auth/passkey/generate-authenticate-options` | Options to sign in with a passkey, without a session or an email. It leaves a cookie with the challenge |
| `POST /api/auth/passkey/verify-authentication` | Sign in with a passkey: `response`. It opens the same session as the email and the password |
| `GET /api/auth/passkey/list-user-passkeys` | The person's own passkeys: `id`, `name`, `createdAt`, `deviceType`, `backedUp` (synced) and `aaguid` |
| `POST /api/auth/passkey/update-passkey` | Rename one of their own: `id` and `name` |
| `POST /api/auth/passkey/delete-passkey` | Delete one of their own: `id` |
| `GET /api/auth/verify-email` | The link in the verification email |
| `POST /api/auth/send-verification-email` | Send the verification email again |
| `POST /api/auth/change-password` | Change one's own password: `currentPassword`, `newPassword` and `revokeOtherSessions`, which ends the person's other sessions; the request's session goes on with a new cookie. The new one meets `passwordPolicy` or it answers 400 with `code: "password_policy"`. With the wrong current one it answers 400 with `code: "INVALID_PASSWORD"`; without a password (`me.user.hasPassword` false), with `code: "CREDENTIAL_ACCOUNT_NOT_FOUND"` (ADR-0028). When it is changed, the platform sends the person the `passwordChanged` email |
| `POST /api/auth/request-password-reset` | Request the email to change the password: `email` and `redirectTo`. For whoever has no password, the link creates one |
| `POST /api/auth/reset-password` | Change the password with the link in the email. It ends all the person's sessions and sends them the `passwordChanged` email |
| `POST /api/auth/delete-user` | Delete one's own account, with the password; whoever has no password (`me.user.hasPassword` false), without it and with a session less than a day old. Whoever administers the platform cannot: it answers 403 with `code: "PLATFORM_OWNER"` |

The `/api/auth/passkey/*` routes only answer if `GET /api/config` says `passkeys: true`: the platform has HTTPS and a domain name (or is `localhost`), and the console did not turn them off (`passkeysEnabled` in the `general` section). If not, they answer 404 with `code: "passkeys_off"`. Each passkey asks for Face ID, a fingerprint or a PIN, and belongs to the domain of `PUBLIC_URL`: if the installation changes domain, they stop working (ADR-0020).

The app creates passkeys on the `/app-passkey` page, which it opens in the system's sign-in window in ephemeral mode. There the person signs in again and creates the passkey. The page ends that session and goes back to `opengps://passkey?created=1`, or to `opengps://passkey?error=` with `access_denied` (the person canceled) or `unavailable` (the platform or the browser does not have passkeys) (ADR-0023). The app lists, renames and deletes them with its own session and the routes above, which do not ask for a session less than a day old (ADR-0024).

The `/api/auth/organization/*` and `/api/auth/admin/*` routes are not available: they answer 404. Accounts, users and roles are managed with the routes in this document.
