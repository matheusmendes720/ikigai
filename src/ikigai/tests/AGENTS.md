# AGENTS.md — `src/ikigai/tests/`

**Score 10 (75 files, ~17.000 LOC = 16.976; git ls-files + wc -l, medido 2026-11-29) — created: distinct domain (governance-as-test: the drift net).**

## OVERVIEW
The canonical suite. Every guard's docstring states the invariant AND the
measured failure that motivated it, dated. A guard is only worth what its
failure proves.

## STRUCTURE
```text
tests/
├── conftest.py + 17 root guards (git ls-files, medido 2026-11-29)   # the published surface, scope, gitignore, deploy
├── contracts/  (5; git ls-files, medido 2026-11-29)   # the DOM/search shape — no Postgres, RecordingClient doubles
├── services/   (8; git ls-files, medido 2026-11-29)   # the domain rules — local fakes (FakeRepository et al.)
├── store/      (17; git ls-files, medido 2026-11-29)  # SQL-capture fakes + gated real-Postgres tests (testcontainers)
├── transport/  (25; git ls-files, medido 2026-11-29)  # the MCP/WS/bot contract net
└── skills/     (2; git ls-files, medido 2026-11-29)   # the projection/copy drift
```

## WHERE TO LOOK
| Guard | File |
|---|---|
| Suite policy | `conftest.py` — forces `asyncio_mode=auto`, `collect_ignore` of 45 `LEGACY_TEST_MODULES` (grep -c entradas conftest.py, medido 2026-11-29), `sys.path`, `tempfile.tempdir → data/pytest-tmp/`, the Windows event-loop fix |
| The published scope | `test_canonical_scope.py` (649 L; wc -l, medido 2026-11-29) — retired paths, the published-ADR allowlist mirror |
| The invariants | `test_drift_invariants.py` — six tools, one UEID source, channel names |
| The public routes | `test_published_surface.py` (664 L; wc -l, medido 2026-11-29 — 37 guards; pytest --collect-only -q, medido 2026-11-29) — `deploy/surfaces.json` |
| The deployment shape | `test_deployment_surface.py` (1.171 L; wc -l, medido 2026-11-29) — 20+ properties of compose/deploy/entrypoint |
| The clone breaks | `test_published_surface_integrity.py`, `test_every_imported_module_is_tracked.py` |
| The rest of the net | `test_gitignore_root_scope.py`, `test_lint_target_is_not_vacuous.py`, `test_code_review_gate_integrity.py`, `contracts/test_dom_kinds_drift.py`, `store/test_store_schema.py` |
| The load-bearing fakes | `transport/test_bot_harness.py` (`_HarnessServer`, `_RecordingTelegram` — imported by 4 siblings), `test_bot_drafts.FakeClient` (4) |

## CONVENTIONS
- **Checks run against the TRACKED set, never the filesystem** — retired files stay on the owner's disk, so a filesystem check passes locally and lies in a clone (`git ls-files -z` via subprocess).
- **Test names are prose sentences** (`test_the_option_text_never_travels_in_the_button`); each module opens with the defect it exists to catch.
- **Each guard brings its own doubles on purpose** — importing another guard's fixtures inherits the day it stops passing. The named exceptions above are deliberate.
- **Store tests are two-class:** SQL-capture fakes run everywhere; `requires_store` tests need Docker (testcontainers → real Postgres) and skip without it. "A fake only proves the fake" where the fact lives in the DB.
- **No fixed sleeps** — cadence tests inject clocks; the weekly file re-runs the daily cases to prove the daily clock is untouched.
- **`REPO_ROOT = parents[3]`** — guards reach `deploy/`, `.github/`, `.gitignore`, migrations.

## ANTI-PATTERNS
- **Append-only: never delete or weaken a guard to go green** — add a new file, or TRANSLATE the invariant to the replacement surface.
- **Never re-introduce a retired path** (`sys_ikigai/`, `src/mesh/`, root `life/`, `M<n>-*` specs); no published file may import an unpublished tree.
- **`asyncio_mode=strict` silently SKIPS unmarked async tests** and reports green — conftest forces `auto` from any rootdir.
- **A suite that did not run is not green** — pytest rc=5 is a failure, and a skipped store gate is not a pass.

## COMMANDS
```bash
cd src/ikigai && poetry run pytest -m "not e2e" -q   # Docker needed for store gates
cd src/ikigai && poetry run pytest tests/transport -v
python -m pytest src/ikigai/tests -q                 # from the repo root
```
