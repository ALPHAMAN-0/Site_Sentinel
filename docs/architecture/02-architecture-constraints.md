# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|---|---|
| Python 3, with Python 3.12 on the runner | `.github/workflows/daily-check.yml` |
| Runs on `ubuntu-latest`, a fresh GitHub-hosted VM every time | `.github/workflows/daily-check.yml` |
| Schedule is written in cron format and always in UTC | `.github/workflows/daily-check.yml`, [Instruction.md](../../Instruction.md) |
| Telegram rejects messages longer than 4096 characters | `check_website.py` (comment on `TELEGRAM_LIMIT`) |
| Telegram messages use HTML parse mode, so text is escaped | `check_website.py` (`build_message`) |
| Python packages: requests, beautifulsoup4, PyYAML | `requirements.txt` |
| No persistent storage. Each run starts with no memory of earlier runs. | `check_website.py` (no file or database writes) |

## Organisational constraints

- The project is a learning project for GitHub Actions (inferred from [README.md](../../README.md)).
- The guide is written for beginners, with each step in order (see [Instruction.md](../../Instruction.md)).

## Conventions

- Secret names are `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`. The names must match exactly.
- Report times use a fixed UTC+6 offset for Bangladesh time, because Bangladesh has no daylight saving time.
- Settings in `config.yaml` use the keys `settings` and `sites`. Check keys are `status`, `response_time`, `title`, `description`, `ssl_expiry` and `elements`.
