# ADR-0016: The map of the app for iPhone, with MapLibre React Native

- **Status:** Accepted
- **Date:** 2026-11-26
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The web app draws the map with MapLibre GL and the style the platform gives (`mapStyleUrl`
from `GET /api/config`). The app for iPhone needs the same map, live and in the history: the
vehicles clustered when the map zooms out, each one with the color of its status, the arrow
of its heading and its name, and the trip of the chosen one.

## Options considered

### MapLibre React Native (`@maplibre/maplibre-react-native`)

- For: the same engine as the web app, native. It uses the same style and the same tiles,
  with no keys from any service, and the layers are written as on the web.
- Against: it is a native module, so the app is rebuilt when it changes.

### `react-native-maps`

- For: it looks like the system's maps.
- Against: it does not use the platform's style, on Android it asks for a Google key and it
  does not cluster the vehicles on its own.

### MapLibre GL JS inside a WebView

- For: it reuses the web app's code.
- Against: on the phone it is slower, uses more memory, the gestures feel worse and the
  page and the app have to pass messages to each other.

## Decision

MapLibre React Native, with the style from `mapStyleUrl`. The app's layers
(`apps/mobile/src/map/layers.ts`) follow the web app's: clusters, color by status, heading
arrow, name and trip.

## Consequences

- The app's map changes along with the platform's style, without publishing the app.
- The heading arrow goes as an image of the app (`assets/arrow.png`), with a name of its own,
  because the style already brings an arrow for one-way streets.
- MIT license, from the MapLibre organization (#111).
