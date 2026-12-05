# 11. Risks and technical debt

| # | Risk or debt seen in the code or docs | Effect | Suggested mitigation |
|---|---------------------------------------|--------|----------------------|
| R1 | A config element without `label` or `selector` raises `KeyError` in `check_site` (the `element["label"]` and `element["selector"]` lookups). The run stops before the report is sent. | Silent loss of the daily report | Validate each element in `load_config` and report a clear error |
| R2 | The `ssl_expiry` check also controls the "not using HTTPS" warning. With `ssl_expiry: false`, an HTTP-only site shows no warning. | A site without HTTPS goes unnoticed | Move the HTTPS warning out of the `ssl_expiry` block |
| R3 | Telegram chunks are sent in order. If one chunk fails, the rest are not sent. | Partial report | Retry failed chunks, or send a short notice when a chunk fails |
| R4 | Scheduled runs can stop. [Instruction.md](../../Instruction.md) says GitHub disables schedules in public repositories after 60 days with no commits. This is stated in the guide and not verified here. | No daily reports | Run the workflow by hand, or add a periodic commit or keep-alive job |
| R5 | Some sites block GitHub runner IP addresses, so they can look DOWN when they are up (stated in [Instruction.md](../../Instruction.md)). | False DOWN alerts | Check the site from another network, or use a different URL |
| R6 | There are no automated tests. | Changes can break checks without notice | Add unit tests for `shorten`, `split_message`, and `build_message` |
| R7 | `requirements.txt` sets lower bounds only and there is no lock file. | Different package versions over time | Add a lock file, or pin exact versions |
| R8 | `response_time` uses requests' `elapsed` value (inferred: time until the response headers are read, not the full page download). | Response time may be lower than the full download time | Document the measure, or time the full download |
| R9 | The Telegram token is in the request URL. | If an exception message is ever printed, the token could leak | Keep the current rule: print only the error type |
| R10 | The default `config.yaml` points to a GitHub profile page, not to a site. The file says to replace it. | Low: the default may be mistaken for a real site | Replace the default with a placeholder domain |
