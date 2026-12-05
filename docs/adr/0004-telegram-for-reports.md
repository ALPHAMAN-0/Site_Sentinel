# ADR-0004: Send reports through a Telegram bot

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The owner wants the report on a phone, without a server. The script must send messages from a GitHub runner, which has no inbox of its own. The Telegram Bot API accepts a token and a chat ID in a simple HTTPS request.

## Decision
We send the report with the Telegram Bot API `sendMessage` method, using the token in `TELEGRAM_BOT_TOKEN` and the chat in `TELEGRAM_CHAT_ID`. Messages use HTML parse mode, and long reports are split under 4000 characters.

## Alternatives Considered
### Alternative 1: Email over SMTP
- **Pros**: Works with any mail account.
- **Cons**: Needs SMTP settings and an app password. (inferred)
- **Why not**: The repository does not say. (inferred) Email is used only by GitHub for failed runs.

### Alternative 2: Slack or Discord webhook
- **Pros**: Simple webhook URL. Good for teams.
- **Cons**: Not the user's usual channel. (inferred)
- **Why not**: The repository does not say. (inferred)

## Consequences
### Positive
- Messages arrive on the phone within seconds.
- The bot token is a secret, and the code never prints it.

### Negative
- The bot must receive a first message from the user before it can send. ([Instruction.md](../../Instruction.md))
- Telegram limits each message to 4096 characters.

### Risks
- A failed chunk stops later chunks from being sent (see [R3](../architecture/11-risks-and-technical-debt.md)).
