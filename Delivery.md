# Delivery

Mirror-Bot delivers completed tasks to Telegram or a private Cloudflare R2 bucket.

## Telegram

Telegram delivery is media-aware.

The service:

- Detects video, audio, image, animation, or document delivery.
- Uses ffprobe metadata when available.
- Generates video thumbnails.
- Enables video streaming metadata.
- Splits files larger than 2,000,000,000 bytes.
- Tracks combined progress across every file and part.
- Handles Telegram FloodWait responses.
- Uploads to `TELEGRAM_DUMP_CHAT_ID` when configured.
- Falls back to the requesting private chat when the dump destination fails
  before any file is posted.

The completion message lists up to 20 uploaded files and their Telegram links.

## Cloudflare R2

The R2 bucket remains private.

Objects use this structure:

```text
<R2_PREFIX>/<task-id>/<relative-path>
```

Files of 64 MiB (roughly 67 MB) or larger use multipart upload with 16 MiB
parts. Active multipart uploads are aborted when a task is cancelled or fails.

Each uploaded object stores metadata describing:

- The Mirror-Bot task ID.
- Whether the object is a file or folder page.
- The original generated download link.
- The intended deletion timestamp when retention is enabled.

Single-file uploads return one download button.

Folder uploads create one private HTML landing page. That page:

- Lists every uploaded file.
- Displays only each file's basename, without its stored folder path.
- Uses each file's original stored link.
- Shows decimal KB, MB, and GB sizes.
- Includes a Copy all action using basenames rather than folder paths.

To normalize basename labels on folder pages created by an older release:

```bash
docker compose exec bot python scripts/update_r2_folder_pages.py
```

The migration preserves link and expiry metadata. It is idempotent and reports
only aggregate counts.

Generated links are signed for seven days. The default object retention is two
days, so object deletion is normally the effective access limit.

`/search <name>` returns links stored during upload and does not generate
replacements. `/search *` lists every current upload newest-first, groups a
folder as one result, and reports the combined size of its files.

The in-process expiry sweeper:

- Runs every hour.
- Lists only objects under `R2_PREFIX`.
- Caches folder-page expiry metadata until the object changes.
- Sends the configured owner one Telegram warning when an upload enters its
  final 12 hours. A folder and its objects produce one grouped warning.
- Stores hashed sent-warning markers in
  `logs/.r2-delete-warnings.json`, which is retained by the persistent logs
  volume so container restarts do not repeat a warning.
- Deletes objects older than `R2_AUTO_DELETE_SECONDS`.
- Does nothing when retention is set to `0`.

Because the sweep runs hourly, the warning normally arrives with between 11
and 12 hours remaining. If Telegram is unavailable, deletion continues and the
warning remains eligible for a later retry; a failed notification is not marked
as sent.

A matching two-day R2 lifecycle rule is recommended as a server-side fallback.
It should apply only to the bot-managed prefix.

`/delete` always requests confirmation. `/delete all` removes every object
under `R2_PREFIX` but preserves the bucket.
