# 6. Runtime view

Four scenarios: the daily run, a DOWN site, a dry run, and a Telegram failure. The participant names
are the [C4 names](../03-c4-model/README.md#names-used-on-every-page).

## Scenario 1: daily run, all sites up, report sent

The daily run starts at 03:00 UTC. The sites are checked one by one.

```mermaid
sequenceDiagram
    participant GH as GitHub Actions
    participant R as Daily Workflow
    participant S as Checker Script
    participant W as Monitored Websites
    participant T as Telegram Bot API
    GH->>R: start the job at 03:00 UTC
    R->>S: pip install, then run check_website.py
    S->>W: GET request with timeout
    W-->>S: status code and HTML
    S->>W: second TLS connection for the certificate
    W-->>S: certificate end date
    S->>S: build the report text
    S->>T: sendMessage for each chunk
    T-->>S: ok true
```

Notable points:

- The page request and the certificate check are two separate connections (`check_site`,
  `get_ssl_days_left`).
- The report is printed to standard output first, so it appears in the Actions log, and then sent
  (`main`).
- The exit code is 0 when no site is DOWN (`main`).

## Scenario 2: a site is down

```mermaid
sequenceDiagram
    participant R as Daily Workflow
    participant S as Checker Script
    participant W as Monitored Websites
    participant T as Telegram Bot API
    R->>S: run check_website.py
    S->>W: GET request
    W-->>S: HTTP 500, or no connection
    S->>S: mark site DOWN and add a problem line
    S->>T: sendMessage with the report
    T-->>S: ok true
    S-->>R: exit code 1
    R-->>R: run marked as failed
```

If `notify` is `only_on_problem`, the report is sent only when a problem exists. A DOWN site always
adds a problem, so the report is sent in this scenario.

## Scenario 3: local dry run

`python check_website.py --dry-run` runs the same checks and prints the report. It does not call
Telegram, and it still exits with code 1 when a site is down. The config file can be chosen with
`--config`, which defaults to the `config.yaml` next to the script.

## Scenario 4: Telegram cannot be reached or rejects a message

`send_telegram` prints the error type (or the Telegram error code and description) and returns
`False`. `main` then returns 1, so the run is marked as failed even when every site is up. Chunks
after the failed one are not sent (see [R3](11-risks-and-technical-debt.md)).

**Evidence:** `check_website.py` (`main`, `check_site`, `send_telegram`), `.github/workflows/daily-check.yml`
