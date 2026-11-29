# AGENTS.md — `src/contracts/migrations/`

**Score 8 (22 files: 10 up + 10 down + the runner; git ls-files | wc -l = 22; down grep -c '\.down\.sql$' = 10; up grep -E '[0-9]{4}_.*\.sql$' | grep -vc down = 10, medido 2026-11-29) — created: distinct domain (the store's physical SQL).**

## OVERVIEW
The schema `ikig` as versioned SQL, and the checksum-locked runner that applies
it. The compose runs `apply up` before the api starts.

## WHERE TO LOOK
| Item | File |
|---|---|
| The runner | `apply.py` — `apply_pending`, `rollback_last`, `status`; advisory lock `ikig_schema_migrations`, ledger `(name, checksum)` |
| The spine + the UEID CHECK | `0001_init.sql` — `artifacts_uid_format` copies the `common.py` regex VERBATIM |
| The text-search config | `0001_text_search.sql` — creates `portuguese` BEFORE `0002_indexes.sql` builds the GIN over it |
| Row-level security | `0003_rls.sql` — 10 policies (grep -c 'create policy', medido 2026-11-29) matching `client_id = current_setting('request.jwt.claim.client_id', true)` |
| The change feed | `0004_artifact_events.sql` (trigger) + `0007_artifact_events_log.sql` (log) → `DataClient.listen()` |
| Client drafts | `0006_drafts.sql` (ADR-040); `0008_drop_draft_ledger.sql` removed the first shape |
| The search vector | `0009_materialized_search_vector.sql` — `GENERATED ALWAYS … STORED` column; 1.500 ms → 6 ms (EXPLAIN ANALYZE em 0009; git log --diff-filter=A, medido 2026-11-10; nao re-medido nesta rodada) |

## CONVENTIONS
- **The numeric prefix is NOT unique** — `0001_init.sql` and `0001_text_search.sql` coexist; the runner orders by FULL name.
- **Every `NNNN_x.sql` requires a `NNNN_x.down.sql`** — the runner raises `MigrationError` without it.
- **SQL is lowercase**; the schema, table names and dimension come from `src/contracts/store.py` — never hardcoded anew here.

## ANTI-PATTERNS
- **Never edit an applied migration** — the ledger checksums each file; "run 'down' before editing".
- **Never change `EMBEDDING_DIM` in Python alone** — the HNSW index is built for one dimension; a change is a new column + backfill + index swap, i.e. a migration.
- **A claim rename is an edit in N places** — the RLS policies repeat the JWT claim verbatim; there is no single constant on the SQL side.
- **No trigger for the search vector** — the planner refuses a GIN over an expression; the GENERATED column is why `0009` exists. Do not "simplify" it back.
- **The UEID CHECK is a copy, not a second source** — when the regex changes (new ADR only), both ends move together; `test_drift_invariants.py` holds them.

## COMMANDS
```bash
python -m src.contracts.migrations.apply up | status | down --yes
cd deploy && docker compose exec api python -m src.contracts.migrations.apply status
```
