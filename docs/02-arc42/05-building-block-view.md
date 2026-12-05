# 5. Building block view

The building blocks are the functions in one Python file, the workflow and the config file.

## Level 1: the whole system

The whole-system view is the [C4 Level 2 page](../03-c4-model/02-container.md). Three containers
make up the system: the Daily Workflow, the Checker Script and the Configuration File.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Daily Workflow | Starts the job on a schedule or by hand, passes the secrets | `.github/workflows/daily-check.yml` |
| Checker Script | Runs the checks, builds the report, sends it, sets the exit code | `check_website.py` |
| Configuration File | Lists the sites, the on or off checks and the limits | `config.yaml` |
| Dependencies | Third-party libraries | `requirements.txt` |

## Level 2: inside the Checker Script

The functions in the Checker Script are the [C4 Level 3 components](../03-c4-model/03-component.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| `main` (Entry Point) | Reads the arguments, runs the steps, prints the report, sends it, sets the exit code | `check_website.py` |
| `load_config` (Config Loader) | Reads `config.yaml` | `check_website.py` |
| `check_site` (Site Checker) | Runs the enabled checks for one site and collects details and problems | `check_website.py` |
| `get_ssl_days_left` (Certificate Reader) | Opens a TLS connection and returns the days left on the certificate | `check_website.py` |
| `shorten` | Collapses whitespace and cuts text to 200 characters | `check_website.py` |
| `build_message` (Report Builder) | Writes the HTML report text, one block per site | `check_website.py` |
| `send_telegram` (Telegram Sender) | Posts each report chunk to the Telegram Bot API | `check_website.py` |
| `split_message` | Splits the report between sites into chunks under 4000 characters | `check_website.py` |

## Important interfaces

- **Config file to script:** the YAML keys listed in [§2](02-architecture-constraints.md#conventions).
- **Script to Telegram:** `sendMessage` with `chat_id`, `text`, `parse_mode` set to `HTML`, and
  `link_preview_options` disabled.
- **Workflow to script:** the step `env` passes `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`.

**Evidence:** `check_website.py`, `config.yaml`, `requirements.txt`, `.github/workflows/daily-check.yml`
