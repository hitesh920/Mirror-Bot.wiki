# Roadmap

These are recommended improvements rather than committed release dates.

## Reliability automation

CI now runs Ruff, pytest, Python compilation, shell syntax checks, a locked
dependency audit, Compose validation, and a container build with runtime smoke
checks. Dependabot monitors Python, GitHub Actions, and Docker dependencies.

Useful remaining additions include:

- Secret scanning.
- A container health check that verifies both the bot and qBittorrent.

## Upload management

`/search *` already lists current uploads newest-first, groups folder uploads,
shows file or folder type and total size, and reuses stored download links.

Extend that workflow with:

- Remaining retention time.
- Inline, confirmed delete actions.

Any richer `/uploads` or `/recent` view should keep the same stored-link
behavior and never generate replacements.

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
