# Architecture

This page describes the runtime lifecycle, design constraints, source engines, processing safeguards, and code layout.

## System overview

Mirror-Bot accepts a transfer request through Telegram, downloads the source
into an isolated workspace, optionally processes it, delivers the result, and
then removes local temporary data.

The application supports:

- Direct HTTP and HTTPS downloads.
- Reply-based direct-link batches with separate-task and aggregate-ZIP modes.
- Magnet links and `.torrent` files.
- Selective torrent downloads through a temporary browser page.
- Replied Telegram documents, videos, audio, photos, and animations.
- yt-dlp-compatible video and audio sources.
- File-host and redirect resolvers.
- ZIP creation and archive extraction.
- Password-protected ZIP creation and extraction.
- Telegram and Cloudflare R2 delivery.

The production service runs in one Docker container named `mirror-bot`.

That container includes:

- Python 3.12.
- The asynchronous Mirror-Bot application.
- `qbittorrent-nox`.
- FFmpeg and ffprobe.
- 7-Zip and UnRAR.
- Deno for yt-dlp-compatible extractors that require it.

`start.sh` supervises both the Python application and qBittorrent. If either
process exits unexpectedly, the container exits and Docker applies the
configured restart policy.

## Design priorities

The codebase is built around a few operational rules.

### Owner-only control

Telegram commands are restricted to `OWNER_ID`. Callback actions also verify
the requesting user before changing task state.

### Temporary local storage

Each task receives a UUID and a dedicated directory:

```text
/app/downloads/<task-id>/
```

The directory is deleted after completion, cancellation, or failure. Startup
recovery removes abandoned workspaces left by an unclean container stop.

### Explicit task state

A task moves through these named phases as applicable:

- `queued`
- `fetching metadata`
- `selecting`
- `downloading`
- `preparing`
- `scanning`
- `extracting`
- `archiving`
- `splitting`
- `uploading`
- `complete`
- `cancelled`
- `error`

Terminal tasks cannot be moved back into a non-terminal phase. The in-memory
registry retains at most 200 completed, cancelled, or failed task records.

### Bounded concurrency

`TASK_LIMIT` controls how many tasks may execute concurrently. Accepted tasks
wait for a semaphore slot when the limit is reached.

### Defensive cleanup

The shutdown path:

- Stops accepting new work.
- Requests cancellation for active tasks.
- Closes torrent selection pages.
- Waits for task cleanup.
- Removes qBittorrent state where necessary.
- Closes background services.
- Stops qBittorrent only after the bot has finished cleanup.

Cleanup failures are logged without preventing the remaining shutdown steps.

## Code organization

The source tree is divided by responsibility.

### `mirrorbot/context.py` and `mirrorbot/app.py`

`context.py` creates the shared runtime objects exactly once. `app.py` loads the
command handlers, starts the Telegram client, validates the dump channel, and
coordinates graceful shutdown.

### `mirrorbot/commands/`

Contains thin Telegram handlers:

- `add.py` parses `/add` requests and destination choices.
- `common.py` handles health, status, cancellation, logs, speed tests, and
  restart.
- `r2.py` handles R2 statistics, search, and confirmed deletion.

Business logic should remain outside command handlers.

### `mirrorbot/core/`

Contains:

- Environment configuration and validation.
- Task, source, destination, and phase models.
- `/add` option parsing.
- Source detection.
- Shared errors.
- Decimal size formatting.
- Structured, redacted logging.

### `mirrorbot/downloaders/`

Implements:

- Direct and collection downloads.
- Telegram file downloads.
- qBittorrent integration.
- Torrent metadata and file selection.
- yt-dlp video and audio downloads.
- Child-process monitoring and termination.

### `mirrorbot/resolvers/`

Resolves supported file hosts and redirect services before the download engine
starts. Resolver logging records the resolver and destination host without
writing full signed URLs into logs.

### `mirrorbot/services/`

Owns the reusable application logic:

