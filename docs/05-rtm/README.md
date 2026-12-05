# Requirements Traceability Matrix

The requirements come from the [README.md](../../README.md) and the [Instruction.md](../../Instruction.md)
guide in the repository, and from the code where the documents are silent. The matrix was traced
against commit `27797a5` on 2026-12-06. Its rows were checked against the source in `check_website.py`,
`config.yaml`, `.github/workflows/daily-check.yml`, `requirements.txt` and `.gitignore`.
A requirement whose source is `Inferred from code` is done by the code, and no document asks for it.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Check whether each site is up. A site is DOWN if it cannot be reached or returns HTTP 400 or higher. | `README.md`, `Instruction.md` | [§5](../02-arc42/05-building-block-view.md), [C4 L3](../03-c4-model/03-component.md) | `check_website.py` | None (no automated test) | Implemented |
| FR-02 | Show the HTTP status code when the `status` check is on. | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `check_website.py` | None (no automated test) | Implemented |
| FR-03 | Show the response time, and warn when it is above `slow_response_ms`. | `README.md` | [§10 QS-03](../02-arc42/10-quality-requirements.md) | `check_website.py`, `config.yaml` | None (no automated test) | Implemented |
| FR-04 | Show the page `<title>` when the `title` check is on. | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `check_website.py` | None (no automated test) | Implemented |
| FR-05 | Show the meta description when the `description` check is on. | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `check_website.py` | None (no automated test) | Implemented |
| FR-06 | Show the text of CSS-selector elements, and warn when an element is not found or the selector is invalid. | `README.md`, `Instruction.md` | [§5](../02-arc42/05-building-block-view.md) | `check_website.py`, `config.yaml` | None (no automated test) | Implemented |
| FR-07 | Show the days left on the SSL certificate, and warn below `ssl_warning_days`. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#configuration), [§5](../02-arc42/05-building-block-view.md) | `check_website.py`, `config.yaml` | None (no automated test) | Implemented |
| FR-08 | Warn when the final URL does not use HTTPS. The check runs only when `ssl_expiry` is on. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `check_website.py` | None (no automated test) | Implemented |
| FR-09 | Send the report to a Telegram chat through the bot API. | `README.md` | [ADR-0004](../04-adr/0004-telegram-for-reports.md) | `check_website.py` | None (no automated test) | Implemented |
| FR-10 | Send a report only when there is a problem, when `notify` is `only_on_problem`. | `README.md`, `Instruction.md` | [§6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-yaml-config-file.md) | `check_website.py`, `config.yaml` | None (no automated test) | Implemented |
| FR-11 | Print the report and send nothing when run with `--dry-run`. | `README.md` | [§6 scenario 3](../02-arc42/06-runtime-view.md#scenario-3-local-dry-run) | `check_website.py` | None (no automated test) | Implemented |
| FR-12 | Let the user choose sites and checks in `config.yaml`, with several sites in one report. | `README.md` | [ADR-0005](../04-adr/0005-yaml-config-file.md) | `config.yaml`, `check_website.py` | None (no automated test) | Implemented |
| FR-13 | Run the checks every day at 03:00 UTC and on a manual trigger. | `README.md` | [ADR-0003](../04-adr/0003-github-actions-for-daily-runs.md) | `.github/workflows/daily-check.yml` | None (no automated test) | Implemented |
| FR-14 | Exit with code 1 when a site is down, so the run is marked as failed. | `README.md` | [§6 scenario 2](../02-arc42/06-runtime-view.md#scenario-2-a-site-is-down) | `check_website.py` | None (no automated test) | Implemented |
| FR-15 | Exit with code 1 on GitHub when the Telegram secrets are missing. | Inferred from code | [§7](../02-arc42/07-deployment-view.md#environment-variables) | `check_website.py` | None (no automated test) | Implemented |
| FR-16 | Show the report time in Bangladesh time (UTC+6). | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#internationalisation) | `check_website.py` | None (no automated test) | Implemented |
| FR-17 | Read the settings from a file chosen with `--config`, which defaults to the `config.yaml` next to the script. | Inferred from code | [§7](../02-arc42/07-deployment-view.md#configuration-file) | `check_website.py` | None (no automated test) | Implemented |
| FR-18 | Exit with code 1 when Telegram cannot be reached or rejects the report. | Inferred from code | [§6 scenario 4](../02-arc42/06-runtime-view.md#scenario-4-telegram-cannot-be-reached-or-rejects-a-message) | `check_website.py` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Keep each Telegram message under the 4096-character limit, by splitting between sites into chunks under 4000 characters. A single site block over 4000 characters is not split. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#output-escaping-and-limits), [§10 QS-05](../02-arc42/10-quality-requirements.md) | `check_website.py` | None (no automated test) | Partial |
| NFR-02 | Give each site request at most `timeout_seconds` (default 15) to connect or to send data, and stop the job after 5 minutes. | Inferred from code | [§10](../02-arc42/10-quality-requirements.md) | `check_website.py`, `.github/workflows/daily-check.yml` | None (no automated test) | Implemented |
| NFR-03 | Never print the Telegram token. Print only the error type when Telegram cannot be reached. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#secrets-and-authentication) | `check_website.py` | None (no automated test) | Implemented |
| NFR-04 | Give the workflow read-only repository permission. | Inferred from code | [§7](../02-arc42/07-deployment-view.md#run-on-github-actions) | `.github/workflows/daily-check.yml` | None (no automated test) | Implemented |
| NFR-05 | Keep secrets out of the repository, and ignore `.env` files. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#secrets-and-authentication) | `.gitignore`, `.github/workflows/daily-check.yml` | None (no automated test) | Implemented |
| NFR-06 | Escape all report text for Telegram's HTML parse mode, so a site title cannot change the message. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#output-escaping-and-limits) | `check_website.py` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 24 (18 FR, 6 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 23 / 1 / 0 / 0 / 0 |

No test files exist in the repository. The verification column says so for every row. Live behaviour
(a real Telegram send, a real schedule, a real site) is not tested here.

## Gaps

- **No automated tests:** none of the 24 requirements has a test. The first candidates are
  `shorten`, `split_message` and `build_message` ([R6](../02-arc42/11-risks-and-technical-debt.md)).
- **Partial:** NFR-01. A single site block longer than 4000 characters is sent unsplit.
- **Conditional:** FR-08 works only when `ssl_expiry` is on ([R2](../02-arc42/11-risks-and-technical-debt.md)).
- **No requirement yet:** config element validation ([R1](../02-arc42/11-risks-and-technical-debt.md)),
  a retry before a site is marked DOWN ([R11](../02-arc42/11-risks-and-technical-debt.md)), and the
  `.env.*` ignore rule ([R12](../02-arc42/11-risks-and-technical-debt.md)). Each is a gap in the code,
  not a requirement the docs ask for.
- **Documented feature not in the code:** none. The "What to learn next" items in
  [Instruction.md](../../Instruction.md) are ideas, not promised features. They include a failure
  notification step, artifacts, and a commit of the last result. The code has none of them.
