# C4 Level 2: Container, Site Sentinel

This diagram zooms into Site Sentinel. It shows the three containers that make up the system,
and the external systems around them. It is for technical people.

```mermaid
flowchart TB
    owner(["<b>Site owner</b><br/>[Person]<br/>Edits the settings and reads the reports"])
    gha["<b>GitHub Actions</b><br/>[External System]<br/>Schedules the job and stores the secrets"]
    sites["<b>Monitored Websites</b><br/>[External System]<br/>The sites being checked"]
    bot["<b>Telegram Bot API</b><br/>[External System]<br/>Accepts report messages"]

    subgraph boundary ["Site Sentinel [Software System]"]
        wf["<b>Daily Workflow</b><br/>[Container: GitHub Actions YAML]<br/>Defines when the job runs and which steps run"]
        script["<b>Checker Script</b><br/>[Container: Python 3.12, requests, BeautifulSoup]<br/>Checks each site and sends the report"]
        cfg[("<b>Configuration File</b><br/>[Container: YAML file]<br/>Sites, checks and limits")]
    end

    owner -->|"Edits config.yaml and starts runs using<br/>[Git, GitHub web]"| cfg
    gha -->|"Starts the job on cron 0 3 * * * or by hand using<br/>[GitHub Actions]"| wf
    wf -->|"Runs the script, with the secrets as environment variables using<br/>[shell step]"| script
    script -->|"Reads the sites and settings using<br/>[YAML, PyYAML]"| cfg
    script -->|"Requests pages and reads certificates using<br/>[HTTPS, TLS]"| sites
    script -->|"Posts the report using<br/>[HTTPS, JSON]"| bot

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class owner c4person
    class wf,script,cfg c4container
    class gha,sites,bot c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Daily Workflow | Container | GitHub Actions YAML | Sets the cron schedule, the manual trigger, the runner, the job timeout and the secrets |
| Checker Script | Container | Python 3.12, requests, BeautifulSoup, PyYAML | Runs the checks, builds the report, sends it and sets the exit code |
| Configuration File | Container (data store) | YAML | Lists the sites and the on or off checks, and sets the limits |
| GitHub Actions | External system | GitHub-hosted `ubuntu-latest` runner | Runs the workflow and stores the secrets |
| Monitored Websites | External system | HTTP and HTTPS servers | Answer requests |
| Telegram Bot API | External system | HTTPS JSON API | Accepts report messages |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Site owner | Configuration File | Edits the sites and checks | Git, GitHub web |
| GitHub Actions | Daily Workflow | Starts the job | Cron, `workflow_dispatch` |
| Daily Workflow | Checker Script | Installs the packages and runs `check_website.py` | Shell step |
| Checker Script | Configuration File | Reads the sites and settings | YAML |
| Checker Script | Monitored Websites | Requests pages and reads certificate expiry | HTTPS, TLS |
| Checker Script | Telegram Bot API | Posts the report | HTTPS, JSON |

The Checker Script's internal parts are in [Level 3](03-component.md).

**Evidence:** `.github/workflows/daily-check.yml`, `check_website.py`, `config.yaml`, `requirements.txt`
