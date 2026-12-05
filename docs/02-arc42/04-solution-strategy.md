# 4. Solution strategy

The main technology choices and how they meet the quality goals in [§1](01-introduction-and-goals.md).

| Goal or problem | Approach | Why | Decision |
|-----------------|----------|-----|----------|
| Language and libraries | One Python 3 script using requests, BeautifulSoup and PyYAML | Short code, well-known libraries for HTTP, HTML and YAML | [ADR-0002](../04-adr/0002-python-script-for-checks.md) |
| Where it runs and when | GitHub Actions, daily cron at 03:00 UTC, plus a manual trigger | No server to keep running | [ADR-0003](../04-adr/0003-github-actions-for-daily-runs.md) |
| Notifications | Telegram bot, plus GitHub's failed-run email | Free, fast on a phone | [ADR-0004](../04-adr/0004-telegram-for-reports.md) |
| Configuration | `config.yaml` with `settings` and `sites` | Users change behaviour without code changes | [ADR-0005](../04-adr/0005-yaml-config-file.md) |
| Structure | Flat code: one file, one function per step | Small program, easy for a beginner to read | Not applicable: no separate decision record is needed for a single file. |
| Usability (goal 1) | Every check is a switch in `config.yaml` | The owner does not edit code | [ADR-0005](../04-adr/0005-yaml-config-file.md) |
| Reliability (goal 2) | A DOWN site, or a Telegram error, exits with code 1 | GitHub then marks the run as failed and emails the owner | [ADR-0003](../04-adr/0003-github-actions-for-daily-runs.md) |
| Security (goal 3) | Secrets come from GitHub secrets. The token is never printed. | Keeps the bot token out of the repository and the logs | [ADR-0004](../04-adr/0004-telegram-for-reports.md) |
| Performance (goal 4) | Timeouts on every request, and warnings for slow pages | A slow or hung site cannot block the run | Not applicable: a code rule, not a separate decision. See [§8](08-crosscutting-concepts.md). |

## Decomposition

Each check is a separate block inside `check_site`. The steps run in a fixed order: reachability
first, then response time, page content and certificate. The page is needed for the later checks,
so the reachability check always runs. If the server is not reachable, or returns HTTP 400 or
higher, the later checks are skipped.

## Deployment approach

The workflow runs on a fresh GitHub-hosted runner each time. It installs the packages with pip,
runs the script, and lets the runner discard the machine. See [§7](07-deployment-view.md).

**Evidence:** `check_website.py` (`check_site`), `.github/workflows/daily-check.yml`, `config.yaml`
