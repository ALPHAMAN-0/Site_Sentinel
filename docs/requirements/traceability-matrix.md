# Requirements traceability matrix

## 1. Sources and legend

Requirements come from the [README.md](../../README.md) and the [Instruction.md](../../Instruction.md) guide in the repository, and from the code where the docs are silent. Source `Inferred from code` means the code does it and no document asks for it.

Status legend:

- **Implemented**: the code does it, shown by static reading.
- **Partial**: the code does part of it.
- **Not implemented**: the docs describe it, but the code does not do it.
- **Unverified**: cannot be tested from static reading.

## 2. Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Check whether each site is up. A site is DOWN if it cannot be reached or returns HTTP 400 or higher. | README.md, Instruction.md | [§5](../architecture/05-building-block-view.md) | `check_website.py` | None (no automated test) | Implemented |
| FR-02 | Show the HTTP status code when the `status` check is on. | README.md | [§5](../architecture/05-building-block-view.md) | `check_website.py` | None (no automated test) | Implemented |
| FR-03 | Show the response time, and warn when it is above `slow_response_ms`. | README.md | [§10](../architecture/10-quality-requirements.md) | `check_website.py`, `config.yaml` | None (no automated test) | Implemented |
| FR-04 | Show the page `<title>` when the `title` check is on. | README.md | [§5](../architecture/05-building-block-view.md) | `check_website.py` | None (no automated test) | Implemented |
| FR-05 | Show the meta description when the `description` check is on. | README.md | [§5](../architecture/05-building-block-view.md) | `check_website.py` | None (no automated test) | Implemented |
| FR-06 | Show the text of CSS-selector elements, and warn when an element is not found or the selector is invalid. | README.md, Instruction.md | [§5](../architecture/05-building-block-view.md) | `check_website.py`, `config.yaml` | None (no automated test) | Implemented |
| FR-07 | Show the days left on the SSL certificate, and warn below `ssl_warning_days`. | README.md | [§8](../architecture/08-crosscutting-concepts.md) | `check_website.py`, `config.yaml` | None (no automated test) | Implemented |
| FR-08 | Warn when the final URL does not use HTTPS. | Inferred from code | [§11](../architecture/11-risks-and-technical-debt.md) | `check_website.py` | None (no automated test) | Implemented |
| FR-09 | Send the report to a Telegram chat through the bot API. | README.md | [ADR-0004](../adr/0004-telegram-for-reports.md) | `check_website.py` | None (no automated test) | Implemented |
| FR-10 | Send a report only when there is a problem, when `notify` is `only_on_problem`. | README.md, Instruction.md | [ADR-0005](../adr/0005-yaml-config-file.md) | `check_website.py`, `config.yaml` | None (no automated test) | Implemented |
| FR-11 | Print the report and send nothing when run with `--dry-run`. | README.md | [§6](../architecture/06-runtime-view.md) | `check_website.py` | None (no automated test) | Implemented |
| FR-12 | Let the user choose sites and checks in `config.yaml`, with several sites in one report. | README.md | [ADR-0005](../adr/0005-yaml-config-file.md) | `config.yaml`, `check_website.py` | None (no automated test) | Implemented |
| FR-13 | Run the checks every day at 03:00 UTC and on a manual trigger. | README.md | [ADR-0003](../adr/0003-github-actions-for-daily-runs.md) | `.github/workflows/daily-check.yml` | None (no automated test) | Implemented |
| FR-14 | Exit with code 1 when a site is down, so the run is marked as failed. | README.md | [§6](../architecture/06-runtime-view.md) | `check_website.py` | None (no automated test) | Implemented |
| FR-15 | Exit with code 1 on GitHub when the Telegram secrets are missing. | Inferred from code | [§6](../architecture/06-runtime-view.md) | `check_website.py` | None (no automated test) | Implemented |
| NFR-01 | Keep each Telegram message under the 4096-character limit, using a 4000-character split. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `check_website.py` | None (no automated test) | Implemented |
| NFR-02 | Stop waiting on a slow site after `timeout_seconds` (default 15), and stop the job after 5 minutes. | Inferred from code | [§10](../architecture/10-quality-requirements.md) | `check_website.py`, `.github/workflows/daily-check.yml` | None (no automated test) | Implemented |
| NFR-03 | Never print the Telegram token. Print only the error type when Telegram cannot be reached. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `check_website.py` | None (no automated test) | Implemented |
| NFR-04 | Give the workflow read-only repository permission. | Inferred from code | [§7](../architecture/07-deployment-view.md) | `.github/workflows/daily-check.yml` | None (no automated test) | Implemented |
| NFR-05 | Keep secrets out of the repository, and ignore .env files. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `.gitignore`, `.github/workflows/daily-check.yml` | None (no automated test) | Implemented |

## 3. Coverage summary

- Requirements: 15 functional (FR) and 5 non-functional (NFR), 20 in total.
- With automated tests: 0.
- Partial: 0.
- Not implemented: 0.
- Unverified: 0. Live behaviour (a real Telegram send, a real schedule) is not tested here.

## 4. Gaps

- **No automated tests.** None of the 20 requirements has a test. Tests for `shorten`, `split_message`, and `build_message` are the first candidates.
- **Documented feature not in the code:** none. The "What to learn next" items in [Instruction.md](../../Instruction.md) are ideas, not promised features. They include a failure notification step, artifacts, and a commit of the last result. The code has none of them.
- **Config validation.** Element entries are not validated (see [R1](../architecture/11-risks-and-technical-debt.md)). No requirement covers this yet.
