# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the date this record was written.

## Context
The project has a few design choices that shape the code: one script, a daily GitHub Actions run, Telegram for messages, and a YAML config. None of them is written down in the repository except in the README and the beginner guide. Future changes need a place to explain why a choice was made.

## Decision
We keep Architecture Decision Records in `docs/adr/`, in the format of [template.md](template.md). Each record is a short Markdown file with a number, a title, a status and the decision.

## Alternatives Considered
### Alternative 1: Keep decisions only in the README and Instruction.md
- **Pros**: Nothing extra to maintain. The guide already explains the setup.
- **Cons**: The guide explains how to use the project. It does not record why a choice was made or what was rejected.
- **Why not**: The guide does not cover trade-offs. (inferred)

### Alternative 2: Use a wiki or issue tracker
- **Pros**: Easy to edit in the browser.
- **Cons**: Not in the repository, so it can drift from the code. It is not reviewed with code changes.
- **Why not**: The docs-as-code rule in [docs/README.md](../README.md) keeps docs next to the code. (inferred)

## Consequences
### Positive
- Decisions have a number and a status, so they can be found and superseded.
- Each record is reviewed in the same pull request as the code.

### Negative
- Records need a short write-up for each new decision.

### Risks
- Records can fall behind the code if the rule is not followed.
