# 8. Crosscutting concepts

Concepts that apply across the code: configuration, errors, output, secrets, escaping and testing.

## Configuration

`config.yaml` holds the settings and the sites. Defaults live in code and apply when a key is
missing:

| Setting | Default in code | Meaning |
|---------|-----------------|---------|
| `timeout_seconds` | 15 | Wait this long for a site. Telegram requests always use 15 seconds. |
| `slow_response_ms` | 3000 | Warn above this response time |
| `ssl_warning_days` | 14 | Warn when the certificate has fewer days left |
| `notify` | `always` | `always` or `only_on_problem` |

The code checks only that `sites` is not empty and that each site has a `url`. If not, the script
prints a message and exits with code 1. Other keys are not validated. An element entry without
`label` or `selector` stops the run ([R1](11-risks-and-technical-debt.md)).

## Error handling

- A failed request becomes a problem line in the report. It does not stop the run.
- A request error includes the exception name, such as `ConnectionError` or `SSLError`. Because
  `requests` verifies TLS certificates by default, a site with an invalid certificate is reported as
  not reachable.
- SSL errors and timeouts are `OSError` subclasses and are caught in the SSL check.
- An invalid CSS selector is caught and reported as a problem.
- A Telegram failure prints the error type only. The message is not printed, because it can contain
  the token in the URL. The run then fails ([§6, scenario 4](06-runtime-view.md)).

## Logging and output

The full report is printed to standard output. GitHub shows it in the Actions log. The script writes
no log file. GitHub hides secret values in the logs.

## Secrets and authentication

- The monitored sites are read with an anonymous GET request and a browser-style User-Agent that
  names DailyWebsiteChecker. The script does not send cookies or credentials.
- The Telegram bot token is part of the Bot API URL. The code avoids printing that URL.
- Secrets are read from `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`. No value is stored in the
  repository. The `.gitignore` file lists `.env`, so a local file with that exact name is not
  committed ([R12](11-risks-and-technical-debt.md)).
- The workflow has `contents: read` permission only ([§10](10-quality-requirements.md)).

## Output escaping and limits

- All text in the report goes through HTML escaping (`escape` from the standard library), because
  Telegram uses HTML parse mode.
- Page text is shortened to 200 characters (`shorten`).
- Reports are split between sites into chunks under 4000 characters (`split_message`). A single
  site block longer than 4000 characters is not split ([NFR-01](../05-rtm/README.md#non-functional-requirements)).

## Persistence

Not applicable: the program stores nothing. Each run is independent.

## Internationalisation

Report labels are in English. The report time is shown in Bangladesh time (UTC+6, fixed offset).
Page text is shown as found on the site.

## Testing approach

Not applicable: the repository has no automated tests. The RTM lists every requirement with
`None (no automated test)` ([RTM](../05-rtm/README.md)).

**Evidence:** `check_website.py`, `config.yaml`, `.gitignore`, `.github/workflows/daily-check.yml`
