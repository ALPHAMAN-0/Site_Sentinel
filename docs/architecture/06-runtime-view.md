# 6. Runtime view

## Scenario 1: daily run, all sites up, report sent

```mermaid
sequenceDiagram
    participant GH as GitHub scheduler
    participant R as Runner
    participant S as check_website.py
    participant W as Monitored website
    participant T as Telegram Bot API
    GH->>R: start job at 03:00 UTC
    R->>S: pip install, then run script
    S->>W: GET request with timeout
    W-->>S: status code and HTML
    S->>W: TLS connection for certificate
    W-->>S: certificate end date
    S->>S: build report text
    S->>T: sendMessage for each chunk
    T-->>S: ok true
```

## Scenario 2: a site is down

```mermaid
sequenceDiagram
    participant R as Runner
    participant S as check_website.py
    participant W as Monitored website
    participant T as Telegram Bot API
    R->>S: run script
    S->>W: GET request
    W-->>S: HTTP 500 or no connection
    S->>S: mark site DOWN and add a problem line
    S->>T: sendMessage with the report
    T-->>S: ok true
    S-->>R: exit code 1
    R-->>R: run marked as failed
```

If `notify` is `only_on_problem`, the report is sent only when a problem exists. A DOWN site always counts as a problem, so the report is sent in this scenario.

## Scenario 3: local dry run

`python check_website.py --dry-run` runs the same checks and prints the report. It does not call Telegram, and it still exits with code 1 when a site is down.
