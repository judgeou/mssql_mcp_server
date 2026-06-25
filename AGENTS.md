# AGENTS.md

## Cursor Cloud specific instructions

This repo is a single Python application: a **Model Context Protocol (MCP) server** for
Microsoft SQL Server (`src/mssql_mcp_server`). It is a stdio JSON-RPC server (no HTTP port,
no web UI) intended to be launched by an MCP client such as Claude Desktop.

### Environment notes (already provisioned in the snapshot)
- Python 3.12 with a virtualenv at `./venv` (gitignored). Use `./venv/bin/python` / `./venv/bin/pip`.
  `python` is NOT on PATH — use `python3` or `./venv/bin/python`.
- System packages `freetds-dev` (required to build/run `pymssql`) and Docker are pre-installed.
  The update script only refreshes Python deps; it does not reinstall these.
- The Docker daemon is not started automatically. Start it when you need a real database:
  `sudo dockerd > /tmp/dockerd.log 2>&1 &` (a tmux session named `dockerd` is the convention here).

### Lint / type-check / test / build / run
Standard commands are documented in `Makefile` and `.github/workflows/ci.yml`. Quick reference:
- Lint: `./venv/bin/ruff check src tests`
- Type check: `./venv/bin/mypy src --ignore-missing-imports`
- Tests: `./venv/bin/pytest tests -v` (tests mock `pymssql`, so **no database is required**)
- Build: `./venv/bin/python -m build`
- Run the server: `MSSQL_SERVER=... MSSQL_USER=... MSSQL_PASSWORD=... MSSQL_DATABASE=... ./venv/bin/python -m mssql_mcp_server`

### Known pre-existing issues (NOT environment problems — do not "fix" as setup)
- `ruff check` reports ~19 lint errors and `mypy` reports 3 errors, mostly in `tests/` and a
  couple in `server.py`. These exist in the committed source.
- `pytest` currently has failures (≈37 failed / 21 passed). The failing tests were written
  against older `mcp`/`pymssql` APIs (e.g. they `await app.list_resources()`, but in the
  installed `mcp` version `app.list_resources` is a decorator, and `test_config` asserts keys
  that `get_db_config()` no longer matches). The toolchain itself works; these are source/test
  drift, not setup breakage.

### Running against a real SQL Server (for end-to-end testing)
- `docker compose up -d mssql` fails on this nested-container host with a cgroup v2 error.
  Instead run the container with host cgroup namespace:
  `sudo docker run -d --name mssql --cgroupns host -e ACCEPT_EULA=Y -e MSSQL_SA_PASSWORD='StrongPassword123!' -p 1434:1433 mcr.microsoft.com/mssql/server:2019-latest`
- Connect from the host venv via `pymssql` to `localhost:1434` (SA password above).
- The `mcr.microsoft.com/mssql/server:2019-latest` image does NOT have `sqlcmd` at
  `/opt/mssql-tools/bin/sqlcmd`, so the compose healthcheck never passes — verify readiness
  with `pymssql` from the host instead of `docker exec ... sqlcmd`.
