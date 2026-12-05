# Architecture Decision Records

This folder records the significant technical decisions of Site Sentinel in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-python-script-for-checks.md) | Use one Python script for the checks | accepted | 2026-09-16 |
| [0003](0003-github-actions-for-daily-runs.md) | Run the checks on GitHub Actions on a daily schedule | accepted | 2026-09-16 |
| [0004](0004-telegram-for-reports.md) | Send reports through a Telegram bot | accepted | 2026-09-16 |
| [0005](0005-yaml-config-file.md) | Keep site and check settings in config.yaml | accepted | 2026-09-16 |

The dates are the earliest git evidence for each decision. ADR-0002 to ADR-0005 were backfilled
from the code on 2026-12-05 and converted to MADR on 2026-12-06. ADR-0001 replaces the
2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`.

Start with [template.md](template.md) for a new record.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and commit it in the same commit (or pull request) as the
   code change.
3. Set `status: accepted` when the change is merged, and add a row to this table and to
   [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
