# C4 Level 1: System Context, Site Sentinel

This diagram shows Site Sentinel as one box, the site owner who uses it, and the external systems
it talks to. It is for everyone.

```mermaid
flowchart TB
    owner(["<b>Site owner</b><br/>[Person]<br/>Chooses the sites and checks, reads the reports"])
    sentinel["<b>Site Sentinel</b><br/>[Software System]<br/>Checks websites every day and reports the result"]
    gha["<b>GitHub Actions</b><br/>[External System]<br/>Runs the daily job and stores the secrets"]
    sites["<b>Monitored Websites</b><br/>[External System]<br/>The sites listed in config.yaml"]
    bot["<b>Telegram Bot API</b><br/>[External System]<br/>Accepts the report messages"]
    app["<b>Telegram App</b><br/>[External System]<br/>Shows the report on the owner's phone"]

    owner -->|"Edits config.yaml and starts runs by hand using<br/>[GitHub web and Git]"| sentinel
    gha -->|"Starts the daily job on a cron schedule using<br/>[GitHub Actions]"| sentinel
    sentinel -->|"Requests each page and reads its TLS certificate using<br/>[HTTPS]"| sites
    sentinel -->|"Posts the report using<br/>[HTTPS, JSON]"| bot
    bot -->|"Delivers the report to<br/>[Telegram]"| app
    owner -->|"Reads the report on<br/>[Telegram app]"| app

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class owner c4person
    class sentinel c4system
    class gha,sites,bot,app c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Site owner | Person | Git, GitHub web | Chooses the sites and checks, starts runs by hand, reads reports |
| Site Sentinel | Software system | Python 3.12, GitHub Actions | Checks the sites and sends one report a day |
| GitHub Actions | External system | GitHub-hosted runner | Schedules the run and stores the two Telegram secrets |
| Monitored Websites | External system | HTTP and HTTPS servers | Answer the page request and present the TLS certificate |
| Telegram Bot API | External system | HTTPS JSON API | Accepts `sendMessage` requests with a bot token |
| Telegram App | External system | Telegram client | Shows the message on the owner's phone |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Site owner | Site Sentinel | Edits `config.yaml` and starts runs by hand | GitHub web and Git |
| GitHub Actions | Site Sentinel | Starts the daily job | Cron schedule, `workflow_dispatch` |
| Site Sentinel | Monitored Websites | Requests each page and reads the certificate expiry | HTTPS (or HTTP) GET, TLS on port 443 by default |
| Site Sentinel | Telegram Bot API | Posts the report | HTTPS POST, JSON |
| Telegram Bot API | Telegram App | Delivers the message | Telegram |
| Site owner | Telegram App | Reads the report | Telegram app |

**Evidence:** `check_website.py` (`check_site`, `send_telegram`), `.github/workflows/daily-check.yml`,
`config.yaml`, `README.md`
