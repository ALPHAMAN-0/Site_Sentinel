# C4 Deployment: where Site Sentinel runs

This supplementary diagram shows where the containers run. Each daily run starts a new GitHub-hosted
Ubuntu virtual machine, which is discarded when the run ends.

```mermaid
flowchart TB
    subgraph ghCloud ["GitHub [Deployment node: GitHub Actions service]"]
        wfI["<b>Daily Workflow</b><br/>[Container: GitHub Actions YAML]"]
        subgraph runner ["Ubuntu runner [Deployment node: ubuntu-latest VM, 5 minute job limit]"]
            scriptI["<b>Checker Script</b><br/>[Container: Python 3.12]"]
            cfgI[("<b>Configuration File</b><br/>[Container: config.yaml, checked out from the repository]")]
        end
        secrets[("<b>Repository secrets</b><br/>[Container: GitHub Actions secrets]<br/>TELEGRAM_BOT_TOKEN, TELEGRAM_CHAT_ID")]
    end
    sites["<b>Monitored Websites</b><br/>[External System]"]
    bot["<b>Telegram Bot API</b><br/>[External System]"]

    wfI -->|"Starts the runner and the steps using<br/>[GitHub Actions]"| runner
    secrets -->|"Passed to the step as environment variables using<br/>[GitHub Actions]"| scriptI
    scriptI -->|"Reads the settings using<br/>[file read]"| cfgI
    scriptI -->|"Requests pages using<br/>[HTTPS]"| sites
    scriptI -->|"Posts the report using<br/>[HTTPS]"| bot

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class wfI,scriptI,cfgI,secrets c4container
    class sites,bot c4external
    style ghCloud fill:none,stroke:#444444
    style runner fill:none,stroke:#444444
```

## Environments

| Environment | What runs | How it is reached |
|-------------|-----------|-------------------|
| GitHub Actions (daily) | The whole diagram above | Cron at 03:00 UTC |
| GitHub Actions (manual) | The same, started from the Actions tab | `workflow_dispatch` button |
| Local (developer machine) | `python check_website.py --dry-run` in a virtual environment, with no Telegram call | Run by hand. The local run is described in [arc42 section 7](../02-arc42/07-deployment-view.md) |

Production hosting is GitHub Actions. There is no other server or container image.

**Evidence:** `.github/workflows/daily-check.yml`, `check_website.py`, `config.yaml`, `README.md`
