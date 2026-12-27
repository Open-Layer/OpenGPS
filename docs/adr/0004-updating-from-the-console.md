# ADR-0004: Updating from the console

- **Status:** Accepted. Superseded by ADR-0008 in one point: the version goes in the compose file, no longer in `.env`. Superseded by ADR-0009 in another: the backup made before is restored by the platform, not the helper
- **Date:** 2026-11-24
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

With ADR-0003 each version publishes its images and the console lets the owner know when there
is a new one. What is missing is installing it. By hand it is four commands on the server; the
aim is that the owner can do it from the console.

The platform cannot update itself. Its container has no access to Docker, on purpose: if someone
got in through the web app, they could not touch the server. And a process that asked to replace
its own container would stop halfway through the change.

## Options considered

### A button that the helper carries out

The `helper` service, the only one with access to Docker (it already restores backups), receives
the request, prepares the new version and installs it. For: the owner does not go into the
server, and the helper can go back if something fails. Against: it is the most delicate part of
the installation, and it only works with Docker Compose: with Dokploy, Dokploy would undo the
change.

### Only notifying and showing the commands

For: there is nothing new that can fail. Against: the owner has to go into the server over SSH
every time.

### Downloading the code and building on the server

Against: it takes 10 to 20 minutes, needs about 2 GB of memory and leaves the server without the
platform if the build fails.

## Decision

An “Update” button in the console, which the helper carries out:

1. The platform makes a backup and leaves an `update.request` request with the version, in the
   backups folder, as it already does when restoring.
2. The helper downloads the images of the new version. It takes the `docker-compose.yml` of that
   version out of its new image and checks that it is valid with the installation's `.env`. It
   sees those files because the compose file mounts their folder at `/data/install`.
3. A container cannot replace itself. That is why the helper starts a container of its new
   version, outside the Compose project, which:
   - changes the `docker-compose.yml` and `OPENGPS_VERSION` in `.env`, and keeps the previous
     ones with `.previous`;
   - brings everything up with `docker compose up -d --remove-orphans`, the helper included;
   - waits for the platform to answer with the new version.
4. If it does not answer, it goes back to the previous files and to the previous version. If
   that does not start either, it restores the backup made before. The result is left in
   `update.result`, with its reason.

With Dokploy, or if the helper does not see the installation's folder, the console shows the
steps instead of the button.

## Consequences

- The `helper` service mounts the installation's folder, with `.env` and its secrets. It already
  had access to Docker, which amounts to having access to the server.
- Each `opengps-helper` image carries the `docker-compose.yml` of its version.
- The database migrations only go forward. Going back to the previous version works as long as
  the new version does not change the database in a way the previous one does not understand;
  otherwise, the backup made before is the way out.
- An end-to-end test (`.github/scripts/update-e2e.sh`) installs a good version and undoes a
  broken one, with Docker, in CI.
