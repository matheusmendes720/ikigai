# AGENTS.md — `deploy/harness/`

**Score 10 (23 tracked files, Node 24 ESM) — created: distinct domain (the external agent's runtime, ADR-037 D7).**

## OVERVIEW
The runtime the `pi` agent runs in — deliberately OUTSIDE `src/`: `src/` never
imports it and the Python drift net does not see it. Its gates are its own
`node --test` suite beside the code.

## WHERE TO LOOK
| Item | Where |
|---|---|
| The process | `server.mjs` (1.297 L) — 13 routes under `/v1/{health,ready,routines,memory,runtimes,routing,session,events,owner/ask,owner/answer,routine,routine/cancel}` |
| The run ceiling | `ceiling.mjs` — `Ceiling`, `hitCeiling`, `killExpiredAgent` |
| Memory + HITL | `memory.mjs` — `node:sqlite`, 3 tables + the `questions` broker |
| The owner's `ask` | `owner.mjs` + `owner-mcp.mjs` — a stdio MCP server pi spawns; NOT a seventh api tool |
| Busy-session refusal | `refusal.mjs` — `SESSION_BUSY_STATUS = 409`, declared BEFORE the agent is called |
| Provider routing | `runtimes.mjs` — reads `deploy/runtimes.json`; an unknown provider is refused and listed in `registry.problems` |
| Stop | `stop.mjs` — a signal to the run, not an inference from a dead agent |
| Boot | `entrypoint.sh` — writes the key file, starts `node server.mjs` |
| The gates | `test/*.test.mjs` (9) — `deployment` runs the registry over the shipped JSON; `image` diffs the modules vs the Dockerfile COPY lines |
| The measurement | `probes/ceiling-timeline.sh` — prints what it saw; read-only routine so it cannot perturb the store |

## CONVENTIONS
- **Env prefixes split by side:** `HARNESS_*` / `OWNER_*` / `PI_*` here, `IKIGAI_*` in Python; JSON between them is snake_case end to end.
- **`node:sqlite`, no npm sqlite driver** — one reason `npm ci --ignore-scripts` is safe (no native build).
- **`engines.node >= 22.19.0` but image and CI pin 24** — CI mirrors the image, not the manifest floor.
- **Comments name the failure and its measurement date** — every constant carries its rationale.
- **The README env table is the stale end — trust the code** (re-measured 2026-11-29):
  13 vars in the table (`grep -cE '^\| .[A-Z_]+. \|' deploy/harness/README.md`);
  compose sets 17 for harness (`grep -cE '^        [A-Z_]+:' deploy/compose.yml` — harness owns the only 8-space entries);
  the code reads 24 distinct names (`grep -h -o 'process\.env\.[A-Z_]*' deploy/harness/*.mjs | sort -u | wc -l`),
  14 of them compose never sets (`comm -23 <(grep -h -o 'process\.env\.[A-Z_]*' deploy/harness/*.mjs | sed 's/process\.env\.//' | sort -u) <(grep -oE '^        [A-Z_]+' deploy/compose.yml | tr -d ' ' | sort -u) | wc -l`).

## ANTI-PATTERNS
- **The harness NEVER writes the DOM** and nothing but `memory.mjs` opens its SQLite. **No vectors here** — a second index is a second answer to the same question.
- **A ceiling must KILL the agent process** — the SDK's timer only rejects a promise; a run that ends must leave no agent working behind it.
- **A refusal is the house's 409, not the SDK's 502** — declared before the agent is called.
- **`--no-extensions` disables the built-in `mcp`** — the fix is `-ne -e builtin:mcp`.
  Measured 2026-11-10, NOT re-measured this round (the run's session log lives on the box):
  480 tool calls with no store tools — record: `grep -n '480 tool calls' specs/harness/CHAINED-ROUTINES.md` (G3 run, Cause 1).
- **Write the key file with `printf '%s'`, never `echo`**; `IKIGAI_SESSION_ID` stays literal — the shell must not resolve it at boot.
- **The provider key is a mounted file** (`/run/secrets/harness_provider_key`), never an env var.
- **`npm ci`, never `npm install`**; the SDK pin is exact (`1.5.0`, no `^`) — the JSONL protocol must not move under the container.

## COMMANDS
```bash
cd deploy/harness && npm ci --omit=dev --ignore-scripts && node --test "test/*.test.mjs"
bash deploy/harness/probes/ceiling-timeline.sh    # HARNESS/SESSION/CEILING_MS/CONTAINER env
```
