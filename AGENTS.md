# AGENTS.md

**Generated:** 2026-11-29 · init-deep update, round 2 + repair re-check · **Commit:** 0e1f73cf · **Branch:** main (git, 2026-11-29)

Algorithmic Life OS — a personal, single-player agent system. One Postgres store
holds the vault as typed, versioned, queryable artifacts; one MCP transport over
HTTP serves them; one Telegram client projects them.

**This repository IS the deployment.** There is no separate service repo, no
"backend" to copy out, and no framework underneath. The agent that operates it is
external — the harness is `pi`.

**Canonical scope: ADR-037, renewed 2026-11-02.** The pre-ADR-037 system — the
LangChain/LangGraph harness, the fork mesh, the operator CLI and TUI, the
cybernetic engine, the root test suite — is **unpublished, not deleted**. The
files stay on the owner's disk and in the git history. A drift test fails if any
of them comes back.

Repo: github.com/matheusmendes720/ikigai · Board: github.com/users/matheusmendes720/projects/5

## The product

Four pieces, and nothing else — a change that does not serve one of them is outside the product.

| Piece | What it is | Where it lives |
|---|---|---|
| **The store** | One Postgres + pgvector. The DOM lives in the `ikig` schema. The only state. | `src/contracts/migrations/` · `src/data/` |
| **The transport** | **Our own MCP**, six tools, over HTTP — and, beside it, the websocket that carries the changes the store announces. The only writer. | `src/transport/mcp_server.py` (ADR-011) · `src/transport/ws_server.py` (ADR-039) |
| **The client** | Telegram. A projection of the DOM, never a fork of it. | `src/bot/main.py` |
| **The agent** | **The `pi` harness — external.** It reads the project's MCP servers from `.pi/mcp.json` and its skills from `.pi/skills/`. Nothing in this repository imports it. | `specs/harness/` · `.pi/` |

**The skills are the workflow.** `specs/harness/skills/<id>/SKILL.md` is the
published projection of the routines — **8 skills** (init-deep count, 2026-11-29;
`specs/AGENTS.md` lists them and owns the wiring). The projection is the source;
the copy in `.pi/skills/` is runtime state. A routine is a skill the harness
runs, not a subcommand a desktop CLI mounts.

**No LangGraph, no model SDK, no orchestrator in the published tree.** The
harness is `pi` and it is not in this repository (ADR-037 D7). A published file
that imports one is a drift, not a feature.

**The four rules** (ADR-037): one writer per store (D5) · one DOM, N projections
(D2, D8) · the agent is external (D7) · the store wins (D4). The pyramid and the
rules in force: `src/AGENTS.md` · `src/services/AGENTS.md`.

## Commands

- Install: `cd src/ikigai && poetry install` · contracts: `cd src/contracts && uv sync`
- Start: `cd deploy && docker compose up -d --build` — **7 services, 2 images**
  (compose measured 2026-11-29, init-deep; roles and env: `deploy/AGENTS.md`)
- Migrations: `cd deploy && docker compose exec api python -m src.contracts.migrations.apply up`
- Healthcheck: `cd deploy && docker compose exec api python -m src.transport.healthcheck`
- Ingest the vault: `cd deploy && docker compose exec sync python -m src.services.sync`
- Embeddings backfill: `cd deploy && docker compose exec api python -m src.services.embeddings backfill`
- Suite: `cd src/ikigai && poetry run pytest -m "not e2e"` — the store tests reach a
  **real Postgres** (Docker); no published test carries the `e2e` marker yet
- Lint: `cd src/ikigai && poetry run ruff check src/ && poetry run ruff format --check src/`
- Typecheck: `cd src/ikigai && poetry run mypy -p src.ikigai.src` — **never invoke mypy
  with a path**; it creates a second module identity ("Source file found twice")
- Harness suite: `cd deploy/harness && node --test "test/*.test.mjs"` (Node 24)
- Testing discipline, pins, Windows quirks: `src/ikigai/AGENTS.md` · `src/ikigai/tests/AGENTS.md`

## Code style

- Python 3.11 (`.python-version`); `from __future__ import annotations` at the top of
  every module
- Pydantic v2 strict — `frozen=True`, `extra="forbid"` on every model, `Literal`
  discriminators, `Decimal` for KPIs
- `src/` has **no `__init__.py`** — `from src.contracts.X` needs the repo root on
  `sys.path`; `from contracts.X` needs `src/` on it. Both spellings are live
- **One identity, one source** — `UEID` is defined once, in `src/contracts/common.py`.
  The shipped `_UEID_PATTERN` is a wider **triple-pattern** (4-part short | 4-part
  long-UUID | 5-part legacy); the 5-part branch only READS pre-ADR-014 rows, never
  written. Never re-define `UEID` — extend the canonical one
- Per-package tooling (Poetry / Hatchling / lint-only) and the ruff/mypy configs: `src/AGENTS.md`

## Where to look

