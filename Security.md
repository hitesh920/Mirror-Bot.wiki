# Security

Mirror-Bot assumes a single trusted owner, private credentials, private R2 storage, and temporary local data.

The following rules are mandatory:

- Never commit `.env`.
- Never commit Telegram session files.
- Never commit logs, cookies, magnets, signed URLs, or temporary-page links.
- Keep `.env` readable only by the deployment user.
- Keep the R2 bucket private.
- Use bucket-scoped S3 credentials.
- Use a separate read-only Cloudflare analytics token.
- Never expose qBittorrent port `8080`.
- Treat download and selector links as bearer secrets.
- Review staged files before every push.
- Rotate exposed credentials immediately.

Back up only irreplaceable configuration and use encrypted storage. Downloads
are temporary data and application logs are operational data, not backups.
