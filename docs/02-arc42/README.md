# Architecture (arc42)

This folder follows the [arc42](https://arc42.org) template, one file per section. The diagrams
are in the [C4 model](../03-c4-model/README.md), and the decisions are in the
[ADR index](../04-adr/README.md).

Site Sentinel is a small daily website watchdog. One Python script, `check_website.py`, reads the
sites in `config.yaml`, checks each one, and sends a report to a Telegram chat. A GitHub Actions
workflow runs the script every day at 03:00 UTC and on demand. There is no database and no server
of its own.

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the checks are, the key features, the quality goals and the stakeholders |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Python 3.12 on `ubuntu-latest`, the Telegram message limit, the naming conventions |
| 3 | [Context and scope](03-context-and-scope.md) | The owner, the monitored sites, Telegram and GitHub, and what is out of scope |
| 4 | [Solution strategy](04-solution-strategy.md) | One script, GitHub Actions, Telegram and a YAML config file, each with its ADR |
| 5 | [Building block view](05-building-block-view.md) | The functions in `check_website.py`, the workflow and the config file |
| 6 | [Runtime view](06-runtime-view.md) | The daily run, a DOWN site, and a dry run |
| 7 | [Deployment view](07-deployment-view.md) | The GitHub Actions job, its environment variables, and the local run |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Configuration, errors, output, secrets and escaping |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The list of ADRs, with status and date |
| 10 | [Quality requirements](10-quality-requirements.md) | The quality tree and six scenarios from the code |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Known gaps, ordered by the table, with a mitigation for each |
| 12 | [Glossary](12-glossary.md) | Terms used in the code, the config file and the docs |

## Quick tour

For a 10-minute overview, read [§1](01-introduction-and-goals.md),
[§3](03-context-and-scope.md), [§4](04-solution-strategy.md) and
[§5](05-building-block-view.md).

**Evidence:** `check_website.py`, `config.yaml`, `.github/workflows/daily-check.yml`, `README.md`
