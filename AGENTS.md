# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Grok2API is a FastAPI-based reverse proxy exposing xAI's Grok web interface as an OpenAI-compatible REST API. Single-service Python 3.13 application using `uv` as the package manager.

### Running the application

- **Start server**: `uv run main.py` (listens on port 8000)
- **Admin panel**: `http://localhost:8000/admin` — default password: `grok2api`
- **API endpoints**: `/v1/chat/completions`, `/v1/images/generations`, `/v1/images/edits`, `/v1/models`
- The app uses local file storage by default (`data/config.toml`, `data/token.json`). No database required.
- Run `bash scripts/init_storage.sh` to initialize the data directories if they don't exist.

### Linting

- `uv run ruff check .` — uses ruff (dev dependency). No ruff config file; uses defaults.

### Testing

- `tests/test_model.py` is an integration test requiring real Grok tokens (env vars `BASIC_TOKEN` / `SUPER_TOKEN`). It is not a unit test and cannot be run without valid credentials.

### Gotchas

- Python 3.13+ is required (`requires-python = ">=3.13"` in `pyproject.toml`). The system Python may be older; `uv` downloads and manages its own Python toolchain.
- The server binds to `0.0.0.0:8000` by default. Override with `SERVER_HOST` / `SERVER_PORT` env vars.
- Chat/image endpoints return `rate_limit_error` ("No available tokens") until Grok session tokens are added via the admin panel. This is expected in a dev environment without tokens.
