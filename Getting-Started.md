# Getting Started

Install Mirror-Bot with Docker and complete a first private transfer.

## Quick start

### 1. Prepare the server

You need:

- A Linux server with Docker Engine and the Docker Compose plugin
- A Telegram bot token from [BotFather](https://t.me/BotFather)
- A Telegram API ID and API hash from
  [my.telegram.org](https://my.telegram.org/)
- Your numeric Telegram user ID
- Enough free disk space for downloads and temporary processing
- Optionally, a private Cloudflare R2 bucket

The image already contains Python 3.12, qBittorrent, FFmpeg, 7-Zip, UnRAR,
Deno, and the application. You do not need to install them on the host.

### 2. Clone and configure

```bash
git clone https://github.com/hitesh920/Mirror-Bot.git
cd Mirror-Bot

cp .env.example .env
mkdir -p data/downloads data/logs
chmod 600 .env
```

Open `.env` and set the four required values:

```dotenv
BOT_TOKEN=123456789:replace_with_your_bot_token
OWNER_ID=123456789
TELEGRAM_API_ID=123456
TELEGRAM_API_HASH=replace_with_your_api_hash
```

> [!WARNING]
> Never commit or share `.env`. If a credential is exposed, rotate it before
> continuing.

### 3. Start Mirror-Bot

```bash
docker compose config
docker compose up -d --build
docker compose ps
docker compose logs --tail=100 bot
```

The bot is ready when the logs include `BOT STARTED` and
`Starting Telegram UI`. Send `/start` or `/help` from the Telegram account whose
ID is configured as `OWNER_ID`.

## Your first transfer

Send a direct link:

```text
/add https://example.com/file.zip
```

Or reply to a Telegram file, link, or `.torrent` attachment:

```text
/add
```

Mirror-Bot detects the source, asks for any source-specific choices, and then
shows the available destinations. Processing options can be added directly to
the command:

```text
/add https://example.com/files -z
/add https://example.com/archive.zip -e
/add https://example.com/archive.zip -ep secret
/add https://example.com/video -n vacation-video
```

For yt-dlp sources, choose video/audio and quality before the destination. For
torrents, the bot provides a temporary selection page so you can choose files
before downloading.
