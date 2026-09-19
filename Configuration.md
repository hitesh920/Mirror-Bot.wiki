# Configuration

Environment settings for Telegram, Cloudflare R2, runtime behavior, and transfer safeguards.

Start from [`.env.example`](https://github.com/hitesh920/Mirror-Bot/blob/master/.env.example). Blank optional values disable their
related feature.

## Telegram — required

| Variable | Description |
| --- | --- |
| `BOT_TOKEN` | Token created by BotFather |
| `OWNER_ID` | Numeric ID of the only account allowed to control the bot |
| `TELEGRAM_API_ID` | Application ID from my.telegram.org |
| `TELEGRAM_API_HASH` | Application hash from my.telegram.org |

## Telegram — optional

| Variable | Default | Description |
| --- | --- | --- |
| `TELEGRAM_DUMP_CHAT_ID` | empty | Channel ID such as `-1001234567890`, or `@username`, used for Telegram uploads |

The bot must be able to post in the configured dump chat. If it is unavailable,
delivery falls back to the requesting private chat when possible.

## Cloudflare R2

All four R2 credential variables are required to enable R2 delivery.

| Variable | Default | Description |
| --- | --- | --- |
| `R2_ENDPOINT_URL` | empty | Account-specific S3 endpoint |
| `R2_BUCKET` | `mirror-bot` | Private destination bucket |
| `R2_ACCESS_KEY_ID` | empty | Bucket-scoped S3 access key |
| `R2_SECRET_ACCESS_KEY` | empty | Bucket-scoped S3 secret |
| `R2_PREFIX` | `uploads/` | Prefix owned and managed by the bot |
| `R2_AUTO_DELETE_SECONDS` | `172800` | Object retention in seconds; `0` disables automatic deletion |
| `CLOUDFLARE_ACCOUNT_ID` | empty | Enables account data in `/r2stats` |
| `CLOUDFLARE_API_TOKEN` | empty | Read-only Billing and Account Analytics token for `/r2stats` |

Use a private bucket and an R2 token limited to **Object Read & Write** for that
bucket. Keep the optional Cloudflare API token read-only.

## Runtime

| Variable | Default | Description |
| --- | --- | --- |
| `TASK_LIMIT` | `10` | Maximum number of concurrently executing tasks |
| `STATUS_UPDATE_INTERVAL` | `10` | Seconds between Telegram status refreshes |
| `TORRENT_SELECTION_PORT` | `8001` | Port used by temporary torrent-selection pages |
| `TORRENT_SELECTION_TIMEOUT` | `300` | Selection-page lifetime in seconds |
| `PUBLIC_BASE_URL` | auto-detected | Optional public URL override for temporary pages |
| `TZ` | `Asia/Kolkata` | Container timezone |

## Advanced safety and timeouts

These variables are optional; the built-in defaults are shown.

| Variable | Default | Description |
| --- | --- | --- |
| `LOG_FILE` | `logs/bot.log` | Application log path inside the container |
| `DISK_MIN_RESERVE_BYTES` | `5368709120` | Minimum free disk space to preserve |
| `DISK_RESERVE_RATIO` | `0.05` | Minimum free fraction to preserve; the larger reserve wins |
| `STALL_TIMEOUT_SECONDS` | `600` | Maximum time without transfer progress |
| `R2_STALL_TIMEOUT_SECONDS` | `1800` | Longer no-progress allowance for R2 uploads |
| `GUARD_CHECK_INTERVAL_SECONDS` | `5` | Disk/stall watchdog interval |
| `TORRENT_METADATA_TIMEOUT` | `300` | Maximum torrent metadata wait |
| `TORRENT_ADD_TIMEOUT` | `60` | Maximum wait for qBittorrent registration |

Invalid numeric values, ports, or retention settings stop startup with a clear
configuration error instead of silently using unsafe values.
