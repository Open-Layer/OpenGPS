# ADR-0032: The public site falls back to English

- **Status:** Accepted
- **Date:** 2026-11-28
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

ADR-0031 decided that `/` leads to the browser's language and, if it is neither Spanish nor English,
to Spanish. But whoever arrives with another language (Portuguese, French, German…) usually reads
English better than Spanish (#199).

## Options considered

- **Spanish**, as ADR-0031 says. For: it is the project's reference language. Against: whoever
  does not speak it has to look for the language switch.
- **English.** For: more people read it as a second language than Spanish. Against: none for the
  site; Spanish is still one click away.

## Decision

- `/` leads to the browser's language if it is Spanish or English, and otherwise to English.
- The pages that do not belong to a language (`/` and the 404) are marked as English.
- Voids that point of ADR-0031.
- Spanish remains the reference language of the platform's texts and of the documents.

## Consequences

- Whoever arrives with a browser in another language sees the site in English.
- If a language is added, `/` chooses it too when the browser speaks it.
