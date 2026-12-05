---
status: accepted
date: 2026-09-16
decision-makers: project maintainers
---

# Keep site and check settings in config.yaml

## Context and Problem Statement

The owner wants to change the checked website, switch checks on or off and set limits without
editing code. Where should these settings live?

## Decision Drivers

* Changes must not need code changes (the file header states this goal).
* Several sites, each with its own checks, must fit in one place.

## Considered Options

* A YAML file, `config.yaml`, read at the start of each run
* Constants in the Python code
* Environment variables or GitHub variables

## Decision Outcome

Chosen option: "A YAML file, `config.yaml`", because the owner can change behaviour without
touching the code, several sites and their checks fit in one file, and the file has comments that
explain each setting.

The script reads the file with PyYAML at the start of each run. Defaults for missing settings are
in the code.

### Consequences

* Good, because the owner can read and edit the file in the browser, then commit it.
* Good, because several sites and their checks fit in one file.
* Bad, because a YAML typo stops the run, and the script does not validate every key.
* Bad, because a missing `label` or `selector` in an element entry stops the run (see
  [R1](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`load_config` in `check_website.py` reads `config.yaml`, and `config.yaml` has the `settings` and
`sites` keys. A review of a settings change checks that the key names match the code.

## Pros and Cons of the Options

### Constants in the Python code

* Good, because no extra file is needed.
* Bad, because every change needs an edit to the code (inferred).
* Neutral, because the file header states that the goal is no code changes.

### Environment variables or GitHub variables

* Good, because they can be changed on the GitHub settings page.
* Bad, because a list of sites with several checks is hard to write as flat variables (inferred).
* Neutral, because the repository does not say why it was not chosen (inferred). The guide lists
  GitHub variables as a later idea.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`config.yaml`, `check_website.py` (`load_config`, `DEFAULT_CONFIG`), first commit `4cd6462`
(2026-09-16). The original reasoning was not recorded; points marked (inferred) are reconstructed.
