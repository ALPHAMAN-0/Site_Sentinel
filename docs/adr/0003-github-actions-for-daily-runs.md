# ADR-0003: Run the checks on GitHub Actions on a daily schedule

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The checks must run every day, with no server to keep on. The README says the project was built to learn GitHub Actions. The workflow file sets a cron schedule and a manual trigger.

## Decision
We run the checks in a GitHub Actions workflow, `.github/workflows/daily-check.yml`. It runs on a schedule at 03:00 UTC and on the `workflow_dispatch` button, on `ubuntu-latest`.

## Alternatives Considered
### Alternative 1: Cron job on the owner's own computer
- **Pros**: Full control. No GitHub limits.
- **Cons**: The computer must be on. The secrets would be stored locally.
- **Why not**: The repository does not say. (inferred) The guide says the workflow runs on GitHub.

### Alternative 2: A hosted uptime-monitoring service
- **Pros**: Built for monitoring, with alerts.
- **Cons**: Less of a learning project. Telegram would need its own setup. (inferred)
- **Why not**: The repository does not say. (inferred)

## Consequences
### Positive
- No server to run. GitHub keeps the logs of each run.
- Secrets are stored in GitHub and passed to the run as environment variables.
- A failed run sends GitHub's failure email, which is a second alert.

### Negative
- Schedule times are in UTC and must be converted by hand.
- Scheduled runs can be delayed when GitHub is busy ([Instruction.md](../../Instruction.md)).

### Risks
- The guide says GitHub disables schedules in public repositories after 60 days with no commits. This is not verified here.
