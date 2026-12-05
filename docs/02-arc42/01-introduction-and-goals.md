# 1. Introduction and goals

Site Sentinel checks whether websites are up, and collects a few facts about each one. It sends
the result to a Telegram chat once a day. The project was built to learn GitHub Actions
(from [README.md](../../README.md)).

## Requirements overview

- Up or down check for each site. A site is DOWN if it cannot be reached or returns an HTTP status
  of 400 or higher (FR-01).
- Optional checks, switched on or off in `config.yaml`: HTTP status code, response time, page
  title, meta description, SSL certificate expiry, and text from CSS selectors (FR-02 to FR-07).
- Warnings for slow responses, certificates that expire soon, missing page elements, and sites
  that do not use HTTPS (FR-03, FR-06, FR-07, FR-08).
- A Telegram report, sent every day or only when there is a problem (FR-09, FR-10).
- A dry-run mode (`--dry-run`) that prints the report and sends nothing (FR-11).

The full list, with IDs, sources and status, is in the [RTM](../05-rtm/README.md).

## Quality goals

The order below is inferred from the code comments and the README. Each goal names its
requirements in the [RTM](../05-rtm/README.md).

| Priority | Quality goal | Motivation | Requirements |
|----------|--------------|------------|--------------|
| 1 | Usability: easy to change | The owner chooses sites and checks in `config.yaml`, with no code change (inferred from the file header) | FR-12 |
| 2 | Reliability: visible failures | A run that finds a DOWN site, or a Telegram error, exits with code 1, so GitHub marks the run as failed (inferred) | FR-14, FR-18, NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Security: secrets stay secret | The Telegram token and chat ID come from GitHub secrets, and the token is never printed (inferred) | NFR-03, NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Performance efficiency: fast checks | Every request has a timeout, and slow responses are reported (inferred) | NFR-02, FR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Stakeholders

| Stakeholder | Expectation |
|-------------|-------------|
| Site owner | Runs the checks, edits `config.yaml`, reads the Telegram reports |
| Operators of the monitored websites | Not involved in the system. Their sites are only read. |
| Learners using the beginner guide | Follow [Instruction.md](../../Instruction.md) to build the same setup |

**Evidence:** `check_website.py`, `config.yaml`, `README.md`, `Instruction.md`
