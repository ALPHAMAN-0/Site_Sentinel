# Site Sentinel documentation

This folder holds the technical documentation for Site Sentinel. The user guides stay in the repository root: [README.md](../README.md) and [Instruction.md](../Instruction.md).

## What is here

| Folder or file | What it holds |
|---|---|
| [architecture/](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections) |
| [adr/](adr/README.md) | Architecture Decision Records (why the system is built this way) |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements, with their design, code, tests and status |

## Docs as code

- Docs live in this repository, next to the code they describe.
- Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- A change to the docs goes in the same pull request as the code change it describes.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. Supersede it with a new one.
- The requirements traceability matrix gets a row for every new requirement.

These docs were reconstructed from the code on 2026-12-05. Where a statement is an inference, it is marked `(inferred)`.
