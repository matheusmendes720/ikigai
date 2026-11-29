# AGENTS.md — `src/ikigai/`

**Canonical scope (ADR-037, 2026-11-01).** This is the Poetry sub-project that used to host the whole agent runtime. The PC-only runtime (LangChain/LangGraph harness, local chat REPL, stdio MCP fork servers, paperclip bridge, OpenTelemetry stack) is **not published** anymore. What stays is the strategic-prose loader and the drift net.

## OVERVIEW
A standalone Poetry project (`name = "ikigai"`, `version = "0.1.0"`, `python = "^3.11"`) with its own `.venv`, its own `poetry.lock` and its own `pyproject.toml`. It does **not** inherit the root build config. The canonical MCP transport lives outside this project, at `src/transport/mcp_server.py` (repo root, ADR-011).

## STRUCTURE
```
src/ikigai/
├── pyproject.toml       # Poetry; packages + deps + pytest + ruff + mypy config
├── poetry.lock          # Poetry lockfile (source of truth for this project)
├── uv.lock              # ALSO present — see ANTI-PATTERNS
├── src/                 # the ONLY installable package left: strategics/
├── tests/               # the drift net — the canonical test suite
└── README.md
```

## WHERE TO LOOK
| Task | Location |
|---|---|
| Strategic prose loader | `src/strategics/loader.py` — read-only |
| Canonical MCP surface (6 tools; grep -c '@mcp.tool' mcp_server.py, medido 2026-11-29) | `src/transport/mcp_server.py` (repo root, ADR-011) |
| Data-layer contracts | `src/contracts/` (repo root — canonical Pydantic v2) |
| Planner layer (memory, reflection) | the agent is EXTERNAL (ADR-037 D7) — the harness is `pi`, and it is not in this repository |
| Drift net | `tests/test_canonical_scope.py`, `tests/test_drift_invariants.py`, `tests/test_gitignore_root_scope.py` |
| Transport tests | `tests/transport/test_mcp_tools.py` |

## CONVENTIONS
- **The Poetry project installs top-level names, not `ikigai.*`.** `packages` ships only `strategics` (from `src/`). The `sys_ikigai` entry was removed on 2026-11-02: shipping the retired runtime from the repo root was the coupling that kept 91 legacy files on the branch (91 arquivos sys_ikigai antes do corte de escopo da ADR-037, medido 2026-11-02; nao re-medido nesta rodada). Runtime code therefore writes `from strategics.loader import ...` — there is no `ikigai.*` prefix.
- **No console scripts.** `ikigai-maintainer-mcp`, `ikigai-deep-agent`, `paperclip` and `paperclipai-bridge` were removed with the harness — they only started the PC-local server. The cloud harness is specified in `specs/harness/`.
- **The MCP SDK stays a declared dependency** (`mcp = "^1.1"`) because this package's own suite (`tests/transport/`) exercises the canonical transport from this venv.
- **Pytest config lives in this project's `pyproject.toml`**: `testpaths = ["tests"]`, `pythonpath = ["src", "../.."]`, `addopts = "-v --tb=short"`. Root `pytest.ini` is a separate, root-only config.
- **There is no e2e yet.** `-m "not e2e"` excludes nothing today; the integrated path (Telegram → `/mcp` → Postgres → read back) has never been run — `specs/production-readiness/ROADMAP.md` G1–G5.
- **Version pins that bite:** `mcp < 2` (2.x dropped `mcp.server.fastmcp`); `ruff ^0.17.3` so the CI gate cannot drift with the day.
- **Windows quirks:** `sys.stdin.buffer.readline()` — the text wrapper hangs on pipes; conftest redirects `tempfile.tempdir` to `data/pytest-tmp/` (stale-lock `WinError 5`).
- **The drift net is append-only** — never delete or weaken a guard; add a new file under `tests/`. Store tests need Docker (testcontainers → real Postgres).
- **`souls/`, `tools/`, `contracts/`, `docs/` and `scripts/` are not published.** They were the personas, the dev CLIs, the meta-planner contracts and the documentation of a runtime that is gone; nothing imported them. A drift test names them.

## ANTI-PATTERNS
- **Never re-add an agent harness here.** No `src/agents`, `src/chat`, `src/mcp_server`, `src/plugins`, `src/observability` — the canonical transport is `src/transport/mcp_server.py` and a drift test fails if any of those paths is tracked again.
- **Never move dev tools out of `[tool.poetry.group.dev.dependencies]`.** A previous move to a PEP-735 `[dependency-groups]` table made Poetry 2.x resolve the group from there only, silently dropping `pytest`/`ruff`/`mypy` from `poetry.lock` and leaving CI without a runner. The `pyproject.toml` comment records this — do not undo it.
- **Never commit `.env`.** It is gitignored; the root `.env.example` is the template, and it instructs rotating a previously leaked key before use.
- **Never import `sys_ikigai.core.scoring`, `ikigai.core.heuristics`, or `cybernetics.daily_loop`** from this package (ADR-013 planner-only).
- **`uv.lock` and `poetry.lock` both exist.** Poetry is the source of truth for this project; the stray `uv.lock` is a leftover — do not add uv-specific config to `pyproject.toml`.
- **Never let the retired runtime back into the wheel.** `sys_ikigai` is not installed from the repo root any more (`packages` ships only `strategics`), and it is not vendored under `src/ikigai/`. The frontmatter shim it used to hold now lives at `src/strategics/frontmatter_compat.py` — self-contained, PyYAML only.

## COMMANDS
```bash
cd src/ikigai && poetry install
cd src/ikigai && poetry run pytest            # testpaths = ["tests"]
cd src/ikigai && poetry run pytest tests/test_canonical_scope.py -v
ruff check src/ikigai                          # uses src/ikigai/pyproject.toml [tool.ruff]
python -m pytest src/ikigai/tests -q           # from the repo root
```
