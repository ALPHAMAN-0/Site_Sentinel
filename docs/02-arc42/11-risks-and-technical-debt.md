# 11. Risks and technical debt

Real items found in the code, the config and the guide. The IDs are stable, so other pages can link
to them. Rows with the most effect on the daily report are R1, R11, R2 and R3.

| # | Risk or debt | Evidence | Impact | Suggested mitigation |
|---|--------------|----------|--------|----------------------|
| R1 | A config element without `label` or `selector` raises `KeyError` in `check_site`. The run stops before the report is sent. | `check_website.py` (`check_site`, `element["label"]`, `element["selector"]`) | Silent loss of the daily report | Validate each element in `load_config` and report a clear error |
| R2 | The `ssl_expiry` check also controls the "not using HTTPS" warning. With `ssl_expiry: false`, an HTTP-only site shows no warning. | `check_website.py` (`check_site`, the `ssl_expiry` block) | A site without HTTPS goes unnoticed | Move the HTTPS warning out of the `ssl_expiry` block |
| R3 | Telegram chunks are sent in order. If one chunk fails, the rest are not sent, and the run fails. | `check_website.py` (`send_telegram` returns `False` on the first error) | Partial report | Retry a failed chunk, or send a short notice when a chunk fails |
| R4 | Scheduled runs can stop. [Instruction.md](../../Instruction.md) says GitHub disables schedules in public repositories after 60 days with no commits. This is stated in the guide and not verified here. | `Instruction.md` (troubleshooting table) | No daily reports | Run the workflow by hand, or add a periodic commit or keep-alive job |
| R5 | Some sites block GitHub runner IP addresses, so they can look DOWN when they are up. The guide says so. | `Instruction.md` (troubleshooting table) | False DOWN alerts | Check the site from another network, or use a different URL |
| R6 | There are no automated tests. | No test files in the repository | Changes can break checks without notice | Add unit tests for `shorten`, `split_message` and `build_message` |
| R7 | `requirements.txt` sets lower bounds only, and there is no lock file. | `requirements.txt` | Different package versions over time | Add a lock file, or pin exact versions |
| R8 | `response_time` uses the `elapsed` value of `requests`. This is the time until the response headers are read, not the full page download (inferred). | `check_website.py` (`check_site`, `response.elapsed`) | Response time may be lower than the full download time | Document the measure, or time the full download |
| R9 | The Telegram token is in the request URL. | `check_website.py` (`send_telegram`) | If an exception message is ever printed, the token could leak | Keep the current rule: print only the error type |
| R10 | The default `config.yaml` points to a GitHub profile page, not to a monitored site. The file says to replace it. | `config.yaml` | Low: the default may be mistaken for a real site | Replace the default with a placeholder domain |
| R11 | A single request decides DOWN. There is no retry, so one slow or failed request marks the site DOWN and fails the run. | `check_website.py` (`check_site`, one `requests.get` call) | False DOWN alerts and failed runs | Retry once after a short wait before marking the site DOWN |
| R12 | `.gitignore` lists `.env` only. Files such as `.env.local` are not ignored. | `.gitignore` | A local secrets file with another name could be committed | Add `.env.*`, and allow only example files such as `.env.example` |
| R13 | The workflow references its actions by major version tag, not by commit SHA. | `.github/workflows/daily-check.yml` (`uses:` lines) | Low: a changed tag changes the code that runs with the secrets | Pin each action to a full commit SHA, and update it on purpose |

**Evidence:** `check_website.py`, `config.yaml`, `requirements.txt`, `.gitignore`,
`.github/workflows/daily-check.yml`, `Instruction.md`
