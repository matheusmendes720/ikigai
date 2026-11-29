# AGENTS.md — `src/ikigai/src/`

**Canonical scope (ADR-037).**

## OVERVIEW

This directory held the whole IKIGAI agent runtime until the ADR-037 cut
(`src/ikigai/AGENTS.md` carries that history). What remains here is the
**strategics loader** (3 módulos; find src/ikigai/src -name '*.py', medido
2026-11-29) — the read-only bridge to the PT-BR prose (`strategics/*.md`).

## STRUCTURE

```text
src/ikigai/src/strategics/
├── __init__.py
├── frontmatter_compat.py   # the YAML frontmatter shim (self-contained)
└── loader.py               # loads strategics/*.md — NEVER writes
```

## WHERE TO LOOK

| Task | Location |
|---|---|
| Load strategic prose | `strategics/loader.py` |
| Serve the agent surface over MCP | `src/transport/mcp_server.py` (canonical transport, ADR-011) |

## THE PROSE IT READS

`strategics/` is the owner's PT-BR planning corpus — 9 ficheiros rastreados
(git ls-files, medido 2026-11-29), the ONLY prose tree with a code consumer.
The prose carries no card of its own; its input contract is here.

| Item | Where |
|---|---|
| The 5-level hierarchy | `Hierarquia de Objetivos.md` — Sonhos → Objetivos → Metas → Tarefas → Atividades (reconciled T-15.3, 2026-09-13); real names, spaces and accents — quote them in shell |
| The progressive index | `00-ÍNDICE-PROGRESSIVO.md` |
| The vendored engine | `planning-with-files/` — a third-party fork with its own `.git/`, never published here |

- **Frontmatter `tags: [strategic]` is the loader's filter** — a doc without
  it is invisible to the code, however central to the prose.
- **The ROADMAP gate (G2/B9)** is `load_strategics(<raiz real>)` returning
  **9 documents / 95.169 chars** (base: len(load_strategics().index) — the
  loader's own index, not `wc -c` of the files; medido 2026-11-29).
- **The cycle is 45 business days; the onda is 3 weeks / 15 business days** —
  the prose's cadence vocabulary, mapped to the DOM kinds by the interpretability
  contract (`docs/plans/2026-11-25-interpretability-contract.md`).
- **Pre-ADR-037 blocks coexist with the current DOM** — every doc carries a
  "Central Engine planning-with-files v3.1.3" block; that runtime is retired:
  prose history, not a dependency.

## CONVENTIONS

- The Poetry project installs a **top-level** package name from this directory
  (currently `strategics`) — imports read `from strategics.loader import ...`.
- The loader is **read-only**: it never writes to `strategics/`, the vault, or
  any data file.
- The agent layer is planner-only per ADR-013 — no PAV math, no scoring tools.
- The frontmatter shim is **self-contained** on purpose: it imports nothing
  but PyYAML — the tree it used to live in (`sys_ikigai/vault/`) is
  unpublished, so importing from there would break the package.

## ANTI-PATTERNS

- **Do not re-add an agent harness under this directory.** The canonical MCP
  surface is `src/transport/mcp_server.py`; the retired harness is gone.
- **Do not import from an unpublished tree.** Nothing under this directory
  may import `sys_ikigai` or `src.mesh` — a fresh clone does not have them.
- Do not import this directory as `src.ikigai.src.*` from production code —
  the installed import identity is the bare top-level name.
- **Never write a card into `strategics/`** — the loader indexes every
  `strategics/*.md` as published prose, so a guide there fails the loader gate
  (`tests/test_strategics_loader.py`). This card owns that contract.

## COMMANDS

```bash
cd src/ikigai && poetry run pytest -m "not e2e" -q
cd src/ikigai && poetry run pytest tests/test_strategics_loader.py -v
```
