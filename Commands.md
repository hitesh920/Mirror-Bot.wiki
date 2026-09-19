# Commands

Command syntax, processing options, batch behavior, and the BotFather command menu.

Every command is restricted to `OWNER_ID`.

| Command | Purpose |
| --- | --- |
| `/add <link>` | Add a URL, magnet, or torrent link |
| Reply with `/add` | Add a replied Telegram file, `.torrent`, or supported link |
| Reply with `/add -b [count]` | Collect a batch from the replied message and optional following message IDs |
| `/status` | Show active tasks, phases, progress, speed, and ETA |
| `/cancel <task-id>` | Cancel one task |
| `/cancelall` | Cancel all active tasks |
| `/search <name>` | Search current R2 uploads by name |
| `/search *` | List all current R2 uploads, newest first |
| `/delete <key-or-link>` | Delete one R2 file or folder after confirmation |
| `/delete all` | Delete all objects managed under `R2_PREFIX` after confirmation |
| `/r2stats` | Show R2 objects, storage use, operations, and available billing data |
| `/stats` | Show uptime, CPU, memory, disk, and task totals |
| `/speedtest` | Measure the server's network speed |
| `/logs` | Send the latest sanitized application logs |
| `/restart` | Gracefully restart the bot service |
| `/ping` | Measure Telegram response latency |
| `/start` | Confirm the bot is online |
| `/help` | Open the built-in command guide |

<details>
<summary><strong>BotFather command menu</strong></summary>

Paste this list into BotFather's `/setcommands` flow:

```text
add - Add a link, torrent, or replied Telegram file
status - Show active transfer progress
cancel - Cancel one task by ID
cancelall - Cancel every active task
search - Search current Cloudflare R2 uploads
delete - Delete Cloudflare R2 uploads
r2stats - Show Cloudflare R2 usage
stats - Show bot and server statistics
speedtest - Test server network speed
logs - Send recent sanitized logs
restart - Gracefully restart Mirror-Bot
ping - Measure Telegram response latency
help - Show the command guide
```

</details>

## `/add` options

```text
/add <link> [-z | -zp <password> | -e | -ep <password> | -n <name>]
```

| Option | Result |
| --- | --- |
| `-z` | Create a ZIP archive |
| `-zp <password>` | Create a password-protected ZIP archive |
| `-e` | Extract a supported archive |
| `-ep <password>` | Extract a password-protected archive |
| `-n <name>` | Set a custom task/output name |

## Batch mode

Reply to a message containing links:

```text
/add -b
/add -b 3
/add -b 3 -n release-bundle
```

`-b 3` checks the replied message and the next two exact Telegram message IDs.
Batch mode requires at least two and accepts at most 20 unique supported direct
links. It skips duplicates, malformed links, Telegram sources, magnets,
torrents, and yt-dlp sources. You can upload successful results separately or
combine them into one uncompressed ZIP. In batch mode, `-n` names that ZIP;
other archive flags cannot be combined with `-b`.
