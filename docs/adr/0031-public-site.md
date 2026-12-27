# ADR-0031: Public site in `apps/site`, with Vite + React and GitHub Pages

- **Status:** Accepted. Superseded by ADR-0032 in one point: if the browser speaks neither Spanish
  nor English, `/` leads to English. Superseded by ADR-0038 in another: the site is published from
  `Open-Layer/OpenGPS`, and the DNS points to `open-layer.github.io`
- **Date:** 2026-11-28
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

OpenGPS has no public site. `opengps.dev` goes through Cloudflare and answers 404, and the platform
lives at `app.opengps.dev`. A site is wanted that presents the project and its modules, with
complete documentation in Spanish and in English (#189).

Today there is little documentation, and only in Spanish:

- `deploy/README.md`: installing, updating, backups and restoring.
- `docs/API.md`: the API contract for the web app and the apps.

There is no user manual.

The site is not part of the platform. Each installation carries its own web app (`apps/web`), with
its legal texts and its owner, but the site belongs only to the project.

## Options considered

### Where the code lives

- **`apps/site` in this repo.** For:
  - it reuses without copying the modules' texts (`packages/shared`), the logo, the colors and the
    stores' screenshots (`apps/mobile/store/`);
  - the same CI and the same way of working apply.

  Against: changing a text of the site goes through an issue, a PR and CI, like the code.
- **A separate repo**, like Dokploy (`dokploy/website`, with the site and the documentation
  together). For: its own pace and license. Against: texts and logo have to be copied, and they
  fall out of sync, and the governance and the CI have to be repeated.

### What it is made with

- **Vite + React, like the web app**, generating each page's HTML when building. For: no new
  dependencies for the site, because Vite, React, React Router, i18next and Tailwind are already
  in the web app. Vite also builds for the server, and `react-dom/server` generates the HTML.
  Against: the step that writes each page's HTML is code of our own.
- **Astro or another static site generator.** For: made for content sites. Against: new
  dependencies and a way of working different from the web app's.

### Where it is published

- **GitHub Pages**, with the domain `opengps.dev`. For: free for a public repo and it is published
  from an Action. Against: there are no redirects and no choosing the language on the server.
- **Cloudflare Pages.** Similar and with more control, but it connects another account to the repo.
- **The server, with Caddy.** It adds no services, but it adds load to the platform's server and
  to its maintenance.

### Where the documentation's files live

- **Everything in `docs/es/` and `docs/en/`.** A single source, which can also be read on GitHub.
  The installation guide moves there. Against: AGENTS.md §5 and §12 change, and the guide has to be
  moved.
- **The manual in `docs/`, and the installation in `deploy/README.md`** with its English version.
  It does not move the guide, but the documentation ends up in two places, with different formats.
- **Everything inside `apps/site/`.** The site owns its content, but the documentation ends up
  inside an app, where whoever reads on GitHub does not look for it.

## Decision

### The site

- **Code:** in `apps/site` (`@opengps/site`), inside the pnpm workspace.
- **Stack:** Vite + React and Tailwind, in the same versions as the web app.
  - When building, Vite generates the browser's version and Node's.
  - A script writes each page's HTML with Node's.
  - Each page arrives with its content, for the search engines and without waiting for anything.
  - The pages carry no JavaScript: they show nothing that reacts. React only draws them in the
    browser in development. If a page comes to need it, it is added to that page alone.
  - No React Router or i18next: the routes are a table, and the texts, an object per language with
    the same keys, which TypeScript checks.
- **Languages:** Spanish at `/es/` and English at `/en/`.
  - Each page links to its version in the other language.
  - `/` leads to the browser's language, or to Spanish if it is neither of the two. It also shows
    the two links, for whoever has no JavaScript.
- **Pages:**
  - the home page;
  - the modules, which come from `packages/shared`;
  - the documentation.

  “Create account” leads to `app.opengps.dev`.
- **No copying** (AGENTS.md §8): what the site shares with the web app (logo, colors, typefaces) is
  moved to a common place in the issue that needs it.

### The documentation

- **Source:** all the public documentation lives in Markdown in `docs/es/` and `docs/en/`.
  - The two folders have the same pages, with the same file name.
  - The site does not build if a page is missing its version in the other language.
- **It is complete:** it covers everything a person can do with OpenGPS.
  1. **Getting started:** what it is, creating an account and adding the first GPS.
  2. **Using the platform:** the live map, the history, the geofences, the alerts and the
     events, sharing the location and the notifications.
  3. **The modules:** one page for each of the nine.
  4. **The apps** for iPhone and Android.
  5. **Managing an account:** users, roles, groups, notifications, activity and profile.
  6. **GPS devices:** which ones work and how to set them up.
  7. **Installing on your own server:**
     - preparing the server and choosing the way to install;
     - the variables;
     - updating, backups and restoring;
     - moving an installation;
     - what to do if something does not work.
  8. **Running the platform:** the console of whoever operates the installation.
  9. **The public API and the webhooks** (`/api/v1`), to integrate other systems.
- **The installation guide moves** from `deploy/README.md` to section 7.
  - `deploy/README.md` stays as a short page that leads to that section.
  - It keeps the heading “Instalar una versión nueva”, because the versions already installed link
    to it from the console.
- **`docs/API.md` remains the internal contract** between the platform, the web app and the apps,
  and is not published. Its part about the public API moves to section 9.

### How it is published

- **GitHub Pages**, from `.github/workflows/site.yml`.
  - It uses the official GitHub Pages Actions, pinned by SHA like the others.
  - It publishes on merging to `main` changes in `apps/site/`, `docs/es/`, `docs/en/` or
    `packages/shared/`, and also by hand.
  - Domain `opengps.dev`; `www.opengps.dev` leads to the same site.
- **Outside the platform:**
  - the site does not go into the platform's image, or into `deploy/`, or into the releases
    (ADR-0003);
  - it has no version of its own;
  - the CI's `lint`, `typecheck` and `build` check it like the other parts of the workspace.

## Consequences

- **A change that alters what the documentation describes updates it in the same PR, in both
  languages.** This is added to the Definition of Done (AGENTS.md §4 and the PR template).
- **AGENTS.md changes in the PR that makes each point true:**
  - §10 adds `apps/site/` and `docs/{es,en}/`;
  - §5 and §12 point to the guide in `docs/` when it moves.
- **To read the documentation's Markdown** (tables, code, links, images) a library or a reader of
  our own will be needed. It is decided in its issue, with its options (AGENTS.md §7).
- **Angel's steps, only once:**
  - on GitHub, Settings → Pages → Source “GitHub Actions”, domain `opengps.dev` and “Enforce HTTPS”.
    It is worth verifying the domain in the account, so that nobody else uses it on GitHub Pages;
  - on Cloudflare, `opengps.dev` and `www` become a CNAME to `afigueroahn.github.io`, in “DNS only”,
    so that GitHub can issue the certificate.
- **The documentation comes from `main`:** between a change and its release, it can describe
  something that is not published yet.
- **If the site grows** (blog, pricing, people who do not program editing it), it can move to a
  repo of its own: it is static and stands apart.
- **It is built in parts of up to 400 lines**, each with its issue:
  1. `apps/site` with `/`, `/es/` and `/en/` and the home page, published at `opengps.dev`;
  2. the modules page;
  3. the documentation reader (with the Markdown decision) and section 1;
  4. moving the installation guide and its English version;
  5. one part for each of the other sections, in both languages at once.
