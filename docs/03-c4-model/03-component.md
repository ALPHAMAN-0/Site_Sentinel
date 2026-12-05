# C4 Level 3: Component, Checker Script

This diagram zooms into the Checker Script, the only container with real structure. It is for
developers. The file has one Python module, so the components are its functions.

## Checker Script

```mermaid
flowchart TB
    owner(["<b>Site owner</b><br/>[Person]"])
    gha["<b>GitHub Actions</b><br/>[External System]<br/>Provides the secrets as environment variables"]
    cfg[("<b>Configuration File</b><br/>[Container: YAML]")]
    sites["<b>Monitored Websites</b><br/>[External System]"]
    bot["<b>Telegram Bot API</b><br/>[External System]"]

    subgraph scriptBoundary ["Checker Script [Container: Python 3.12]"]
        entry["<b>Entry Point</b><br/>[Component: main]<br/>Runs the steps in order and sets the exit code"]
        loader["<b>Config Loader</b><br/>[Component: load_config]<br/>Reads config.yaml with PyYAML"]
        checker["<b>Site Checker</b><br/>[Component: check_site]<br/>Runs the enabled checks for one site"]
        cert["<b>Certificate Reader</b><br/>[Component: get_ssl_days_left]<br/>Returns the days left on the certificate"]
        builder["<b>Report Builder</b><br/>[Component: build_message]<br/>Writes the HTML report text"]
        sender["<b>Telegram Sender</b><br/>[Component: send_telegram, split_message]<br/>Posts report chunks under 4000 characters"]
    end

    owner -->|"Edits"| cfg
    gha -->|"Runs the script, passes the secrets using<br/>[environment variables]"| entry
    entry -->|"Loads the settings using<br/>[function call]"| loader
    loader -->|"Reads the file using<br/>[YAML]"| cfg
    entry -->|"Checks each site using<br/>[function call]"| checker
    checker -->|"Requests the page using<br/>[HTTPS, requests]"| sites
    checker -->|"Reads the certificate using<br/>[TLS, ssl]"| cert
    cert -->|"Opens a TLS connection to<br/>[HTTPS]"| sites
    entry -->|"Builds the text using<br/>[function call]"| builder
    entry -->|"Sends the text using<br/>[function call]"| sender
    sender -->|"Posts each chunk using<br/>[HTTPS, JSON]"| bot

    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    class owner c4person
    class gha,sites,bot c4external
    class cfg c4container
    class entry,loader,checker,cert,builder,sender c4component
    style scriptBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Entry Point | Component | `main` | Reads the arguments, runs the steps, prints the report, sets the exit code | `check_website.py` |
| Config Loader | Component | `load_config` | Reads the YAML file | `check_website.py` |
| Site Checker | Component | `check_site` | Runs the checks for one site and collects details and problems | `check_website.py` |
| Certificate Reader | Component | `get_ssl_days_left` | Opens a TLS connection and returns the days left | `check_website.py` |
| Report Builder | Component | `build_message` | Writes the HTML text, one block per site | `check_website.py` |
| Telegram Sender | Component | `send_telegram`, `split_message` | Splits the report between sites and posts each chunk | `check_website.py` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Entry Point | Config Loader | Loads the settings and the sites | Function call |
| Config Loader | Configuration File | Reads `config.yaml` | YAML |
| Entry Point | Site Checker | Checks each site in turn | Function call |
| Site Checker | Monitored Websites | One GET request per run, with a timeout | HTTPS, requests |
| Site Checker | Certificate Reader | Reads the expiry date when `ssl_expiry` is on | Function call |
| Certificate Reader | Monitored Websites | Opens a second TLS connection to port 443 by default | TLS, `ssl` |
| Entry Point | Report Builder | Turns the results into text | Function call |
| Entry Point | Telegram Sender | Sends the text unless `--dry-run` or `notify` says no | Function call |
| Telegram Sender | Telegram Bot API | One `sendMessage` call per chunk | HTTPS, JSON |

## Other containers

- **Daily Workflow:** one container, shown in [Level 2](02-container.md). No component diagram:
  it is a single YAML file with one job and five steps.
- **Configuration File:** a data file, no structure of its own. No component diagram.

**Evidence:** `check_website.py`, `config.yaml`, `.github/workflows/daily-check.yml`
