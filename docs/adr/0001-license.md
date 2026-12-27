# ADR-0001: License of the project

- **Status:** Accepted
- **Date:** 2026-11-22
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

OpenGPS is published as a project that is free to use. The requirement is that anyone can use
it, modify it and redistribute it, as long as they give credit for where they got it.

The project is based on [Traccar](https://github.com/traccar/traccar), whose server and web
application are distributed under the Apache License 2.0. The Traccar code that is incorporated
or modified keeps that license, whichever one OpenGPS chooses.

## Options considered

### Apache-2.0

- For: it is the same license as Traccar's, so all the code is under a single regime. It
  includes an explicit patent grant. It allows a `NOTICE` file with an attribution text that
  redistributors must keep.
- Against: the text is long and it requires stating which files were modified.

### MIT

- For: it is the shortest and the best known.
- Against: it has no `NOTICE` and no patent clause, and it would live alongside the Apache-2.0
  of the Traccar code.

### BSD-3-Clause

- For: it is equivalent to MIT and also forbids using the name of the project to promote
  derivative works.
- Against: it has the same shortcomings as MIT.

## Decision

OpenGPS is licensed under the **Apache License 2.0**.

## Consequences

- `LICENSE` contains the full, unmodified text of the license.
- The credit consists of keeping the copyright and license notices in copies and
  redistributions. It does not require a visible mention in the interface.
- The license does not require derivative works to remain open.
- Every new dependency must have a license compatible with Apache-2.0, according to §7 of
  `AGENTS.md`.
