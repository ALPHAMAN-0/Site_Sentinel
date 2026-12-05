# 3. Context and scope

Who and what Site Sentinel talks to, and where its border is.

## Business context

| Partner or user | What they exchange with Site Sentinel |
|-----------------|---------------------------------------|
| Site owner | Edits `config.yaml`, starts runs by hand, reads Telegram reports |
| Monitored websites | Receive one HTTP request per run and one TLS connection for the certificate check |
| Telegram | Delivers the report to the owner's phone or chat |
| GitHub | Stores the code and secrets, and runs the schedule and the job |

## Technical context

| External system | Interface | Used for |
|-----------------|-----------|----------|
| Monitored websites | HTTPS (or HTTP) GET request, TLS connection on port 443 by default | Status, response time, title, description, elements, certificate |
| Telegram Bot API | HTTPS `sendMessage` POST with a JSON body | Sending the report |
| GitHub Actions | Workflow file, cron schedule, `workflow_dispatch` button, secrets as environment variables | Scheduling, running and passing the secrets |

The endpoint of the Telegram API is fixed in the code. No endpoint or site address is read from an
environment variable. The site addresses come from `config.yaml`.

The diagram is the [C4 Level 1 page](../03-c4-model/01-system-context.md).

## Scope

In scope: checking the configured sites, building the report, sending it, and failing the run when
a site is down or the report cannot be sent.

Out of scope:

- Checking page content that JavaScript builds after load. Such an element shows as not found
  (inferred from [Instruction.md](../../Instruction.md)).
- Storing history between runs.
- Alerts other than Telegram and the GitHub failed-run email.

**Evidence:** `check_website.py`, `.github/workflows/daily-check.yml`, `config.yaml`, `Instruction.md`
