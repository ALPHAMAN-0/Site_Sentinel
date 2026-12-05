# 8. Crosscutting concepts

## Configuration

`config.yaml` holds the settings and the sites. Defaults live in code and apply when a key is missing:

| Setting | Default in code | Meaning |
|---|---|---|
| `timeout_seconds` | 15 | Wait this long for a site, and for Telegram requests use 15 seconds fixed |
| `slow_response_ms` | 3000 | Warn above this response time |
| `ssl_warning_days` | 14 | Warn when the certificate has fewer days left |
| `notify` | `always` | `always` or `only_on_problem` |

The code checks only that `sites` is not empty and that each site has a `url`. Other keys are not validated.

## Error handling

- A failed request becomes a problem line in the report. It does not stop the run.
- SSL errors and timeouts are `OSError` subclasses and are caught in the SSL check.
- An invalid CSS selector is caught and reported as a problem.
- A Telegram failure prints the error type only. The message is not printed, because it can contain the token in the URL.

## Logging and output

The full report is printed to standard output. GitHub shows it in the Actions log. The script prints no separate log file. Secrets are hidden by GitHub in the logs.

## Secrets and authentication

- The monitored sites are read with an anonymous GET request and a browser-style User-Agent that names DailyWebsiteChecker.
- The Telegram bot token is part of the Bot API URL. The code avoids printing that URL.
- Secrets are read from `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`. The .env files are listed in .gitignore.

## Output escaping and limits

- All text in the report goes through HTML escaping, because Telegram uses HTML parse mode.
- Page text is shortened to 200 characters.
- Reports are split between sites into chunks under 4000 characters.

## Persistence

Not applicable: the program stores nothing. Each run is independent.

## Internationalisation

Report labels are in English. Report time is shown in Bangladesh time (UTC+6). Page text is shown as found on the site.
