# SPEC-002 — Consolidate synchronous persistence (before Alembic)

**Date:** 2026-11-25 · **Depends on:** ADR-001 · **Blocks:** Alembic setup, database roles

---

## Why this comes before Alembic

ADR-001 decided synchronous SQLAlchemy with `psycopg`. Three leftovers from the project the dependencies were copied from still contradict that decision. They are harmless today because no code touches the database yet — and they stop being harmless exactly when Alembic starts importing settings and a real connection is opened.

## Inventory (verified 2026-11-25)

| # | File | Line | What it says | Why it is wrong |
|---|---|---|---|---|
| 1 | `tests/conftest.py` | 3 | `DATABASE_URL` default = `postgresql+asyncpg://test:test@localhost:5432/test` | `asyncpg` is not installed and is not the chosen driver; port 5432 is not the published one |
| 2 | `pyproject.toml` | 11, 12, 14 | `hatch`, `mypy`, `pytest` listed as runtime dependencies | A production image would install the CLI, the type checker and the test framework |
| 3 | `pyproject.toml` | 20–26 vs 62–65 | `dev` declared twice: `[project.optional-dependencies]` and `[dependency-groups]` | Two sources of truth for the same group; uv reads the second, pip reads the first |

## Change 1 — `tests/conftest.py`

The default URL must use the installed driver and the published port. Keep it as a *default only*: its purpose is that importing settings during tests does not fail, not that tests connect to that database.

- Driver: `postgresql+psycopg`.
- Port: the host port published in `docker-compose.yml` (currently `5433`).
- Keep the credentials as obvious placeholders; they must never match a real database.

**Verify:** `grep -rn asyncpg .` returns nothing.

## Change 2 and 3 — `pyproject.toml`

**Runtime dependencies** must contain only what the application imports at run time:
`fastapi`, `pydantic-settings`, `sqlalchemy`, `psycopg`, `structlog`, `uvicorn`.

**Development tools** go in exactly one place: `[dependency-groups].dev`:
`httpx`, `mypy`, `pytest`, `ruff` (plus `pytest-cov` and `testcontainers` later).

Then delete `[project.optional-dependencies]` entirely.

**Verify:** `uv lock && uv sync && make check` green.

## What is NOT a leftover

Two functions are declared `async def` and **must stay that way**:

| File | Function | Why it is fine |
|---|---|---|
| `src/app/interface/api/app.py` | `domain_error_handler` | FastAPI exception handler. No I/O, no `await`. The keyword does not make the ORM asynchronous |
| `src/app/interface/api/routes/health.py` | `liveness` | FastAPI route with no I/O. FastAPI runs plain `def` routes in a thread pool and `async def` routes on the event loop; with no blocking call, both behave the same |

**The distinction that matters:** `async def` is a language keyword; asynchronous *persistence* is a choice about the driver and the session. ADR-001 is about the second. Converting these two functions would change nothing functionally, and rewriting them would blur the line the ADR draws.

## Acceptance criteria

1. `grep -rn "asyncpg" .` → no matches.
2. `grep -n "asyncio_mode" pyproject.toml` → no matches.
3. `uv lock && uv sync && make check` → green.
4. `uv tree --depth 0` shows the application's runtime set without `pytest`, `mypy` or `hatch`.
5. CI stays green after the change.

## Out of scope

- Async SQLAlchemy (a future ADR, not a cleanup).
- `testcontainers` and tests against real PostgreSQL (next phase, with the first model).
- Converting `async def` handlers to `def`.

## Risk

Low. The changes affect test defaults and dependency metadata, not application logic. The one way to break something is deleting `pytest` from the runtime list while forgetting to keep it in the dev group: the suite would stop being installable in CI. Acceptance criterion 3 catches exactly that.
