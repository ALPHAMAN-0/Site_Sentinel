# 3. Context and scope

## Business context

| Partner or user | What they exchange with Site Sentinel |
|---|---|
| Repository owner | Edits `config.yaml`, starts runs by hand, reads Telegram reports |
| Monitored websites | Receive one HTTP request per run and one TLS connection for the certificate check |
| Telegram | Delivers the report to the owner's phone or chat |
| GitHub | Stores the code and secrets, and runs the schedule and the job |

## Technical context

| External system | Interface | Used for |
|---|---|---|
| Monitored websites | HTTPS (or HTTP) GET request, TLS connection on port 443 by default | Status, response time, title, description, elements, certificate |
| Telegram Bot API | HTTPS `sendMessage` POST with JSON body | Sending the report |
| GitHub Actions | Workflow file, cron schedule, `workflow_dispatch` button, secrets as environment variables | Scheduling, running and passing the secrets |

```mermaid
flowchart LR
    Owner["Repository owner"] -->|"edits config.yaml and reads reports"| Phone["Telegram app"]
    GH["GitHub Actions"] -->|"starts the daily job"| Runner["Ubuntu runner"]
    Runner -->|"runs check_website.py"| Sites["Monitored websites"]
    Runner -->|"sendMessage request"| Bot["Telegram Bot API"]
    Bot -->|"delivers report"| Phone
```

## Scope

In scope: checking the configured sites, building the report, sending it, and failing the run when a site is down.

Out of scope: checking page content that JavaScript builds after load (inferred from [Instruction.md](../../Instruction.md), which says such elements show as not found), storing history, and alerts other than Telegram and the GitHub failed-run email.
