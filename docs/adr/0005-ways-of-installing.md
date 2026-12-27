# ADR-0005: Ways of installing

- **Status:** Accepted. Superseded by ADR-0006 in one point: `WEB_BIND` no longer exists. Superseded by ADR-0009 in another: Dokploy and Coolify do not have `helper`. Superseded by ADR-0011 in another: a 0.1.x installation is no longer migrated when updating
- **Date:** 2026-11-25
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

There were two ways of installing: `deploy/docker-compose/`, which did not publish the web app
and brought the Cloudflare tunnel as an optional profile, and `deploy/dokploy/`. Whoever wanted
something else (the web app on a port, a proxy with a certificate, Coolify) had to adapt the
compose file by hand, and the optional profile mixed two ways in a single file.

## Options considered

### A base compose file and files that extend it

- For: the common services are written once.
- Against: installing means downloading several files and combining them, and Coolify rewrites
  the compose file it receives, so it does not accept files that extend one another.

### A single compose file with profiles

- For: one file.
- Against: each way is chosen with variables, the required ones of one way get in the way of the
  others, and platforms such as Dokploy and Coolify do not handle profiles.

### One folder per way, each with a complete compose file

- For: installing is downloading one file; each way is read whole and tested on its own.
- Against: the common services are repeated in each file.

## Decision

One folder per way of installing, each with a complete `docker-compose.yml`:

| Folder | How the web app gets there | Updated from the console |
|---|---|---|
| `deploy/docker-compose/` | On a port of the server, over HTTP | Yes |
| `deploy/caddy/` | Through Caddy, with its certificate, on ports 80 and 443 | Yes |
| `deploy/cloudflare/` | Through a Cloudflare tunnel | Yes |
| `deploy/dokploy/` | Through Dokploy's proxy | No: Dokploy deploys it |
| `deploy/coolify/` | Through Coolify's proxy | No: Coolify deploys it |

- The `postgres`, `traccar`, `opengps` and `helper` services are the same in all of them. In all
  of them, Traccar publishes the device ports on the server.
- Each compose file carries the mark `x-opengps-deploy: <folder>`. CI checks that it matches
  its folder and that all of them are valid.
- The helper image carries the compose file of each way it can update, in
  `/opt/opengps/<way>/`. When installing a version, it takes the one of the way the
  installation has (ADR-0004).
- A 0.1.x installation, without the mark, stays in its way when updating: `cloudflare` if it
  used the tunnel profile, and otherwise `docker-compose` with `WEB_BIND=127.0.0.1`, so as not
  to open a port it did not publish before.
- Each release attaches the compose file of each Docker Compose way:
  `docker-compose.yml`, `docker-compose.caddy.yml` and `docker-compose.cloudflare.yml`.
- `deploy/build.yml` builds the images from the code, after the compose file of any of the
  ways.

## Consequences

- A change in a common service is made in all five files.
- `COMPOSE_PROFILES` is no longer used. `CLOUDFLARE_TUNNEL_TOKEN` becomes required in
  `deploy/cloudflare/`.
- The Caddy image is a new dependency of the installation, only in `deploy/caddy/`.
- The end-to-end test (`.github/scripts/update-e2e.sh`) runs per way, and with a published
  0.1.2 installation that must end up as `cloudflare`.
