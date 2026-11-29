# AGENTS.md — `src/bot/`

**Score 11 (13 files, ~4.500 LOC Python = 4.466, `Bot` with 47 methods; git ls-files + wc -l + grep -c def (classe Bot), medido 2026-11-29) — created: distinct domain (the Telegram projection of the DOM, ADR-037 D8).**

## OVERVIEW
The owner's only client: a Telegram bot that speaks MCP or the websocket to the
transport. It never opens a database and it fails closed at every door.

## WHERE TO LOOK
| Item | Where |
|---|---|
| The loop + every command | `main.py` (2.287 L; wc -l, medido 2026-11-29) — `Bot`, `McpClient`; the contract tables `ROUTINES`, `AGENT_ROLES`, `WRITABLE`, `HEAD_FIELDS` at the top; env contract in the module docstring |
| The cadence | `cadence.py` — `Cadence`, `cadence_from_env`, `run_day`, `weekly_cadence_from_env` |
| The harness bridge | `harness_client.py` — `HarnessClient`, `HarnessError` (HTTP to `deploy/harness`) |
| The sync channel | `ws_client.py` — `WebSocketClient` (replay/buffer/no-duplicate) |
| HITL questions | `channel.py` — `Question`, `answer_buttons`, `question_keyboard` |
| Client drafts | `draft.py` — `Draft`, `Drafts` (preview/refresh timers) |
| Rendering | `rich.py` — `chunk_markdown`, `markdown_table`, `report_markdown` (Telegram limits) |
| Routing | `router.py` — `Route`, `callback_data`, `parse_callback` |
| Public addresses | `surfaces.py` — reads `deploy/surfaces.json`; `miniapp_url` |
| The Mini App | `miniapp/` — `create_app`, `validate_init_data` (Starlette) + `index.html` (1.252 L; wc -l, medido 2026-11-29, self-contained) |
| The page gate | `test/miniapp-page.test.mjs` — `node --test`, CI job `src-bot` |

## CONVENTIONS
- **Env is `IKIGAI_*` only**; user-facing strings PT-BR, identifiers English.
- **One vocabulary source:** `router.py` reads the caller's `ROUTINES` — a routine removed from the client cannot keep being routed by a list kept in a second place.
- **The schedule is computed, never persisted:** `next_run(now)` is strictly after `now`, so no restart can deliver a cadence twice.
- **Mini App auth is HMAC_SHA256** over `initData` with the key derived from the bot token (`"WebAppData"`); the freshness window `MAX_AGE_S = 86400` (grep miniapp/__init__.py, medido 2026-11-29) is imposed here (Telegram never expires it). The page reads the credential per request (`fragmentInitData()`), never captured at load. Routing key `tg:<user_id>` — the same as the chat.
- **The bot is ruff-only in CI** (the `src-bot` matrix entry, `src/ruff.toml`); its Python tests live in `src/ikigai/tests/transport/`.

## ANTI-PATTERNS
- **Never give the bot a DSN.** A fallback to the database "would be a second writer waiting to happen" — only `db/api/ws/sync/write` hold `IKIGAI_STORE_DSN`.
- **Empty or missing allowlist stops the bot**; a malformed `IKIGAI_CADENCE_AT` raises — a cadence that never fires and one never configured must not look identical.
- **An unreadable/malformed surfaces table yields NO address**, never a guess.
- **The option text never travels in the button** — Telegram's 64-byte callback limit fails silently.
- **No seventh tool:** `ask` lives on the harness's owner MCP, not on the api.

## COMMANDS
```bash
python -m src.bot.main                        # the bot (entry: main.py)
cd src/bot && node --test "test/*.test.mjs"   # the Mini App page gate
cd src/ikigai && poetry run pytest tests/transport -v
```
