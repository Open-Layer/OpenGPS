# ADR-0037: The repository follows the layout of the Open-Layer projects

- **Status:** Accepted
- **Date:** 2026-12-26
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

OpenGPS moved to `Open-Layer/OpenGPS` (#4). The projects of the organization share a layout,
which comes from its template and from OpenSMS:

- The root only has the files that GitHub, the editors and the agents look for there.
- The contribution guide, the security policy and the issue and pull request templates are the
  organization's, in `Open-Layer/.github`.
- `docs/` has an index, the ADRs with their own index, the brand and what the stores ask for.

OpenGPS had its own layout: the brand inside `packages/shared/`, the store listings inside the app
(`apps/mobile/store/`, ADR-0030), and its own `CONTRIBUTING.md`, `SECURITY.md`, `CODEOWNERS` and
templates, in Spanish.

The maintainer decided to follow the layout of the organization, with the brand in `docs/brand/`.

## Options considered

Only the brand had more than one way. The web app and the public site are built with it: the icon,
the marks of the stores, and the colors and typefaces as a Tailwind theme.

- **`docs/brand/` as a package of the workspace**, `@opengps/brand`. There is one copy, and both
  import it by the name of a package, as before. Against: `docs/` has a `package.json`, and the
  image of the platform has to copy that folder.
- **`docs/brand/` as the original, with a copy in each app**, as OpenSMS does. No package, but two
  copies to keep the same by hand, when the project shares them to avoid exactly that (ADR-0031).
- **A relative path from each app.** No package and no copies, but the paths leave the folder of
  each app, and the icon of the page cannot be served that way during development.

## Decision

- **Brand:** `docs/brand/`, as the workspace package `@opengps/brand`. `packages/shared/` keeps the
  schemas, the types and the texts.
- **Stores:** `docs/app-store/` and `docs/play-store/`, each with its listing in Spanish and
  English, its screenshots and its answers. The notes for the review, which both stores use, are
  in `docs/app-store/`.
- **Community files:** the repository has no `CONTRIBUTING.md`, `SECURITY.md` or issue and pull
  request templates of its own, so the organization's apply. `CODEOWNERS` is in `.github/` and
  names the team `@Open-Layer/maintainers`. How to publish a version, which was in
  `CONTRIBUTING.md`, is in `docs/releases.md`.
- **Indexes:** `docs/README.md` lists the documentation, and `docs/adr/README.md` the ADRs.
- **Language:** the new files are written in English, as in the other projects of the
  organization.
- **Copyright:** `NOTICE` names Grupo EFE, S.A.

## Consequences

- The web app and the site import `@opengps/brand/…`. The image of the platform copies
  `docs/brand/`, the only folder of `docs/` it needs, and `.dockerignore` lets it through.
- The paths in the previous ADRs and in the changelog, such as `packages/shared/brand/` and
  `apps/mobile/store/`, are the old ones.
- The pull request template had the project's Definition of Done. It is still in `AGENTS.md` §18,
  and the template of the organization has a shorter list.
- The issue templates are in English, and there is none for technical debt.
- `CONTRIBUTING.md` said that the project is developed with the assistance of AI, under human
  review. That text is gone with the file: `AGENTS.md` and the standards of the organization say
  how agents work here.
- Changes ADR-0030 in where the listings are, ADR-0033 in where the marks of the stores are, and
  ADR-0007 in which `CONTRIBUTING.md` applies.
