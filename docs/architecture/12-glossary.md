# 12. Glossary

| Term | Meaning in this project |
|------|-------------------------|
| ADR | Architecture Decision Record. A short note on one decision. See [adr/](../adr/README.md). |
| arc42 | The architecture documentation template used in this folder. |
| BotFather | The Telegram bot that creates bot tokens. |
| Chat ID | The Telegram number of the chat that receives the report. |
| CSS selector | A pattern that picks an element on a page, such as `h1`. |
| Cron | A schedule format. `0 3 * * *` means 03:00 UTC every day. |
| DOWN | A site that cannot be reached or returns HTTP 400 or higher. |
| Dry run | A run with `--dry-run`. It prints the report and sends nothing. |
| GitHub Actions | GitHub's service that runs workflows on its own machines. |
| Mermaid | A text format for diagrams, rendered on GitHub. |
| Meta description | The `<meta name="description">` text of a page. |
| Notify | The config setting that controls when a report is sent. |
| RTM | Requirements traceability matrix. See [requirements/](../requirements/traceability-matrix.md). |
| Runner | The virtual machine that GitHub Actions gives a job. |
| Secret | A value stored in GitHub and passed to a run as an environment variable. |
| TLS certificate | The certificate that makes a site's HTTPS work. The check reads its expiry date. |
| UP | A site that answers with HTTP status below 400. |
| Workflow | A YAML file in `.github/workflows/` that describes an automation. |
