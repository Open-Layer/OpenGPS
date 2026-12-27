# ADR-0010: What is set in the console is not an environment variable

- **Status:** Accepted
- **Date:** 2026-11-25
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The backend read 39 environment variables. Twenty of them also had their setting in the
administration console: the outgoing mail, the map, the address service and the routing service,
the time limits and the retention of the devices and of the history, the notifications to the
owner and the details of the legal texts. The variable gave the starting value, and the console
changed it and could go back to it.

No way of installing passes those twenty variables to the container (ADR-0005), so in an
installation made with the guide they are never defined: what counts is the factory value or
what was written in the console. They only counted in development and in the tests. The same
setting had two sources, and looking at an installation there was no telling which one a value
came from.

## Options considered

### What is set in the console stops being a variable

The factory values are written in the code and the console is the only place where they are
changed. For: each setting has a single source, and the development variables file lists
everything that is read. Against: those values cannot be set from outside with a variable,
something that no way of installing does.

### Leaving them and documenting them all

For: no code changes. Against: it keeps the two sources and adds seventeen variables to the
development example file.

### Leaving it as it is

Against: the variables keep working without anyone knowing they exist, which is what ADR-0006
ruled out for the installation ones.

## Decision

The twenty are no longer read. Their factory value is in `apps/server/src/config.ts`, with the
other settings that were already only in the console:

| Variable | Factory value |
|---|---|
| `SMTP_HOST`, `SMTP_USER`, `SMTP_PASSWORD` | Empty: no mail server |
| `SMTP_PORT`, `SMTP_SECURITY` | 587, with STARTTLS |
| `MAIL_FROM` | The platform's name and `no-reply@localhost` |
| `MAP_STYLE_URL` | OpenFreeMap's Liberty style |
| `GEOCODER_URL` | OpenStreetMap's public service (Nominatim) |
| `GEOCODER_USER_AGENT` | The platform's name and address |
| `GEOCODER_MIN_INTERVAL_MS` | 1100 |
| `ROUTING_URL` | OSRM's public service |
| `CLAIM_WINDOW_MINUTES` | 60 |
| `MAX_PENDING_DEVICES` | 20 |
| `HISTORY_RETENTION_DAYS` | 0, no limit |
| `TRACCAR_RETENTION_DAYS` | 14 |
| `ALERT_EMAIL` | Empty |
| `DISK_ALERT_PERCENT` | 70 |
| `LEGAL_ENTITY`, `LEGAL_COUNTRY`, `LEGAL_CONTACT_EMAIL` | Empty |

They are the same values the variables had when undefined: an installation does not change.

## Consequences

- “Reset” on a section of the console goes back to the factory values, which is what the button
  already said.
- Outgoing mail only exists if it is configured in the console. With its own mail server off,
  the platform does not send email; before, that case was described as “the one the server
  comes with”.
- Whoever passed any of these variables on their own can delete it: it is no longer read, and
  its value is written in the console.
- In development, the mail, the map and the rest are set in the console, as in an installation.
  The tests set in their harness what they need different from the factory values: the address
  and routing services off and the owner named in the legal texts.
- `apps/server/.env.example` lists all the variables the backend reads.
