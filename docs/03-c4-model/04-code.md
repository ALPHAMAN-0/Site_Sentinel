# C4 Level 4: Code, Site Sentinel

Not applicable: the project has no ORM models, database schema or domain classes. Its only data
is a dictionary per site, built in `check_site` (keys `name`, `url`, `up`, `details`, `problems`),
and the settings read from `config.yaml`. The [Level 3 page](03-component.md) shows the functions
that handle them.

**Evidence:** `check_website.py` (`check_site`), `config.yaml`
