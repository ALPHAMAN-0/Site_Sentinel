# 2. Architecture constraints

Constraints the code and the workflow put on the design.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Python 3, with Python 3.12 on the runner | `.github/workflows/daily-check.yml` sets up Python `3.12` |
| Runs on `ubuntu-latest`, a fresh GitHub-hosted VM every time | `.github/workflows/daily-check.yml` (`runs-on`) |
| Job timeout of 5 minutes | `.github/workflows/daily-check.yml` (`timeout-minutes`) |
| Schedule is written in cron format and always in UTC | `.github/workflows/daily-check.yml`, [Instruction.md](../../Instruction.md) |
| Third-party packages: requests `>=2.32`, beautifulsoup4 `>=4.12`, PyYAML `>=6.0` | `requirements.txt` |
| Telegram rejects messages longer than 4096 characters | `check_website.py` (comment on `TELEGRAM_LIMIT`) |
| Telegram messages use HTML parse mode, so text is escaped | `check_website.py` (`build_message`, `escape`) |
| No persistent storage. Each run starts with no memory of earlier runs | `check_website.py` (no file or database writes) |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| The project is a learning project for GitHub Actions | [README.md](../../README.md) |
| The guide is written for beginners, with each step in order | [Instruction.md](../../Instruction.md) |
| Single maintainer | The repository has one owner and no other contributors in its history (inferred from `git log`) |

## Conventions

- Secret names are `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`. The names must match exactly
  (`check_website.py`, `.github/workflows/daily-check.yml`).
- Report times use a fixed UTC+6 offset for Bangladesh time, because Bangladesh has no daylight
  saving time (`BANGLADESH_TZ` in `check_website.py`).
- Settings in `config.yaml` use the top-level keys `settings` and `sites`. Check keys are `status`,
  `response_time`, `title`, `description`, `ssl_expiry` and `elements`.
- The code is one file with one function per step, with comments that explain each step in plain
  words.

**Evidence:** `requirements.txt`, `.github/workflows/daily-check.yml`, `check_website.py`, `config.yaml`
