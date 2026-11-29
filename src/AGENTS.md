# AGENTS.md — `src/`

**Canonical scope (ADR-037).** The data layer: one DOM, one store client, the
domain rules, the transport, the clients. The pre-ADR-037 runtime is
**unpublished** (on disk + history, not this branch); a drift test holds it.

## OVERVIEW

Independent packages with different import identities and tooling; a file
belongs to exactly one (Score 14; 6 pacotes, git ls-files src, medido 2026-11-29). This card records how they differ on disk.

## STRUCTURE

```text
src/
├── contracts/           # the DOM (Pydantic v2, frozen): dom.py · dom_kinds.py
│                       #   common.py · errors.py · store.py · drafts.py
│                       #   migrations/  the versioned SQL and its runner
├── data/                # the store client: client.py · repository.py · drafts.py
├── services/            # the domain rules — the ONLY writer of the store
│                       #   artifacts · relations · embeddings · changes · drafts
│                       #   sync · vault_write · wiring (the composition root)
├── transport/           # mcp_server.py (ADR-011) · ws_server.py (ADR-039)
│                       #   healthcheck.py
├── bot/                 # the Telegram client — a projection of the DOM
├── ikigai/              # Poetry project: the strategics loader + the canonical suite
└── ruff.toml            # the shared lint rules for the packages without their own
```

## WHERE TO LOOK

| Task | Location | Notes |
|---|---|---|
| Identity (`UEID`) | `src/contracts/common.py` | triple-pattern (ADR-033); ONE pattern, in ONE file |
| Client drafts (ADR-040) | `src/contracts/drafts.py` | `Draft`, `DraftOutcome`, `DraftSaveRequest` — not artifacts |
| The MCP tool surface | `src/transport/mcp_server.py` | exactly six tools (grep -c '@mcp.tool' mcp_server.py, medido 2026-11-29), drift-guarded; transport via `IKIGAI_MCP_TRANSPORT` |
| The websocket sync channel | `src/transport/ws_server.py` | the SAME six tools + the change feed (ADR-039); drafts are a frame, not a tool |
| The canonical tests | `src/ikigai/tests/` | the drift net |

## CONVENTIONS

- **`src/` is not a package** (no `__init__.py`). `src.contracts.X` resolves
  off the repo root on `sys.path`; `strategics.X` off `src/ikigai/src/`. Both
  spellings live — pick the one the surrounding package uses.
- **The layering is a pyramid: `transport → services → data → contracts`.**
  Only `data` knows the driver; only `services` writes; transport never
  carries SQL. The drift net enforces it (pytest tests/test_drift_invariants.py -q: 9 passed, medido 2026-11-29).
- **Each package owns its tooling.** `contracts`: uv/hatchling (pydantic its
  only dep); `ikigai`: Poetry; `data`/`services`/`transport`/`bot`: no
  pyproject — ruff-only CI gates via `src/ruff.toml`. Ruff is per-package,
  never inherited: `line-length = 100`, `target-version = "py311"`.
- **`from __future__ import annotations`** at the top of every module.

## ANTI-PATTERNS

- **Never re-introduce the retired runtime** (ADR-037): no `sys_ikigai/`,
  `src/mesh/`, `interfaces/`, `life/`, `vibe-ops/`, `src/agents/`,
  `src/ikigai/src/{agents,chat,mcp_server,plugins}` — `test_canonical_scope.py`
  holds the line.
- **Never let a transport tool contain SQL or policy; never import the store
  client from outside `src/services/`; never re-define `UEID`** — the one
  source is `src/contracts/common.py`.
- **No algorithmic layer** (ADR-037 D1): no PAV kernel, no hysteresis FSM, no
  scoring in the published tree while the architecture moves.
- **Never write to `vault/` from code — except `VaultWrite` (ADR-043).** The
  write-back creates NEW files only; a differing hash is a recorded
  divergence, never last-write-wins. `VaultSync` never writes.
- **Never let a published guide describe a tree the branch does not publish** —
  `src/planner/` and `src/life_tatics/` are gone; this card listed them until
  2026-11-29.

## COMMANDS

```bash
cd src/ikigai && poetry run pytest -m "not e2e" -q
cd src/ikigai && poetry run ruff check src/ && poetry run ruff format --check src/
cd src/ikigai && poetry run mypy -p src.ikigai.src
```
