# Development

Mirror-Bot targets Python 3.12. Changes should pass automated checks and relevant live-path validation before deployment.

## Development and validation

Mirror-Bot targets Python 3.12.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt

python -m pytest -q
python -m ruff check .
python -m ruff format --check .
python -m pip_audit -r requirements.lock
python -m compileall -q mirrorbot scripts
bash -n start.sh
docker compose config
docker compose build bot
```

CI runs the lint, formatting, test, compilation, shell, and dependency-audit
checks. A separate container job validates Compose, builds the runtime image,
checks Deno, and imports the installed Python runtime packages.

When local dependencies are undesirable, run validation in an isolated Python
3.12 Docker container or on a non-production VPS workspace.

Transfer-related changes should test:

- One small source for each affected download engine.
- The affected delivery destination.
- Cancellation while downloading.
- Cancellation while uploading.
- A deliberate failure.
- Cleanup after every terminal outcome.
- Restart and shutdown behavior.
- Absence of secrets in staged files and logs.

R2 retention changes should also test the 12-hour warning boundary, one-warning
deduplication across restarts, folder grouping, notification failure retries,
and deletion behavior when Telegram is unavailable.

### Coding standards

- Keep command handlers owner-only and thin.
- Put reusable behavior in `services`, `downloaders`, or `resolvers`.
- Keep all task files inside the task workspace.
- Stream large files rather than loading them into memory.
- Preserve cancellation at every long-running boundary.
- Make cleanup idempotent.
- Add regression tests for every bug fix.
- Add new environment variables to `.env.example` and the Wiki.
- Do not expose a new port without documenting and reviewing it.

## Release checklist

A release is ready when:

- The intended diff has been reviewed.
- No unrelated user files are staged.
- No credentials or signed links appear in the diff.
- pytest passes.
- Ruff lint and formatting pass.
- Python compilation passes.
- `start.sh` syntax passes.
- The locked dependency audit passes.
- Compose configuration validates.
- The Docker image builds.
- The container runtime smoke checks pass.
- A small affected transfer succeeds.
- Cancellation and failure clean up correctly.
- Active production transfers are finished before recreation.
- The deployment commit matches GitHub.
- The live container is stable after deployment.
- Startup logs contain no unexpected errors.
- A known-good rollback commit is recorded.

## Documentation maintenance

Update the Wiki whenever a change affects:

- Commands.
- Environment variables.
- Public ports.
- Persistent data.
- Task lifecycle.
- Source or destination support.
- Cleanup and retention.
- Deployment or rollback.
- Security assumptions.

Keep the root [README](https://github.com/hitesh920/Mirror-Bot#readme) concise and user-facing. Keep operational
details, engineering constraints, and release procedures in the Wiki.
