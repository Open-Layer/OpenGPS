# ADR-0006: Installation variables, only the ones that are needed

- **Status:** Accepted. Superseded by ADR-0012 in one point: Caddy no longer serves `api.` under the domain
- **Date:** 2026-11-25
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

An installation asked for variables that the platform can work out by itself, or that do not
need to be offered: `WEB_BIND`, `CADDY_SITES`, `DEVICE_GATEWAY_HOST`, `DEVICE_GATEWAY_IP`,
`TRUSTED_ORIGINS` and `SIMULATOR_MAX_DEVICES`. Each one is something more to understand, and
something that can be written wrong.

## Options considered

### Leaving them as they are

- For: maximum flexibility.
- Against: more to read and configure in order to install.

### Leaving them, but undocumented

- For: nobody sees them when installing.
- Against: they keep working without anyone knowing they exist.

### Removing them and having the platform work out by itself what they configured

- For: installing asks for the minimum, and there are no values that can be written wrong.
- Against: choosing another name for the devices and closing the web app's port from the
  compose file are lost.

## Decision

The six are removed:

| Variable | What happens now |
|---|---|
| `WEB_BIND` | `deploy/docker-compose/` publishes the web app on `WEB_PORT`, to the whole network |
| `CADDY_SITES` | Caddy serves the address of `PUBLIC_URL` and `api.` under its domain. With an IP, only the address |
| `DEVICE_GATEWAY_HOST` | The devices point to `gw.` + the domain of `PUBLIC_URL`. If `PUBLIC_URL` is an IP or `localhost`, to that same place |
| `DEVICE_GATEWAY_IP` | The platform looks up in the DNS which IP that name points to, and looks it up again every five minutes of use. Without a record, it shows no IP |
| `TRUSTED_ORIGINS` | The platform accepts the changes that come from the same address the request arrives at, in addition to `PUBLIC_URL`. That way it works on any address it is opened through |
| `SIMULATOR_MAX_DEVICES` | The simulator has no cap on devices at once |

- A wildcard certificate (`*`) would ask for the keys of the DNS provider, so Caddy asks for
  one per name. The one for `api.` waits for its DNS record without holding up the domain's.
- The devices' IP is not asked of an external service: it comes from the DNS record the devices
  are going to use.
- The origin check is not removed. Without it, someone else's page could act with a person's
  open session.

## Consequences

- Replaces one point of ADR-0005: a 0.1.x installation without the tunnel that updates no longer
  ends up with `WEB_BIND=127.0.0.1`, and publishes the web app on port 3000 of the server.
- Whoever has any of these variables in their `.env` can delete it: it is no longer read.
- A name that is not the platform's but points to its server is also accepted as its own
  address. It carries nobody's session, because the browser stores it per address.
- So that the web app's port cannot be seen from outside with `deploy/docker-compose/`, it is
  closed in the provider's firewall.
- How many devices to simulate is decided by whoever uses the simulator; the server does not
  hold it back.
