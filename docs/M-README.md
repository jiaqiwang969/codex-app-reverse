# DDD Mirror Docs (`M-*`)

This repository maintains two parallel documentation tracks under `docs/`:

- `docs/NN-*.md`: reverse-architecture notes (layer-by-layer decomposition).
- `docs/M-NN-*.md`: DDD-style requirements mirror of the same layers.

The `M-*` documents intentionally "re-walk" the reverse-engineering path: for each `docs/NN-*.md`,
we re-check the corresponding artifacts inside `Codex.dmg` / `Codex.app` / `app.asar`, then
translate the result into engineering language using DDD concepts (bounded contexts, ports and
adapters, published language/contracts, policies, invariants).

Non-goals (kept consistent with the main docs):
- Circumventing licensing/authentication, code-signing, integrity checks, or security controls.
- Shipping patched binaries. (This repo is for documentation/understanding.)

## Reading Order

Read `docs/NN-*.md` first (facts + anchors), then `docs/M-NN-*.md` (DDD interpretation).

Global scaffolding:
- `docs/M-00-context-map.md`
- `docs/M-00-ubiquitous-language.md`

## Mirror Template (Per `M-NN`)

Each mirror document should keep the same scope boundary as its source `docs/NN-*.md` while adding
DDD framing.

Recommended sections:
- Sources and traceability
- Bounded context and purpose
- Ubiquitous language additions (link into `docs/M-00-ubiquitous-language.md`)
- Responsibilities (application/domain/infrastructure where relevant)
- Ports and adapters (external systems, platform APIs, IPC/RPC boundaries)
- Commands / events / policies (only where grounded in observed behavior/contracts)
- Invariants and constraints (versioning, integrity, initialization requirements, etc.)
- Observability and reproduction (commands/paths to re-derive facts)
- Open questions (optional, keep short)

## Traceability Rules

- Prefer concrete file paths and anchors already present in `docs/NN-*.md` and the workspace.
- When introducing new observations, include the reproduction command(s) needed to re-check them.
- Avoid inventing aggregates/entities: use "integration DDD" (contexts + contracts + policies)
  unless the source layer clearly supports deeper modeling.

