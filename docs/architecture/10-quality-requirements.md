# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Q["Quality"] --> R["Reliability"]
    Q --> U["Usability"]
    Q --> S["Security"]
    R --> R1["Down sites are reported and fail the run"]
    R --> R2["Requests have timeouts"]
    U --> U1["Checks changed in config.yaml only"]
    S --> S1["Secrets come from GitHub secrets"]
    S --> S2["Workflow has read-only contents permission"]
```

## Quality scenarios

No measured targets are documented in the repository. The scenarios below are the behaviour the code implements, with the default settings.

| ID | Scenario | Expected result | Verification |
|----|----------|-----------------|--------------|
| QS-01 | A site returns HTTP 500 during the daily run | The report shows the site as DOWN, and the run exits with code 1 | None (no automated test) |
| QS-02 | A site takes longer than 15 seconds to answer | The request times out and the site is reported as not reachable | None (no automated test) |
| QS-03 | A page answers in 3500 ms | The report shows a slow response warning (limit 3000 ms) | None (no automated test) |
| QS-04 | A certificate has 13 days left | The report shows a warning (limit 14 days) | None (no automated test) |
| QS-05 | The report is longer than 4000 characters | It is sent as two or more messages, split between sites | None (no automated test) |
| QS-06 | The Telegram secrets are missing on GitHub | The run prints a hint and exits with code 1 | None (no automated test) |