The subtree cards own the detail — this is the map. **14 cards**, all present (existence checked 2026-11-29 — `git ls-files | grep -c 'AGENTS\.md$'` = 15 including this file).

| Task | Location | Notes |
|------|----------|-------|
| The DOM | `src/contracts/` | card: the kinds, drafts (ADR-040), summaries (ADR-046) |
| The physical SQL | `src/contracts/migrations/` | card: the runner, reverse scripts |
| The store client | `src/data/` | card: pool, retries, DraftRepository, event log |
| The domain rules — the ONLY writer | `src/services/` | card: versioning, idempotency, conflict, vault_write |
| MCP + websocket | `src/transport/` | card: six tools, draft frames, healthcheck |
| The Telegram client | `src/bot/` | card: a projection, fails closed |
| The Poetry package | `src/ikigai/` | card: pins, Windows quirks; loader: `src/ikigai/src/AGENTS.md` |
| The drift net | `src/ikigai/tests/` | card: the guard table — append-only |
| The harness contract | `specs/` | card: router, 8 skills, `.pi/skills` regeneration |
| The deployment | `deploy/` | card: 7 services / 2 images, VPS, SSH tunnel |
| The pi runtime | `deploy/harness/` | card: Node 24, `node --test` |
| The strategic prose | `strategics/` | published prose, 9 files, no card of its own — the loader contract: `src/ikigai/src/AGENTS.md` |
| The decisions | `code-docs/adr/` | **14 published; next free 048, 038 reserved** (init-deep count, 2026-11-29) |
| CI + PR review | `.github/` | card: **6-package matrix** (+src-bot, 2026-11-29), PR route, `gh --repo` trap |
| The vault prose | `vault/` | INPUT to the store, append-only; `vault/evidence/` is a historical corpus |
| The docs index | `docs/` | README is the index; 9 tracked files (init-deep, 2026-11-29) |

## Anti-patterns (this project)

- **Never re-introduce the retired runtime** (ADR-037): no `sys_ikigai/`, `src/mesh/`,
  `interfaces/`, `life/`, `vibe-ops/`, `src/agents/`, `src/tuiboard/`,
  `src/solverforge_calendar/`, `src/ikigai/src/{agents,chat,mcp_server,plugins}`
- **Never let a transport tool contain SQL or policy.** The transport translates
  intent; the services decide
- **Never import the store client from outside `src/services/`.** The composition
  root lives in `src/services/wiring.py`
- **Vault writes only through VaultWrite (ADR-043), and only new files.** Otherwise
  never write to `vault/` from code — the vault is prose; the store is canonical
- **Never publish a file that imports a package the branch does not publish.**
- **Never give the repository root a Python project.** No root `pyproject.toml`,
  no root `uv.lock`, on purpose; the one published environment is `src/ikigai/`
- **Append-only** — never delete or prune `vault/`, `strategics/`; drift tests are
  append-only too — add a new guard, never delete or weaken one
- **No secret, token or connection string in a tracked file.** Every secret comes
  from the environment; `.env` is gitignored
- **No algorithmic layer** while the architecture is still moving (ADR-037 D1) — no PAV kernel, no hysteresis FSM, no scoring in the published tree
- The stray shell-redirect leftovers in the repo root are **gitignored by shape** —
  leave them alone

## PR & security

- Branch from `main`; never push to `main` directly. Conventional commits:
  `feat:` / `fix:` / `docs:` / `refactor:` / `chore:` / `test:`
- Every new behavior gets a test; all tests pass before a PR. CI green (the
  6-package matrix and the container job) before merge
- The PR route, the template and the `gh --repo matheusmendes720/ikigai` trap
  (leftover `upstream` remote): `.github/AGENTS.md`
- **The client fails closed.** `IKIGAI_BOT_ALLOWED_CHAT_IDS` is required; an empty
  allowlist stops the bot at startup instead of turning it into a public write channel (C-4)
- **The healthcheck measures the data plane** (C-2): the store answers a query AND a client can reach the transport — it dials the address a client uses
- `IKIGAI_STORE_DSN` above all — without it the service refuses to start; `.env.example` names every variable the published code reads
- **The api binds the loopback.** The public surface is the Telegram client; the harness reaches the transport through an SSH tunnel (`deploy/AGENTS.md`)

## Notes

- **The deployment is the VPS.** The box runs the compose; the store is the owner's
  own Postgres there. The operator scripts under `scripts/` are **not published** —
  a fresh clone carries the service, not the way to operate it
- **The environment is the contract.** Nothing comes from a file; every secret comes from the environment
- `strategics/` names with spaces are real paths; `vault/evidence/` is a historical
  corpus that imports retired modules — not published code
- `data/` is runtime state (gitignored), one tracked marker under `data/investigation_queue/`; `.claude/skills/` mirrors the specs projection
- The drift-net guard table: `src/ikigai/tests/AGENTS.md`. The ADR README is stale
  (12 vs 14 published; ADR-011 status) — the directory listing is the truth
