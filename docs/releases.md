# Releases

The versions follow [Semantic Versioning](https://semver.org/) and come from the `version` of the root `package.json` ([ADR-0003](adr/0003-versions-and-releases.md)).

## Publish a version

1. A pull request `chore(release): vX.Y.Z` raises that number, also in the images of the compose files of `deploy/` ([ADR-0008](adr/0008-version-in-the-compose-file.md)), and turns the `## [Unreleased]` section of `CHANGELOG.md` into `## [X.Y.Z] - YYYY-MM-DD`, with a new and empty `## [Unreleased]` section above it. CI checks that the compose files say the version of `package.json`.
2. When it is merged, the `Release` workflow builds the images `opengps`, `opengps-postgres` and `opengps-helper` for amd64 and arm64 and pushes them to `ghcr.io/open-layer/` with the tag `X.Y.Z`.
3. Only then it creates the tag `vX.Y.Z` and the GitHub release, with the section of the changelog as its notes and the files that a Docker Compose installation downloads.

If a run fails halfway, fix the cause and run `Release` again from the *Actions* tab. A version that is already published is not published again.

Merging that pull request publishes the version, so it needs the approval of the maintainer.

## The apps

The apps for iPhone and Android are built and signed on a Mac and uploaded from App Store Connect and Play Console ([ADR-0030](adr/0030-publishing-the-apps.md)). The steps are in the main [README](../README.md), under “Publish the apps”. What each store asks for is in [app-store](app-store/README.md) and [play-store](play-store/README.md).
