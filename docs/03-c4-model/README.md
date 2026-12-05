# C4 model

The [C4 model](https://c4model.com) shows the architecture as maps at different zoom levels.
These pages are the one source of the diagrams. The [arc42 pages](../02-arc42/README.md) link
here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [01-system-context.md](01-system-context.md) | Site Sentinel as one box, its owner and the external systems | Everyone |
| 2 | [02-container.md](02-container.md) | The runnable parts: the workflow, the checker script and the config file | Technical people |
| 3 | [03-component.md](03-component.md) | The functions inside the checker script | Developers |
| 4 | [04-code.md](04-code.md) | Classes and entities. Not applicable for this project | Developers |
| + | [05-deployment.md](05-deployment.md) | Where the containers run: GitHub Actions and the Ubuntu runner | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and
   components) and a one-line responsibility.
2. Every arrow has one direction and a label: a verb phrase and the protocol or technology.
3. Every diagram has a heading that gives its level and scope.
4. A diagram has at most about 15 to 20 elements.
5. Names are the same on every level, in arc42, in the ADRs and in the RTM. The names used here
   are the list below.
6. Only what exists. Every element and arrow is backed by code or config. Platform behaviour that
   the code does not call directly is not drawn.

## Names used on every page

| Name | Kind | Meaning |
|------|------|---------|
| Site owner | Person | The person who edits `config.yaml`, starts runs by hand and reads the reports |
| Site Sentinel | Software system | The whole project |
| Daily Workflow | Container | `.github/workflows/daily-check.yml` |
| Checker Script | Container | `check_website.py`, run with Python 3.12 |
| Configuration File | Container (data store) | `config.yaml`, the sites and settings |
| Config Loader | Component | `load_config` |
| Site Checker | Component | `check_site`, runs the enabled checks for one site |
| Certificate Reader | Component | `get_ssl_days_left`, reads the TLS certificate expiry |
| Report Builder | Component | `build_message`, writes the report text |
| Telegram Sender | Component | `send_telegram` and `split_message`, posts the report |
| Entry Point | Component | `main`, runs the steps in order and sets the exit code |
| GitHub Actions | External system | Schedules the job, runs the runner and stores the secrets |
| Monitored Websites | External system | The sites listed in `config.yaml` |
| Telegram Bot API | External system | `api.telegram.org`, receives the `sendMessage` calls |
| Telegram App | External system | The owner's Telegram client, which shows the report |

**Evidence:** `check_website.py`, `config.yaml`, `.github/workflows/daily-check.yml`
