# ADR-0039: English is the language of the repository

- **Status:** Accepted
- **Date:** 2026-12-27
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The repository was written in Spanish: the README, the changelog, the ADRs, the API contract, the
contribution guide and the issues. The code, its comments and `AGENTS.md` were already in English,
and the product and its documentation are in Spanish and English (AGENTS.md §12).

The other projects of the Open-Layer organization are in English, and so are its standards and its
templates (ADR-0037). A repository in Spanish leaves out the people who could read and contribute to
it from the organization and from outside.

## Options considered

- **Everything in English.** One language for whoever arrives from the organization or from
  GitHub. Against: 36 ADRs, the changelog and the contract have to be translated at once, and a
  translation can carry mistakes.
- **English only from now on**, with what exists left in Spanish. No translation, but the
  repository stays in two languages for good, and the oldest decisions are the hardest to read.
- **Leave it in Spanish.** No work, but it is the only project of the organization that is not in
  English.

## Decision

- **English** for what is written for whoever works on the project: the README, the changelog, the
  ADRs, the API contract, the documents of `docs/` outside `es/`, the issues, the pull requests and
  the commit messages.
- **Spanish and English** for what is written for whoever uses the product, as before: the
  documentation of `docs/es/` and `docs/en/`, the texts of the web app, the apps, the site, the
  emails and the reports, the legal texts, and the store listings.
- **The ADRs up to 0036 are translated, not rewritten:** each one says what it said, with the same
  status, date and numbers. Their files take English names.

## Consequences

- The names of the ADR files change, so a link from outside to one of them stops working. Inside
  the repository they are referred to by number, such as ADR-0031, which does not change.
- The Spanish originals are in the history of the repository, and in `afigueroahn/OpenGPS` up to
  v0.19.0 (ADR-0038).
- `apps/server/test/contract.test.ts` reads two headings and the version from `docs/API.md`: it
  now looks for them in English.
- `deploy/README.md` keeps the anchor `#instalar-una-versión-nueva`, which the consoles installed
  before 0.20.0 link to.
- The notes of the releases, which come from the changelog, are in English from the next version.
