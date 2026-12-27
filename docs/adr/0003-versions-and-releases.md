# ADR-0003: Versions, releases and images

- **Status:** Accepted. Superseded by ADR-0008 in one point: the PR of a version also raises the images of the compose files. Superseded by ADR-0038 in another: the images are published in `ghcr.io/open-layer/`
- **Date:** 2026-11-24
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The platform showed a fixed version (“x.x.x”). Each installation built its images on its own
server from the code, which takes 10 to 20 minutes and needs about 2 GB of memory, and there was
no way of knowing which version was running or whether a newer one existed.

The aim is that the version is the one of the GitHub releases, that the owner of each
installation sees when there is a new one and that they can install it without building anything.

## Options considered

### Where the number comes from

- **The `version` of the root `package.json`:** the number lives in the code and a new version
  is a PR that raises it. For: it is reviewed like any change. Against: the git tag has to be
  kept equal to the number.
- **The git tag:** the number is decided when tagging. For: no files have to be touched.
  Against: the image does not know it if it is built from the code, and tagging is left out of
  the review.

### What gets installed

- **Images already built in a registry:** they are published when the release is created. For:
  installing and updating takes minutes and needs no extra memory. Against: CI has to build them
  for Intel/AMD and ARM.
- **Building on each server:** what there is today. Against: slow and heavy for a small server.

## Decision

- **Semantic versioning** (`MAJOR.MINOR.PATCH`). The first release is `0.1.0`.
- **Single source:** the `version` of the root `package.json`. A new version is a PR
  `chore(release): vX.Y.Z` that raises that number and closes its section of `CHANGELOG.md`.
  Merging that PR is the decision to publish.
- **Publishing:** when a number without a `vX.Y.Z` tag reaches `main`, CI builds the images for
  amd64 and arm64, pushes them to `ghcr.io/afigueroahn/` and **then** creates the tag and the
  GitHub release, with the section of the CHANGELOG as its notes. That way, nobody sees a release
  whose image does not exist yet.
- **Image tags:** only `X.Y.Z`, never `latest`. Each installation pins its version.
- **The version in the platform:** the image of a release receives `APP_VERSION` when it is
  built and exposes it in `GET /api/config` and `GET /api/health`; the web app shows it. Built
  from the code, the platform shows the repository's version with `-dev` (`0.1.0-dev`).

## Consequences

- The images carry the OCI labels `org.opencontainers.image.version`, `.revision`, `.source`
  and `.licenses`.
- If the registry publishes the images as private, the owner of the repository makes them public
  once, in the settings of each package.
- The new version notification and the update from the console compare against the latest
  release of this repository, and are left to their own issues.
