# ADR-0005: Keep site and check settings in config.yaml

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The owner wants to change the website, switch checks on or off, and set limits without editing code. The file header says "Change this file to choose WHAT gets checked. No code changes needed." Comments in the file explain each setting.

## Decision
We keep the settings and the list of sites in `config.yaml`. The script reads it with PyYAML at the start of each run. Defaults for missing settings are in the code.

## Alternatives Considered
### Alternative 1: Constants in the Python code
- **Pros**: No extra file.
- **Cons**: Every change needs an edit to the code. (inferred)
- **Why not**: The file header says the goal is no code changes.

### Alternative 2: Environment variables or GitHub variables
- **Pros**: Can be changed in the GitHub settings page.
- **Cons**: A list of sites with several checks is hard to write as flat variables. (inferred)
- **Why not**: The repository does not say. (inferred) The guide lists GitHub variables as a later idea.

## Consequences
### Positive
- The user can read and edit the file in the browser, then commit.
- Several sites and their checks fit in one file.

### Negative
- A typo in YAML stops the run. The script does not validate every key.

### Risks
- A missing `label` or `selector` in an element entry stops the run ([R1](../architecture/11-risks-and-technical-debt.md)).
