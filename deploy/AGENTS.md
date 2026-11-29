# AGENTS.md — `deploy/`

**Score 13 (34 tracked files; git ls-files deploy, medido 2026-11-29) — created: distinct domain (the deployment IS the product's runtime).**

## OVERVIEW
This repo is the deployment. `compose.yml` (679 L; wc -l, medido 2026-11-29) declares **7 services** (grep -cE '^  (db|api|ws|sync|write|bot|harness):' compose.yml, medido 2026-11-29):
`api ws sync write bot` off the Python image (`Dockerfile`), `db` off
`pgvector/pgvector:pg16`, plus `harness` off its own Node image
(`harness/Dockerfile`, ADR-037 D7). The agent's runtime lives here, OUTSIDE
`src/` — `src/` never imports it.

## WHERE TO LOOK
| Item | Where |
|---|---|
| The stack | `compose.yml` — 7 services (grep -cE '^  (db\|api\|ws\|sync\|write\|bot\|harness):' compose.yml, medido 2026-11-29) + secrets + volumes; 398/679 comment lines ~59% (grep -c '^ *#' + wc -l, medido 2026-11-29) |
| The Python image | `Dockerfile` — `poetry install --only main`; the dev group never enters |
| Public routes | `surfaces.json` + `apply-surfaces.sh` (called by the deploy workflow) |
| Backup / restore | `backup.sh` (cron 04:30; grep '30 4' backup.sh, medido 2026-11-29) · `restore.sh --list / --snapshot` |
| The owner's chat id | `bot-allowlist.sh [--write]` (contract C-4) |
| VPS probes | `probes/night-arrow.sh` · `probes/vault-arrow.sh` — exit non-zero on a false fact |
| The agent runtime | `harness/` — its own AGENTS.md |
| Runtime registry | `runtimes.json` — the providers/models the harness may route to |

## CONVENTIONS
- **Only `type=sha` tags** — no `latest`, no branch tag; the server never builds the image it runs; `docker compose pull` is NOT used (GHCR denies its manifest HEADs).
- **Secrets are mounted files, never env** — an env entry leaks through `docker inspect` and `/proc/1/environ`. `deploy/secrets/` and `.env` are gitignored.
- **Vault mounts are `:ro` everywhere**; the `write` service's mount is THE ONLY read-write mount in the deployment. The writer commits locally and NEVER pushes.
- **The DSN stops at the data plane:** only `db/api/ws/sync/write` hold `IKIGAI_STORE_DSN`; bot and harness never get one.
- **A probe is a gate, not a report:** `probes/*.sh` exit non-zero when a fact is false (the harness's `probes/ceiling-timeline.sh` is the exception — a measurement whose gate lives in `specs/harness/CHAINED-ROUTINES.md` §11).
- **The deployment is the VPS.** The box runs the compose; the operator scripts under root `scripts/` are NOT published (owner's disk + box) — a fresh clone carries the service, not the way to operate it.
- **The api binds the loopback.** The harness reaches the transport through an SSH tunnel; the store is not reachable from outside at all.
- **The README and Dockerfile headers are the stale end.** `README.md` says "six containers" and its table omits `write`; `Dockerfile` says "ONE image, THREE roles" while **5** services share it (grep -c 'dockerfile: deploy/Dockerfile' compose.yml, medido 2026-11-29). `compose.yml` is the truth.

## ANTI-PATTERNS
- **`tailscale funnel --bg <port>` without `--https` is FORBIDDEN** (it seized the 443 host and took the MCP api down); **`funnel reset` is FORBIDDEN** (wipes every route). `apply-surfaces.sh` always passes `--https --set-path` and photographs the config before/after.
- **443 is never declared** in `surfaces.json` — the host is shared; a missing/malformed table yields NO address (fail closed). `test_published_surface.py` (37 guards; pytest --collect-only -q, medido 2026-11-29) holds this.
- **The db block is labelled `-- durability: DO NOT TOUCH`.** The zones volume is regenerated, never committed.
- **`backup.sh` fails loudly** — non-zero when unconfigured; the node_exporter metric is a courtesy, never a condition; the environment is READ, never sourced.
- **The deploy script downloads nothing** (a 504 CDN once killed a healthy deploy), rides a `DEPLOY_SCRIPT` heredoc starting `set -eu`, and never hangs on a password prompt.

## COMMANDS
```bash
cd deploy && docker compose up -d --build
cd deploy && docker compose exec api python -m src.contracts.migrations.apply up
cd deploy && docker compose exec api python -m src.transport.healthcheck
cd deploy && docker compose exec sync python -m src.transport.healthcheck --store-only
bash deploy/probes/night-arrow.sh [YYYY-MM-DD]     # on the VPS, stack up
```
