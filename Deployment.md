# Deployment

Use these procedures for first deployment, routine updates, restarts, shutdown, and rollback.

## First deployment

```bash
git clone https://github.com/hitesh920/Mirror-Bot.git
cd Mirror-Bot

cp .env.example .env
mkdir -p data/downloads data/logs
chmod 600 .env

docker compose config
docker compose up -d --build
docker compose ps
docker compose logs --tail=100 bot
```

Expected startup evidence includes:

- Container `mirror-bot` is running.
- Logs contain `BOT STARTED`.
- Logs contain `Starting Telegram UI`.
- The dump channel is confirmed reachable when configured.
- The configured owner receives a response to `/help`.
- Other Telegram users cannot control the bot.

## Routine update

Do not recreate the container during an important transfer.

```bash
git status --short
git pull --ff-only origin master
docker compose build --pull bot
docker compose up -d --no-deps --force-recreate bot
docker compose ps
docker compose logs --tail=100 bot
```

After deployment, verify:

- The VPS commit matches `origin/master`.
- The container restart count is stable.
- Both `python -m mirrorbot` and `qbittorrent-nox` are running.
- Telegram startup succeeds.
- Port `8001` remains the only published application port.

## Restart without rebuilding

```bash
docker compose restart bot
docker compose logs --tail=100 bot
```

## Stop

```bash
docker compose down
```

Compose allows 40 seconds for graceful shutdown and uses
`restart: unless-stopped`.

## Rollback

Before a production update, record the current commit:

```bash
git rev-parse HEAD
```

To roll back:

```bash
git switch --detach <known-good-commit>
docker compose up -d --build --force-recreate bot
docker compose logs --tail=100 bot
```

Return to normal tracking after the problem is resolved:

```bash
git switch master
git pull --ff-only origin master
```
