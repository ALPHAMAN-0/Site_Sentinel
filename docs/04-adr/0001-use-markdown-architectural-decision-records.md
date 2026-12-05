---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the
current design are hard to recover. The design rests on a few choices: one Python script, a
daily GitHub Actions run, Telegram for messages and a YAML config file. Only the README and the
beginner guide mention them. How should decisions be recorded so they stay next to the code and
are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the
repository, is reviewed with the code, and has a known structure that records the options and
trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

Changes that alter the architecture come with a new ADR in the same commit (or pull request) as
the code change. The [ADR index](README.md) lists every record, and
[arc42 section 9](../02-arc42/09-architecture-decisions.md) links to them.

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because the format is short (context, decision, consequences).
* Bad, because it has no standard place for the options that were considered and rejected
  (inferred).

### A wiki page outside the repository

* Good, because it is easy to edit in a browser.
* Bad, because it is not in the repository, so it can drift from the code and is not reviewed
  with code changes (inferred).

### No written records

* Good, because nothing extra to maintain.
* Bad, because the reasons for the design are lost (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`docs/README.md`, commit `27797a5` (2026-12-05), which first added the ADR folder. This record
replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. The
decisions in ADR-0002 to ADR-0005 were made before this record and are listed in the
[ADR index](README.md). MADR: https://adr.github.io/madr/
