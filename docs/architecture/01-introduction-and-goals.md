# 1. Introduction and goals

## Purpose

Site Sentinel checks whether websites are up, and collects a few facts about each one. It sends the result to a Telegram chat once a day. The project was built to learn GitHub Actions (see [README.md](../../README.md)).

## Key features

- Up or down check for each site. A site is DOWN if it cannot be reached or returns an HTTP status of 400 or higher.
- Optional checks, switched on or off in `config.yaml`: HTTP status code, response time, page title, meta description, SSL certificate expiry, and text from CSS selectors.
- Warnings for slow responses, certificates that expire soon, missing page elements, and sites that do not use HTTPS.
- A Telegram report, sent every day or only when there is a problem.
- A dry-run mode (`--dry-run`) that prints the report and sends nothing.

## Quality goals

The order below is inferred from the code comments and the README.

1. **Easy to change.** The user chooses checks and sites in `config.yaml`. No code change is needed.
2. **Visible failures.** A run that finds a DOWN site exits with code 1, so GitHub marks the run as failed.
3. **No servers to run.** The checks run on GitHub-hosted runners on a schedule.
4. **Secrets stay secret.** The Telegram token and chat ID come from GitHub secrets, and the token is never printed.

## Stakeholders

| Stakeholder | Interest |
|---|---|
| Repository owner | Runs the checks, edits `config.yaml`, reads the Telegram reports |
| Visitors of the monitored sites | Not involved in the system. Their sites are only read. |
| Learners using `Instruction.md` | Follow the beginner guide to build the same setup |
