# Brand

The name is **OpenGPS**, in one word.

| File | What it is |
|---|---|
| [icon.svg](icon.svg) | The icon: a location pin with an orbit, in the signal color, without a background. It is the icon of the browser tab and the logo beside the name. |
| [apple-touch-icon.png](apple-touch-icon.png) | The icon with its dark background, 180 × 180, for the home screen of an iPhone. |
| [theme.css](theme.css) | The colors and the typefaces, as a Tailwind theme. |
| [app-store.svg](app-store.svg), [google-play.svg](google-play.svg) | The marks of the stores, for the buttons that lead to the apps ([ADR-0033](../adr/0033-enlaces-a-las-apps.md)). They belong to Apple and Google. |

## Colors

The ones of the light mode. [theme.css](theme.css) has all of them.

| Use | Color |
|---|---|
| Signal: the icon and the accents | `#3ddc97` |
| Signal, as text on a light background | `#0c7a4d` |
| Ink: the text, the buttons and the dark panels | `#101623` |
| Canvas: the background of the page | `#f4f6fa` |
| Surface: cards and dialogs | `#ffffff` |
| Line: borders | `#e2e6ee` |
| Moving | `#12a065` |
| Idling | `#d08700` |
| Stopped | `#3f7fd1` |
| Offline | `#8a94a6` |
| Danger | `#cf3a32` |

## Typefaces

- **Instrument Sans**, for the texts.
- **JetBrains Mono**, for the numbers and the code.

Both have the SIL Open Font License 1.1.

## How it is used

This folder is the package `@opengps/brand` of the workspace ([ADR-0037](../adr/0037-repository-layout.md)). The web app and the public site take the files from here, so a change shows in both:

```css
@import "@opengps/brand/theme.css";
```

```ts
import icon from "@opengps/brand/icon.svg";
```

The image of the platform copies this folder to build the web app (`deploy/opengps.Dockerfile`).

## Copies

These have their own copy. If the icon or the colors change, change them too:

- `apps/mobile/assets/`: `icon.png`, `adaptive-icon.png` and `notification-icon.png`, the icons of the app.
- `apps/mobile/src/lib/theme.ts`: the colors of the app.
- `apps/web/src/styles.css`: the palette of the dark mode, and the one of the panels that are dark in both modes.
- `docs/play-store/graphics/`: the icon and the feature graphic of Google Play.
