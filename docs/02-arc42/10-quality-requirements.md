# 10. Quality requirements

The quality tree and the scenarios that the code implements. The numbers come from the code and
from `config.yaml`. The repository states no other measured targets.

## Quality tree

```mermaid
flowchart LR
    Q["Quality"] --> U["Usability"]
    Q --> R["Reliability"]
    Q --> P["Performance efficiency"]
    Q --> S["Security"]
    U --> U1["Checks changed in config.yaml only, FR-12"]
    R --> R1["QS-01 Down site fails the run, FR-14"]
    R --> R2["QS-06 Missing secrets fail on GitHub, FR-15"]
    R --> R3["QS-02 Request timeout, NFR-02"]
    P --> P1["QS-03 Slow response warning, FR-03"]
    P --> P2["QS-05 Long report is split, NFR-01"]
    S --> S1["Secrets come from GitHub secrets, NFR-05"]
    S --> S2["Token is never printed, NFR-03"]
    S --> S3["Workflow has read-only contents permission, NFR-04"]
```

## Quality scenarios

Each scenario reads: source, stimulus, response. The measure is a real limit from the code or
`config.yaml` where one exists.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Reliability | A site returns HTTP 500 during the daily run. The report shows the site as DOWN, and the run exits with code 1. | Any status of 400 or higher counts as DOWN (code) | FR-01, FR-14 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-02 | Performance efficiency | A site does not answer within the timeout. The request fails and the site is reported as not reachable. | `timeout_seconds`: 15 s by default (`config.yaml`) | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-03 | Performance efficiency | A page answers in 3500 ms. The report shows a slow response warning. | `slow_response_ms`: 3000 ms by default | FR-03 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-04 | Reliability | A certificate has 13 days left. The report shows a warning. | `ssl_warning_days`: 14 days by default | FR-07 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-05 | Performance efficiency | The report is longer than 4000 characters. It is sent as two or more messages, split between sites. | `TELEGRAM_LIMIT`: 4000 characters (Telegram limit: 4096) | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-06 | Reliability | The Telegram secrets are missing on GitHub. The run prints a hint and exits with code 1. | Not a number: the check is `GITHUB_ACTIONS` set to `true` | FR-15 ([RTM](../05-rtm/README.md#functional-requirements)) |

**Verification:** none of the scenarios has an automated test. See the
[RTM](../05-rtm/README.md#coverage-summary).

**Evidence:** `check_website.py`, `config.yaml`, `.github/workflows/daily-check.yml`
