# ADR-0038: The project is published from Open-Layer

- **Status:** Accepted
- **Date:** 2026-12-26
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

OpenGPS was developed in `afigueroahn/OpenGPS`, the personal account of its maintainer, up to
v0.19.0: its releases, its images in `ghcr.io/afigueroahn/` and the public site came from there
(ADR-0003, ADR-0031).

Grupo EFE keeps its open projects in the Open-Layer organization. `Open-Layer/OpenGPS` already
existed, with only the template of the organization, and its `main` only accepts pull requests,
merged with squash.

The release workflow signs in to the registry with its own token, which can only publish under the
owner of the repository. From Open-Layer that is `ghcr.io/open-layer/`.

## Options considered

How the code gets there:

- **Pull requests on the repository that exists**, as OpenSMS did. It starts with the layout and
  the rules of the organization. Against: the history, the issues and the releases do not come
  along, and the numbers start again.
- **Transferring the repository.** It keeps the history, the issues, the releases and the stars,
  and GitHub redirects the old addresses. Against: the repository of the organization has to be
  deleted first and its rules created again, and it is not what the other projects did.

The first version from Open-Layer:

- **0.20.0.** A new version marks the move, and 0.19.0 stays as it was published.
- **Publishing 0.19.0 again** in the new registry. There would be two different builds with one
  number, and the installed consoles would not offer it as an update.
- **1.0.0.** It would say that the platform is stable, which is a different decision.

The registry:

- **`ghcr.io/open-layer/`**, with the token of the workflow.
- **`ghcr.io/afigueroahn/`**, with a personal token kept as a secret of the repository. The
  installations would not notice, but the project would depend on a personal account and on a
  secret that expires.

## Decision

- **Repository:** `Open-Layer/OpenGPS`. The code arrived in pull request #5, as it was in commit
  `f4c3485` (v0.19.0) of `afigueroahn/OpenGPS`.
- **Previous repository:** `afigueroahn/OpenGPS` keeps the history, the issues, the pull requests
  and the releases up to 0.19.0, with their images in `ghcr.io/afigueroahn/`. It is archived once
  the first version from Open-Layer is published.
- **Images:** from 0.20.0, in `ghcr.io/open-layer/`. Only `Open-Layer/OpenGPS` publishes.
- **New versions:** the console looks for them in `Open-Layer/OpenGPS`, the default of
  `UPDATE_REPOSITORY`.
- **First version:** 0.20.0.
- **Public site:** `opengps.dev` is published from the new repository.

## Consequences

- The numbers of the issues and pull requests start again. A number in the ADRs up to 0036, in the
  changelog up to 0.19.0 and in the comments of the code is of `afigueroahn/OpenGPS`.
- The new repository only has tags from `v0.20.0`. To know why a line changed before, look for it
  in the previous repository.
- **An installation with 0.19.0 or earlier does not see 0.20.0 in its console**, because it looks
  at the previous repository, and its helper would look for the new images in the previous
  registry. It moves once, by hand, with the steps of the installation guide. With Dokploy and
  Coolify, the address of the repository changes in the service.
- GitHub does not redirect the old addresses, because the previous repository is still there.
- The packages of `ghcr.io/open-layer/` have to be public for the installations to download them.
  GitHub creates them private.
- For the site, GitHub Pages is enabled in the new repository with the domain `opengps.dev`, which
  first has to leave the previous one. In Cloudflare, `opengps.dev` and `www` point to
  `open-layer.github.io`.
- The published versions stay as they are: nothing is published again and nothing is deleted.
- Changes ADR-0003 in where the images are published, and ADR-0031 in which repository publishes
  the site.
