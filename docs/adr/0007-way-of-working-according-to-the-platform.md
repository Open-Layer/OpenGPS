# ADR-0007: Way of working according to the platform that exists

- **Status:** Accepted. Superseded by ADR-0037 in one point: the `CONTRIBUTING.md` that applies is
  the organization's
- **Date:** 2026-11-25
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

`AGENTS.md` was written before the platform was imported (ADR-0002). It describes a server
prepared with `infra/bootstrap/`, a `Makefile` as the entry point, devcontainer or `mise.toml`
and folders that do not exist. ADR-0002 left those clashes to be resolved separately.

It also asks for things the project does not have: images pinned by digest, `HEALTHCHECK` in the
Dockerfiles, a formatter, pre-commit hooks, boundaries between layers checked in CI, a coverage
threshold, Renovate or Dependabot and `docs/architecture.md`.

## Options considered

### Building what is missing

- For: `AGENTS.md` is met as it is.
- Against: it redoes in another way what already works (`deploy/`, the pnpm scripts), adds new
  dependencies, and reformatting all the code would be a huge PR.

### Adjusting the text and leaving each unmet rule as pending

- For: the document does not hide what is missing.
- Against: it fills up with pending items that nobody asked for.

### Adjusting `AGENTS.md` to the platform and removing what is not needed

- For: the document says what really happens and asks for nothing that nobody is going to do.
- Against: checks are lost, although they do not exist today.

## Decision

`AGENTS.md` is adjusted to the platform and what is not needed is removed:

| Section | Before | Now |
|---|---|---|
| §5 Server | Ubuntu 26.04 prepared with `infra/bootstrap/` | Ubuntu 24.04 or 26.04 with Docker, prepared and installed with `deploy/README.md` and a folder of `deploy/` (ADR-0005). It downloads the images of the release (ADR-0003) and is updated from the console (ADR-0004) |
| §5 Images | Pinned by version and digest; `HEALTHCHECK` in each Dockerfile | Pinned by version. The healthchecks go in the compose files |
| §5 Tools | devcontainer or `mise.toml`, formatter | `packageManager` and `engines` of the root `package.json`, `.editorconfig` |
| §5 Entry point | `Makefile` | The pnpm scripts. The platform applies the migrations when it starts |
| §6 Checks | Included format, architecture boundaries and coverage threshold | The ones CI runs. Pre-commit and Renovate or Dependabot are removed. The protection of `main` is kept |
| §10 Structure | `services/`, `migrations/`, `infra/`, `tools/`, `Makefile` | `apps/`, `packages/shared/`, `db/migrations/`, `deploy/` |
| §12 Documentation | Quick guide in `README.md`, `docs/architecture.md` | The installation in `deploy/README.md`, plus `docs/API.md` |
| §3 Commits | Authorship, signing and attribution | Conventional Commits and what is forbidden. Phase 0 asks only for a git identity |
| §13 and §14 | Phase 2 with `Makefile`; §14 “run only Phase 0” | Phase 2 with `deploy/` and pnpm; no §14 |

`CONTRIBUTING.md` goes along with these changes.

## Consequences

- A formatter, pre-commit hooks, boundaries between layers, coverage or Dependabot come back
  only with their own issue, because each one is a new dependency (§7).
- Commits no longer have to carry `Signed-off-by` or `Co-Authored-By`.
- The protection of `main` is still pending: it is a GitHub setting that the owner makes.
- The descriptions of the milestones “Fase 2 — Entorno” and “Fase 4 — ADRs” on GitHub
  are aligned with this change.
