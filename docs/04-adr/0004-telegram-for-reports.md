---
status: accepted
date: 2026-09-16
decision-makers: project maintainers
---

# Send reports through a Telegram bot

## Context and Problem Statement

The owner wants the daily report on a phone, and there is no server. The script runs on a GitHub
runner, which has no inbox of its own, so it must send the message over the network. Which
channel should carry the report?

## Decision Drivers

* The report must reach the owner's phone within seconds.
* The sender must work from a runner with no mailbox or server.
* The credentials must be a secret that the code never prints.

## Considered Options

* Telegram Bot API `sendMessage`
* Email over SMTP
* Slack or Discord webhook

## Decision Outcome

Chosen option: "Telegram Bot API `sendMessage`", because a bot token and a chat ID are enough for a
simple HTTPS request, and messages arrive on the owner's phone.

The token is read from `TELEGRAM_BOT_TOKEN` and the chat from `TELEGRAM_CHAT_ID`. Messages use
HTML parse mode, and long reports are split into chunks under 4000 characters.

### Consequences

* Good, because messages arrive on the phone within seconds.
* Good, because the bot token is a secret, and the code never prints it (see
  [arc42 section 8](../02-arc42/08-crosscutting-concepts.md)).
* Bad, because the bot must receive a message from the owner before it can send to that chat
  (see [Instruction.md](../../Instruction.md), section 3).
* Bad, because Telegram limits each message to 4096 characters.
* Bad, because a failed chunk stops the later chunks from being sent (see
  [R3](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`check_website.py` posts to the `sendMessage` method, with the token and chat ID from the
environment, and `TELEGRAM_LIMIT` is 4000. The workflow passes the two secrets to the step.

## Pros and Cons of the Options

### Email over SMTP

* Good, because it works with any mail account.
* Bad, because it needs SMTP settings and an app password (inferred).
* Neutral, because the repository does not say why it was not chosen (inferred). Email is used
  only by GitHub for failed runs.

### Slack or Discord webhook

* Good, because a webhook URL is simple, and the option suits teams.
* Bad, because it is not the owner's usual channel (inferred).
* Neutral, because the repository does not say why it was not chosen (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`check_website.py` (`send_telegram`, `split_message`), `.github/workflows/daily-check.yml`,
`Instruction.md`, first commit `4cd6462` (2026-09-16). The original reasoning was not recorded;
points marked (inferred) are reconstructed.
