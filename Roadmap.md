# Roadmap

These are recommended improvements rather than committed release dates.

## Reliability automation

The current CI runs Ruff and pytest. Useful additions include:

- Python compilation and shell syntax checks.
- Compose validation and a Docker image build.
- Secret scanning and dependency vulnerability checks.
- A container health check that verifies both the bot and qBittorrent.

## Upload management

Add `/uploads` or `/recent` with:

- Latest uploads grouped by task.
- File or folder type and total size.
- Remaining retention time.
- Stored download links.
- Confirmed delete actions.

The command should reuse stored links and never generate replacements.

## Resumable R2 multipart uploads

Persist multipart upload IDs and completed part ETags so a large upload can
continue after a temporary failure or controlled restart.

## Clean private download URLs

An optional Cloudflare Worker could replace long S3-presigned URLs with signed,
opaque links while keeping the R2 bucket private. It should stream R2 objects,
support Range requests, use HMAC signatures, avoid large buffers, disable
caching, return `404` after deletion, and preserve stored-link behavior.

## Persistent operational history

SQLite could preserve compact task outcomes and failure history across restarts.
This would improve diagnostics without requiring a full web dashboard.
