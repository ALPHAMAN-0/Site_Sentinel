# Architecture (arc42)

This folder follows the [arc42](https://arc42.org) template, one file per section.

Site Sentinel is a small daily website watchdog. One Python script, `check_website.py`, reads the sites in `config.yaml`, checks each one, and sends a report to a Telegram chat. A GitHub Actions workflow runs the script every day at 03:00 UTC and on demand. There is no database and no server of its own.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)
