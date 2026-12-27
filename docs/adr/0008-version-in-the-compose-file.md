# ADR-0008: The version of an installation goes in its compose file

- **Status:** Accepted. Superseded by ADR-0009 in one point: Dokploy and Coolify do not have `helper`, and their compose files have two images
- **Date:** 2026-11-25
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

Each installation said in the `OPENGPS_VERSION` variable which version it was running, and the
variable was required in the five ways of installing (ADR-0005). With Docker Compose,
`generate-env.sh` wrote it; with Coolify it had to be written by hand when installing, and with
Dokploy and Coolify it had to be changed by hand on every update. The aim is that a clean
installation ends up on the latest version without anyone having to write its number correctly.

## Options considered

### The version written in each compose file

The images say their version in the compose file (`ghcr.io/afigueroahn/opengps:X.Y.Z`) and the
variable disappears. For: there is nothing to write in any of the ways, and with Dokploy and
Coolify updating is deploying again. Against: the PR of each version also raises the compose
files.

### Optional variable, with the factory version in the compose file

`${OPENGPS_VERSION:-X.Y.Z}`. For: another version can be pinned. Against: the version is in two
places, and Coolify usually copies the factory value to its variables the first time and leaves
it fixed, so it would have to be changed by hand when updating.

### `generate-env.sh` asks GitHub for the latest release

Against: the variable is still required, and it does not solve Coolify or updating with Dokploy
and Coolify. With Docker Compose it already happened in practice: the `env.example` of each
release came with its version.

### The `latest` tag

Ruled out: AGENTS.md §5 and ADR-0003 forbid it, and any restart could change the version
without a backup first.

## Decision

- The three images of the platform (`opengps`, `opengps-postgres` and `opengps-helper`) have
  their version written in the five compose files of `deploy/`. The `OPENGPS_VERSION` variable
  no longer exists.
- The version of the compose files is that of the root `package.json`, the latest published
  one: the `chore(release): vX.Y.Z` PR raises both. `.github/scripts/version-check.sh` checks it
  in CI, and a release is not published if they do not match.
- With Docker Compose, each release attaches its compose files: the one of the latest release
  installs the latest version. Dokploy and Coolify read the compose file of `main`: deploying
  installs the latest published version, and deploying again updates it.
- The helper image carries the compose files with its own version. When installing a version
  from the console, the new compose file brings the new version, and the helper removes
  `OPENGPS_VERSION` from `.env`.
- The images are still pinned by version, never `latest` (ADR-0003).

## Consequences

- Replaces one point of ADR-0003: the PR of a version also raises the images of the compose
  files. And one of ADR-0004: when installing a version, the helper changes the compose file,
  which says the version, and no longer writes `OPENGPS_VERSION` in `.env`.
- An existing installation keeps working: its `OPENGPS_VERSION` is no longer read. With Docker
  Compose, the helper removes it on the next update; with Dokploy and Coolify it can be deleted
  from their variables.
- With Docker Compose, installing another version is downloading the compose file of that
  version.
- While CI publishes the images of a new version, `main` already says that version: a
  deployment with Dokploy or Coolify in those minutes does not find the images, and it has to be
  deployed again when the release shows up.
- `deploy/build.yml` builds the images with the name and the version the compose file says.
