# 7. Deployment view

How Site Sentinel is built, run on GitHub Actions, configured and run locally.
The diagram is the [C4 deployment page](../03-c4-model/05-deployment.md).

## Build

Not applicable: there is no compile or build step. Each run installs the packages in
`requirements.txt` with `pip install -r requirements.txt`. The workflow caches pip downloads
(`cache: pip`).

## Run on GitHub Actions

| Item | Value | Source |
|------|-------|--------|
| Workflow name | Daily Website Check | `.github/workflows/daily-check.yml` |
| Triggers | Cron `0 3 * * *` (03:00 UTC) and `workflow_dispatch` | `.github/workflows/daily-check.yml` |
| Runner | `ubuntu-latest` | `.github/workflows/daily-check.yml` |
| Job timeout | 5 minutes | `.github/workflows/daily-check.yml` |
| Python | 3.12 | `.github/workflows/daily-check.yml` |
| Actions used | `actions/checkout` and `actions/setup-python`, both referenced by major version tag (as written in the workflow file) | `.github/workflows/daily-check.yml` |
| Steps | Download the code, set up Python with pip cache, install requirements, run `python check_website.py` | `.github/workflows/daily-check.yml` |
| Permissions | `contents: read` | `.github/workflows/daily-check.yml` |

```mermaid
flowchart LR
    Cron["Cron 0 3 * * *"] --> Job["Job check"]
    Button["Run workflow button"] --> Job
    Job --> Steps["Checkout, setup Python, pip install, run script"]
```

## Environment variables

| Name | Purpose | Required | Source |
|------|---------|----------|--------|
| `TELEGRAM_BOT_TOKEN` | Bot token for the Telegram Bot API | Yes, to send the report. Without it the report is printed but not sent. | GitHub secret, passed in the step `env` |
| `TELEGRAM_CHAT_ID` | Chat that receives the report | Yes, to send the report. Same rule as above. | GitHub secret, passed in the step `env` |
| `GITHUB_ACTIONS` | Tells the script it runs on GitHub, so a missing secret fails the run | No. Set by GitHub Actions. | Set by the runner, read in `main` |

## Configuration file

`check_website.py` reads `config.yaml` from the folder it is in. The `--config` option points it to
another file. The settings and their defaults are in [§8](08-crosscutting-concepts.md#configuration).

## Local run

These commands are from [README.md](../../README.md). They were not run for these docs.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python check_website.py --dry-run
```

`--dry-run` prints the report and sends nothing to Telegram. The `.venv/` folder is in `.gitignore`.

## Hosting

Not applicable: no web server, container or hosting platform is used. There is no Dockerfile in the
repository. The job runs on GitHub-hosted runners and nowhere else.

**Evidence:** `.github/workflows/daily-check.yml`, `check_website.py`, `requirements.txt`, `config.yaml`, `README.md`, `.gitignore`
