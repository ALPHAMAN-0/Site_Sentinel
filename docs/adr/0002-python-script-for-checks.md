# ADR-0002: Use one Python script for the checks

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The checker needs to make HTTP requests, read HTML, open TLS connections, read YAML, and call the Telegram API. It runs on a fresh GitHub runner every day, and the user is a beginner who must read the code. The program is about 245 lines.

## Decision
We write the checks in one Python 3 file, `check_website.py`, and use the libraries listed in `requirements.txt`: requests for HTTP and Telegram, BeautifulSoup for HTML, and PyYAML for the config.

## Alternatives Considered
### Alternative 1: Node.js with a package manager
- **Pros**: Same job, and a similar set of libraries.
- **Cons**: A second language for the user to learn. (inferred)
- **Why not**: The repository does not say. (inferred) The beginner guide is written for Python 3 only.

### Alternative 2: Shell script with curl and openssl
- **Pros**: No Python packages to install.
- **Cons**: HTML parsing and CSS selectors are hard in shell. Telegram JSON is harder to build safely. (inferred)
- **Why not**: The repository does not say. (inferred)

## Consequences
### Positive
- The whole program is in one readable file.
- Standard libraries handle HTTP, HTML and YAML.

### Negative
- Python and three packages must be installed on every run. The workflow caches pip downloads.

### Risks
- `requirements.txt` has lower bounds only, so package versions can change over time.
