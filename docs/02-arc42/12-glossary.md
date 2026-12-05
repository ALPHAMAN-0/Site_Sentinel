# 12. Glossary

| Term | Meaning in this project |
|------|-------------------------|
| ADR | Architecture Decision Record. A short note on one decision. See [04-adr](../04-adr/README.md). |
| arc42 | The architecture documentation template used in this folder. |
| BotFather | The Telegram bot that creates bot tokens. |
| Chat ID | The Telegram number of the chat that receives the report. Read from `TELEGRAM_CHAT_ID`. |
| Checker Script | `check_website.py`, the one Python file that runs the checks. |
| Config file | `config.yaml`, which lists the sites and the on or off checks. |
| Cron | A schedule format. `0 3 * * *` means 03:00 UTC every day. |
| CSS selector | A pattern that picks an element on a page, such as `h1`. |
| Dry run | A run with `--dry-run`. It prints the report and sends nothing. |
| DOWN | A site that cannot be reached, or returns HTTP 400 or higher. |
| Element | One entry under `elements` in `config.yaml`, with a `label` and a `selector`. |
| GitHub Actions | GitHub's service that runs workflows on its own machines. |
| MADR | Markdown Architectural Decision Records, the ADR format used in [04-adr](../04-adr/README.md). |
| Mermaid | A text format for diagrams, rendered on GitHub. |
| Meta description | The `<meta name="description">` text of a page. |
| Monitored website | A site listed under `sites` in `config.yaml`. |
| Notify | The config setting that controls when a report is sent: `always` or `only_on_problem`. |
| RTM | Requirements traceability matrix. See [05-rtm](../05-rtm/README.md). |
| Runner | The virtual machine that GitHub Actions gives a job. |
| Secret | A value stored in GitHub and passed to a run as an environment variable. |
| TLS certificate | The certificate that makes a site's HTTPS work. The check reads its expiry date. |
| UP | A site that answers with an HTTP status below 400. |
| Workflow | A YAML file in `.github/workflows/` that describes an automation. |

**Evidence:** `check_website.py`, `config.yaml`, `.github/workflows/daily-check.yml`
