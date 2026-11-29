# AGENTS.md — `strategics/`

**Created by driver mandate + distinct domain (the loader's input contract).** Matrix score is low (9 ficheiros rastreados, 2.166 LOC, 0% code; base index: git ls-files + wc -l -z + grep -c '.py', medido 2026-11-29) — but this is the only prose tree with a code consumer, and its conventions are non-derivable, like `specs/`.

## OVERVIEW
The PT-BR strategic prose: the human-owned planning corpus that
`src/ikigai/src/strategics/loader.py` reads (read-only) into `StrategicDoc`
models. The ROADMAP gate (G2/B9) is `load_strategics(<raiz real>)` returning
**9 documents / 95.169 chars** (base: len(load_strategics().index), o index do loader — não wc -c bruto dos ficheiros; loader real, medido 2026-11-29).

## WHERE TO LOOK
| Item | Where |
|---|---|
| The 5-level hierarchy | `Hierarquia de Objetivos.md` — Sonhos → Objetivos → Metas → Tarefas → Atividades (reconciled T-15.3, 2026-09-13) |
| The progressive index | `00-ÍNDICE-PROGRESSIVO.md` |
| The loader | `src/ikigai/src/strategics/loader.py` — filters `*.md` whose frontmatter `tags` contains `"strategic"` |
| The loader gate | `src/ikigai/tests/test_strategics_loader.py` |
| The vendored engine | `planning-with-files/` — a third-party fork with its own `.git/`, UNTRACKED here |

## CONVENTIONS
- **Frontmatter `tags: [strategic]` is the loader's filter** — a doc without it is invisible to the code, however central to the prose.
- **Names carry real spaces and accents** (`Análise (Tático e Operacional).md`, `Planejamento (Estratégico e Tático).md`) — these are real paths, not artifacts; quote them in shell.
- **The cycle is 45 business days; the onda is 3 weeks / 15 business days** — the prose's own cadence vocabulary, mapped to the DOM kinds by the interpretability contract (`docs/plans/2026-11-25-interpretability-contract.md`).
- **Pre-ADR-037 blocks coexist with the current DOM:** every doc carries a "Central Engine planning-with-files v3.1.3" block (`git pull` monthly in the fork); the two largest carry a "LangGraph Dev Runtime" block (`make install && make dev`, Studio `:2024`). That runtime is retired from the published tree — the blocks are prose history, not a live dependency.

## ANTI-PATTERNS
- **Append-only — never delete or prune `strategics/`** (root rule); retire a doc with a successor, not a delete.
- **Never commit the fork's contents.** `planning-with-files/` is vendored with its own `.git/` — untracked here by design; a drift test holds the boundary.
- **No code writes here.** The loader is read-only; the store is canonical (ADR-037 D4) — the prose is input, never a write target.
- **`strategy` is not a store kind.** The strategic layer lives in this prose; the DOM's ten kinds do not include it — never invent it in a payload.

## COMMANDS
```bash
cd src/ikigai && poetry run pytest tests/test_strategics_loader.py -v
cd strategics/planning-with-files && git pull   # the fork's own monthly policy
```
