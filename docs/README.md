# Project Documentation

This directory contains project-specific documentation.

## Contents

- [User documentation](https://opengps.dev/en/docs/), which the public site publishes from [en/](en/) and [es/](es/)
- [Installation and operations](en/install/before.md), also [in Spanish](es/install/before.md). The installation files are in [deploy/](../deploy/README.md)
- [API contract](API.md)
- [Architecture decisions](adr/README.md)
- [Releases](releases.md)
- [Brand](brand/README.md)
- [App Store](app-store/README.md) and [Google Play](play-store/README.md)
- [Agent instructions](../AGENTS.md)
- [Organization contribution standards](https://github.com/Open-Layer/.github/blob/main/CONTRIBUTING.md)

## Guidelines

- Document approved architecture, API contracts, development commands and operational requirements as they are established.
- Keep documentation aligned with the implementation and update affected pages in the same pull request. The pages of [en/](en/) and [es/](es/) change together.
- Record significant decisions as ADRs before implementing them.
- Do not document unapproved features as implemented or supported.
- Never include production credentials, customer data or secrets.

The architecture and technology stack are approved and recorded in [AGENTS.md](../AGENTS.md) and in the [ADRs](adr/README.md).