- Task execution and lifecycle management.
- ZIP creation and extraction.
- File and path safety checks.
- Disk and stall protection.
- Telegram and R2 delivery.
- R2 usage analytics and retention.
- Media probing and thumbnail creation.
- Temporary public URL discovery.
- Startup recovery and restart state.
- Background task and runtime coordination.

### `mirrorbot/telegram/`

Contains user-facing messages, inline keyboards, expiring callback state, and
live status rendering.

### `scripts/`

`run_qbittorrent.py` starts qBittorrent with an isolated profile, captures its
temporary Web UI password, and keeps qBittorrent logs bounded.

## Source handling

### Direct links

Direct downloads use `aiohttp`, bounded retry behavior, redirect support,
source-specific headers and cookies, filename sanitization, and streamed writes
to disk.

Resolved collections download up to three files concurrently while preserving
their relative folder structure. Duplicate target names are made unique.

### Batch links

`/add -b` extracts supported direct links from the replied message. A numeric
count fetches that exact consecutive message-ID range without searching past
missing messages. Collection preserves first-seen order, removes duplicates,
requires at least two valid links, and caps a batch at 20 links.

Separate mode creates ordinary independent tasks that share one selected
destination and use the global task queue. ZIP mode creates one visible parent
task, resolves and downloads up to three links concurrently in isolated child
workspaces, keeps successful results when another link fails, and creates a
store-only ZIP. Normal files are placed at the archive root with collision-safe
names; resolved collection folders keep their internal structure. Cancellation
stops child operations and removes their partial workspaces.

### File-host resolvers

The resolver layer currently includes support for services such as:

- MediaFire
- GoFile
- PixelDrain
- WeTransfer
- OneDrive
- 1fichier
- DoodStream
- Linkbox
- KrakenFiles
- Send.cm
- StreamTape
- pCloud
- Solidfiles
- Upload.ee
- Racaty
- Compatible redirect and shortener services

Resolvers are external-service integrations and can break when a provider
changes its website or API. Failures should be reported as resolver errors
rather than leaking low-level response details to users.

### Torrents

qBittorrent runs on `localhost:8080` inside the container. Its Web UI/API port
must never be published publicly.

Torrent handling:

- Adds the magnet or `.torrent`.
- Waits for metadata.
- Stops the torrent before selection.
- Opens a temporary tokenized selector on port `8001`.
- Applies file priorities.
- Downloads only selected files.
- Validates the final qBittorrent path against the task workspace.
- Removes skipped files and qBittorrent state.

Selection pages expire after `TORRENT_SELECTION_TIMEOUT`. The listener exists
only while at least one selection is active, so connection refusal while idle
is expected.

### Telegram files

The bot can download supported media from the message being replied to with
`/add`. A replied `.torrent` file is routed through the torrent engine.

### yt-dlp

yt-dlp sources offer:

- Video at 360p, 480p, 720p, or 1080p.
- MP3 audio at 64, 128, 192, 256, or 320 kbps.
- Playlist and multi-output handling.
- Safe custom output names constrained to the task workspace.

## Processing and safety

### Archive handling

The bot supports archive extraction and ZIP creation. Passwords may be supplied
with `/add` options.

Extraction validates produced paths and rejects unsafe output. When extraction
fails, the original downloaded file is delivered and the completion message
contains a warning.

### Path validation

Inputs and engine results are constrained to the task workspace. Symlinked
upload trees are rejected.

Custom names are sanitized before becoming filesystem paths. qBittorrent
content paths are validated again before cleanup or delivery.

### Disk reserve

Before and during a transfer, the service preserves the larger of:

- Approximately 5.37 GB free disk space.
- 5 percent of the filesystem capacity.

A task is stopped with a clear disk-space error when continuing would violate
the reserve.

### Stall detection

Downloading and uploading tasks are monitored every five seconds. A task that
makes no byte or progress movement for ten minutes is cancelled as stalled.
