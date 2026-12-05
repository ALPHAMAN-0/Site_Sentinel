---
status: accepted
date: 2026-09-16
decision-makers: project maintainers
---

# Run the checks on GitHub Actions on a daily schedule

## Context and Problem Statement

The checks must run every day, without a server that the owner has to keep running. The README
says the project was built to learn GitHub Actions. Where and how should the daily run happen?

## Decision Drivers

* No server to keep running.
* The secrets for the Telegram bot must be stored safely.
* The project is a learning project for GitHub Actions.

## Considered Options

* GitHub Actions workflow on a daily schedule and a manual trigger
* Cron job on the owner's own computer
* A hosted uptime-monitoring service

## Decision Outcome

Chosen option: "GitHub Actions workflow on a daily schedule and a manual trigger", because it needs
no server, GitHub stores the secrets and passes them to the run, and GitHub keeps the log of each
run.

The workflow is `.github/workflows/daily-check.yml`. It runs at 03:00 UTC on a cron schedule and
on the `workflow_dispatch` button, on `ubuntu-latest`.

### Consequences

* Good, because there is no server to run, and GitHub keeps the log of each run.
* Good, because secrets are stored in GitHub and passed to the run as environment variables.
* Good, because a failed run sends GitHub's failure email, which is a second alert.
* Bad, because schedule times are in UTC and must be converted by hand.
* Bad, because scheduled runs can start late when GitHub is busy. The guide says a delay of 5 to
  30 minutes is normal ([Instruction.md](../../Instruction.md), troubleshooting).
* Bad, because the guide says GitHub disables schedules in public repositories after 60 days with
  no commits. This is not verified here (see [R4](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`.github/workflows/daily-check.yml` contains the cron entry `0 3 * * *` and the
`workflow_dispatch` trigger. The run is checked in the Actions tab of the repository.

## Pros and Cons of the Options

### Cron job on the owner's own computer

* Good, because the owner has full control, and GitHub limits do not apply.
* Bad, because the computer must be on at the scheduled time (inferred).
* Bad, because the secrets would be stored on the local machine (inferred).

### A hosted uptime-monitoring service

* Good, because it is built for monitoring and has alerts.
* Bad, because it is less of a learning project for GitHub Actions (inferred).
* Bad, because Telegram would need its own setup (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`.github/workflows/daily-check.yml`, `README.md`, `Instruction.md`, first commit `4cd6462`
(2026-09-16). The original reasoning was not recorded; points marked (inferred) are reconstructed.
