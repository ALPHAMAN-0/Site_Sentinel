# 4. Solution strategy

| Area | Choice | Why | Decision record |
|---|---|---|---|
| Language and libraries | One Python 3 script using requests, BeautifulSoup and PyYAML | Short code, well-known libraries for HTTP, HTML and YAML | [ADR-0002](../adr/0002-python-script-for-checks.md) |
| Where it runs and when | GitHub Actions, daily cron plus manual trigger | No server to keep running | [ADR-0003](../adr/0003-github-actions-for-daily-runs.md) |
| Notifications | Telegram bot, plus GitHub's failed-run email | Free, fast on a phone | [ADR-0004](../adr/0004-telegram-for-reports.md) |
| Configuration | `config.yaml` with `settings` and `sites` | Users change behaviour without code changes | [ADR-0005](../adr/0005-yaml-config-file.md) |
| Structure | Flat code: one file, one function per step | Small program, easy for a beginner to read | Not applicable: no separate decision record is needed for a single file. |

Each check is a separate block inside `check_site`. The steps run in a fixed order: reachability first, then response time, page content and certificate. The page is needed for the later checks, so the reachability check always runs.
