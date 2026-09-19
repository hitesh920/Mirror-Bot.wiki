# Operations and Troubleshooting

Use persistent, sanitized logs to diagnose startup, networking, resolver, transfer, and cleanup failures.

Persistent application logs are written to:

```text
data/logs/bot.log
```

Application log behavior:

- UTC ISO timestamps.
- Structured task and failure fields.
- Approximately 5.24 MB per log file.
- Approximately 52.4 MB total retained application logs.
- Up to 20 rotated files.
- Seven-day retention.
- Reduced noise from dependencies.
- Redaction of common tokens, credentials, authorization headers, magnets,
  signed query parameters, and temporary-page tokens.

`/logs` exports the latest 2,000 sanitized lines.

Useful commands:

```bash
docker compose logs --tail=200 bot
docker compose logs -f bot
tail -n 200 data/logs/bot.log
grep 'event=task.failed' data/logs/bot.log
grep 'task=<short-id>' data/logs/bot.log
```

Redaction is a safety layer, not permission to publish logs without review.

## Common failures

If the container exits immediately:

- Inspect `docker compose logs bot`.
- Check required Telegram variables.
- Validate `.env` syntax with `docker compose config`.
- Confirm mounted paths are directories.

If the bot does not answer:

- Verify `OWNER_ID`.
- Verify Telegram token and API credentials.
- Check outbound network access.

If a temporary selector URL fails:

- Confirm there is an active torrent selection.
- Check public TCP `8001`.
- Check `PUBLIC_BASE_URL`.
- Check cloud, host, and Docker firewall layers separately.

If a transfer fails:

- Search the log for its short task ID.
- Check `failure_category`.
- Check free disk space and filesystem permissions.
- Confirm the source URL has not expired.
- Check whether the external resolver has changed.

If abandoned data remains after a crash:

- Restart once to allow startup recovery.
- Stop the container before any manual cleanup.
- Never delete `data/downloads` while the bot is active.
