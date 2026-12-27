# ADR-0012: A single address for the web app and the apps

- **Status:** Accepted
- **Date:** 2026-11-25
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The API answers at `https://<domain>/api`, which is where the web app uses it. There was also a
second name for the mobile apps, `api.<domain>`: the API contract gave it as its address,
`deploy/caddy/` served it with its own certificate (ADR-0006) and the guide asked for it as a
DNS record and as a second name of the Cloudflare tunnel.

The platform does nothing different depending on the name a request arrives by: both lead to the
same port. Dokploy, Coolify and an installation by IP do not have that second name. There are no
published apps that use it yet.

## Options considered

### Removing `api.<domain>`

- For: installing asks for one DNS record, one certificate and one tunnel name less. The address
  of the API is the same in all the ways of installing, and an app that asks for the server uses
  the one the person already knows.
- Against: whoever already created it with Caddy stops having it when updating.

### Leaving it as it was

- For: nothing changes for whoever already has it.
- Against: two ways of reaching the same thing, and the contract of the apps points to a name
  that not every installation has.

### Serving the API only at `api.<domain>`

- For: it separates the web app from the API.
- Against: the session cookie and the web app's calls expect a single address; they would have
  to be redone, and every installation would need the second name.

## Decision

It is removed. The web app and the apps use a single address, that of `PUBLIC_URL`, and the API
for the apps is `https://<domain>/api`.

- `deploy/caddy/` serves only the address of `PUBLIC_URL`.
- The installation guide does not ask for `api.<domain>` in the DNS or in the Cloudflare tunnel.
- The end-to-end update test checks that Caddy answers by the name of `PUBLIC_URL` and that it
  does not take `api.` to the platform.

## Consequences

- Voids one point of ADR-0006: Caddy no longer serves `api.` under the domain of `PUBLIC_URL`.
- An installation with Caddy that had `api.<domain>` stops answering by that name when
  updating. Its DNS record can be deleted; the certificate that was left stored does no harm.
- With the Cloudflare tunnel, `api.<domain>` keeps answering as long as that name is still in
  the tunnel, because Cloudflare carries it and not the platform. It can be removed from there.
- The origin check does not change: the platform still accepts the changes that come from the
  same address the request arrives at (ADR-0006).
