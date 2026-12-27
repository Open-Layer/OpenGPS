# ADR-0002: Importing the existing code of the platform

- **Status:** Accepted
- **Date:** 2026-11-24
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

The platform was built before this repository, in a private one: the core (live map, history,
alerts, notifications, reports, accounts and administration), the nine optional modules and the
installation with Docker Compose or Dokploy. That work already sets the stack, the storage and
the folder structure that phases 2 to 5 of `AGENTS.md` were going to propose from scratch.

The history of the private repository mentions data of a specific installation (domain, IP
address and organization), which is not part of the product.

## Options considered

### Importing with the full history

- For: every commit and its message is kept.
- Against: it publishes the data of that installation, which stays in the history even if it is
  deleted from the tree.

### Importing the clean tree in a single commit

- For: the repository starts without data from any installation. The full history stays in the
  private repository.
- Against: the detail of how each part was reached is lost here.

### Rewriting the platform in phases

- For: it follows the phases of `AGENTS.md` to the letter.
- Against: it redoes what already works.

## Decision

The clean tree is imported in a single commit, on top of the governance commits. The internal
documents of the installation (plan, tracking, server and legal review) are left out.

Stack and structure adopted as they are:

| Part | Technology | Folder |
|---|---|---|
| Platform (API, ingestion, tasks) | Node 26, Fastify 5, better-auth, zod | `apps/server/` |
| Web app | React 19, Vite, Tailwind, TanStack Query, i18next, MapLibre | `apps/web/` |
| Mobile apps (next step) | Expo | `apps/mobile/` |
| Shared types, rules and texts | TypeScript | `packages/shared/` |
| Database | PostgreSQL 18 with TimescaleDB, its own SQL migrations | `db/migrations/` |
| GPS device receiver | Traccar | official image |
| Installation | Docker Compose and Dokploy | `deploy/` |

Package manager: pnpm 12, with workspaces.

## Consequences

- The import PR exceeds the 400-line limit of §2: it is the exception of the initial import.
- The clashes between `AGENTS.md` and what was imported are each resolved in its own `decision`
  issue: the structure of §10 (`services/`, `migrations/`), the provisioning of §5
  (`infra/bootstrap/`, Makefile, devcontainer), the reversible migrations of §4 and the checks
  of §6 that ask for new tools.
- The platform's tests need PostgreSQL with TimescaleDB on `127.0.0.1:5434`, as the `README.md`
  explains.
