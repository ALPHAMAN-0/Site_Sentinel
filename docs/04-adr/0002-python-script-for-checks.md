---
status: accepted
date: 2026-09-16
decision-makers: project maintainers
---

# Use one Python script for the checks

## Context and Problem Statement

The checker must make HTTP requests, read HTML, open TLS connections, read YAML and call the
Telegram API. It runs on a fresh GitHub runner every day, and its owner is a beginner who must be
able to read the code. The program is about 245 lines. Which language and libraries should the
checks use?

## Decision Drivers

* The owner must be able to read and follow the code (the beginner guide is written for it).
* HTTP, HTML and YAML need well-known libraries, not hand-written parsers.

## Considered Options

* One Python 3 script with requests, BeautifulSoup and PyYAML
* Node.js with a package manager
* Shell script with curl and openssl

## Decision Outcome

Chosen option: "One Python 3 script with requests, BeautifulSoup and PyYAML", because the whole
program fits in one readable file, and standard libraries handle HTTP, HTML and YAML.

The checks live in `check_website.py`. The libraries are listed in `requirements.txt`: requests
for HTTP and Telegram, BeautifulSoup for HTML and PyYAML for the config file.

### Consequences

* Good, because the whole program is in one readable file.
* Good, because standard libraries handle HTTP, HTML and YAML.
* Bad, because Python and three packages must be installed on every run. The workflow caches
  pip downloads.
* Bad, because `requirements.txt` sets lower bounds only, so package versions can change over
  time (see [R7](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`requirements.txt` lists the three libraries, and `.github/workflows/daily-check.yml` sets up
Python 3.12 and runs `check_website.py`. A new check is added to `check_website.py`, not to a
second language or a second program, when the change is reviewed.

## Pros and Cons of the Options

### Node.js with a package manager

* Good, because it does the same job with a similar set of libraries.
* Neutral, because the repository does not say why it was not chosen (inferred).
* Bad, because it adds a second language for the owner to learn (inferred).

### Shell script with curl and openssl

* Good, because no Python packages are needed.
* Bad, because HTML parsing and CSS selectors are hard in shell (inferred).
* Bad, because Telegram JSON is harder to build safely (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`check_website.py`, `requirements.txt`, `.github/workflows/daily-check.yml`, first commit
`4cd6462` (2026-09-16). The original reasoning was not recorded; points marked (inferred) are
reconstructed.
