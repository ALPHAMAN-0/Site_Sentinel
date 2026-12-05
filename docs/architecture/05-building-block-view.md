# 5. Building block view

## Level 1: the whole system

```mermaid
flowchart TD
    W["daily-check.yml workflow"] -->|"runs"| M["main"]
    C["config.yaml"] -->|"read by"| LC["load_config"]
    M --> LC
    M -->|"for each site"| CS["check_site"]
    CS -->|"certificate expiry"| SSL["get_ssl_days_left"]
    CS -->|"shorten text"| SH["shorten"]
    M -->|"builds report"| BM["build_message"]
    M -->|"sends report"| ST["send_telegram"]
    ST -->|"splits long report"| SP["split_message"]
```

| Block | Responsibility | Source path |
|---|---|---|
| Workflow | Starts the job on a schedule or by hand, passes the secrets | `.github/workflows/daily-check.yml` |
| `main` | Reads the config, runs the checks, prints the report, sends it, sets the exit code | `check_website.py` |
| `load_config` | Reads `config.yaml` | `check_website.py` |
| `check_site` | Runs the enabled checks for one site and collects details and problems | `check_website.py` |
| `get_ssl_days_left` | Opens a TLS connection and returns the days left on the certificate | `check_website.py` |
| `shorten` | Collapses whitespace and cuts text to 200 characters | `check_website.py` |
| `build_message` | Writes the HTML report text | `check_website.py` |
| `send_telegram` | Posts each report chunk to the Telegram Bot API | `check_website.py` |
| `split_message` | Splits the report between sites into chunks under 4000 characters | `check_website.py` |
| Settings | Sites and check switches | `config.yaml` |
| Dependencies | Third-party libraries | `requirements.txt` |

## Level 2

Not applicable: the program is one file of about 245 lines. Its functions are listed in the table above.
