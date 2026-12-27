# ADR-0035: The documentation is read with `marked`

- **Status:** Accepted
- **Date:** 2026-11-29
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

ADR-0031 left the documentation in Markdown, in `docs/es/` and `docs/en/`, for the site to write
it as HTML when building. The installation guide, which will move there, already uses headings,
lists, tables, code blocks and links, and the manual will add images. The reader the web app has
for the legal texts only understands headings, paragraphs, lists and bold (#218).

## Options considered

- **`marked`** (MIT, no dependencies, up to date). It understands GitHub's Markdown, tables
  included, and lets you change how it writes each part.
- **`markdown-it`** (MIT, 6 dependencies). Similar, with more dependencies and plugins for the
  rest.
- **`unified` with `remark` and `rehype`** (MIT). The most flexible, with dozens of dependencies.
- **A reader of our own**, with no dependencies, but with tables, code, links and images to write
  and maintain.

## Decision

- **`marked`**, only in `apps/site` and only when building: it does not reach the browser or the
  web app.
- **Location:** each page is in `docs/<language>/<section>/<page>.md`, and the site writes it to
  `/<language>/docs/<section>/<page>/`. The menu (`apps/site/src/docs.ts`) says which sections and
  pages there are, and in what order. Each page's title is its first `#`.
- **The build fails** if a page is missing its version in the other language, or if there is a file
  that the menu does not name.
- **Headings and links:** each heading carries an anchor. A link to another page written as a file
  (`./other.md`) leads to its page on the site, and on GitHub it keeps working.
- **The HTML goes to the page as is,** because the Markdown belongs to the repo and not to whoever
  visits.

## Consequences

- A new page is a file in each language and a line in the menu.
- An update of `marked` can change how the HTML comes out. The CI's build and a look at the built
  documentation show it.
- Images inside the documentation are not resolved yet. They are added when a page needs them.
