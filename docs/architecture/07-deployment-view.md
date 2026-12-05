# 7. Deployment view

## Build

Not applicable: there is no compile or build step. Each run installs the packages in `requirements.txt` with `pip install -r requirements.txt`. The workflow caches pip downloads (`cache: pip`).

## Run on GitHub Actions

| Item | Value | Source |
|---|---|---|
| Workflow name | Daily Website Check | `.github/workflows/daily-check.yml` |
| Triggers | Cron `0 3 * * *` (03:00 UTC) and `workflow_dispatch` | `.github/workflows/daily-check.yml` |
| Runner | `ubuntu-latest` | `.github/workflows/daily-check.yml` |
| Job timeout | 5 minutes | `.github/workflows/daily-check.yml` |
| Python | 3.12 | `.github/workflows/daily-check.yml` |
| Actions used | checkout and setup-python actions, both at major version 7 (as written in the workflow file) | `.github/workflows/daily-check.yml` |
| Permissions | `contents: read` | `.github/workflows/daily-check.yml` |

```mermaid
flowchart LR
    Cron["Cron 0 3 * * *"] --> Job["Job check"]
    Button["Run workflow button"] --> Job
    Job --> Steps["Checkout, setup Python, pip install, run script"]
```

## Environment variables

| Name | Where it comes from | Used by |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | GitHub secret, passed in the step `env` | `main` in `check_website.py` |
| `TELEGRAM_CHAT_ID` | GitHub secret, passed in the step `env` | `main` in `check_website.py` |
| `GITHUB_ACTIONS` | Set by GitHub Actions | `main` in `check_website.py`, to decide whether to fail loudly |

## Local run

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python check_website.py --dry-run
```

The steps are described in [README.md](../../README.md) and [Instruction.md](../../Instruction.md).

## Hosting

Not applicable: no web server, container or hosting platform is used. There is no Dockerfile in the repository.
