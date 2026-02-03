# M-08 Storage and Configuration - DDD Requirements Mirror

This document mirrors `docs/08-storage-config.md` while re-walking the same discovery path against
the extracted Desktop Shell bundle, then translating the findings into DDD-style engineering
language focused on persistence boundaries and configuration contracts.

## Sources and traceability

Primary source notes:
- `docs/08-storage-config.md`

Primary implementation artifact (Desktop Shell main process bundle):
- `codex_app_asar/.vite/build/main.js`

Reproduction commands (selected):
```bash
# CODEX_HOME resolution in the main bundle
python - <<'PY'
from pathlib import Path
p = Path("codex_app_asar/.vite/build/main.js")
lines = p.read_text(encoding="utf-8", errors="replace").splitlines()
needle = "process.env.CODEX_HOME"
for i, line in enumerate(lines, 1):
  if needle in line:
    j = line.index(needle)
    print(f"{p}:{i}: ...{line[max(0, j-80):j+len(needle)+120]}...")
    break
PY

# Global state base filename and per-host store construction
python - <<'PY'
from pathlib import Path
p = Path("codex_app_asar/.vite/build/main.js")
lines = p.read_text(encoding="utf-8", errors="replace").splitlines()
needle = 'Ile=".codex-global-state.json"'
for i, line in enumerate(lines, 1):
  if needle in line:
    j = line.index(needle)
    print(f"{p}:{i}: ...{line[max(0, j-120):j+len(needle)+200]}...")
    break
PY

# Host-scoped global state filename derivation (hash insertion)
python - <<'PY'
from pathlib import Path
p = Path("codex_app_asar/.vite/build/main.js")
line = p.read_text(encoding="utf-8", errors="replace").splitlines()[426]  # line 427 (1-based)
for needle in ["function OK", "function NK", "function kK", "function MK", "class qF"]:
  idx = line.find(needle)
  if idx != -1:
    print(needle + ": " + line[idx:idx+260])
PY

# SQLite database naming + directory placement under CODEX_HOME
python - <<'PY'
from pathlib import Path
p = Path("codex_app_asar/.vite/build/main.js")
line = p.read_text(encoding="utf-8", errors="replace").splitlines()[36]  # line 37 (1-based)
idx = line.find("function _H")
print(f"{p}:37: " + line[idx:idx+260])
PY

# Automations TOML path derivation under CODEX_HOME
python - <<'PY'
from pathlib import Path
p = Path("codex_app_asar/.vite/build/main.js")
lines = p.read_text(encoding="utf-8", errors="replace").splitlines()
needle = 'VE="automation.toml"'
for i, line in enumerate(lines, 1):
  if needle in line:
    j = line.index(needle)
    print(f"{p}:{i}: ...{line[max(0, j-120):j+len(needle)+220]}...")
    break
PY
```

## Bounded context and purpose

Bounded context: Local State and Configuration (CODEX_HOME persistence boundary)

Purpose:
- Define the host-local persistence boundary rooted at CODEX_HOME.
- Partition desktop-owned state into distinct persistence mechanisms:
  - JSON key/value global state (host-scoped),
  - SQLite database (structured operational state),
  - File-backed automation definitions (TOML).
- Provide consistent path derivation rules that both local and multi-host (SSH) modes can rely on.

DDD framing:
- This is a supporting/infrastructure context used by the Desktop Shell (and indirectly by other
  runtime contexts). Its "model" is primarily contracts and policies around storage locations,
  partitioning, and defaulting rather than business entities.

## Observed facts (validated)

### CODEX_HOME resolution (root of on-disk state)

The Desktop Shell resolves a CODEX_HOME root for:
- local host state, and
- certain remote-host helper operations (SSH).

Local host resolution:
- `process.env.CODEX_HOME ?? <homedir>/.codex`

Windows nuance (policy-driven):
- some call sites can request `preferWsl: true`; when on Windows the Desktop Shell attempts to
  resolve CODEX_HOME from WSL first, otherwise it falls back to the host home directory.

Remote SSH resolution (helper):
- the Desktop Shell can resolve *remote* CODEX_HOME by executing a remote shell command over the
  host config’s `terminal_command`:
  - `sh -lc 'if [ -n "$CODEX_HOME" ]; then printf "%s" "$CODEX_HOME"; else printf "%s" "$HOME/.codex"; fi'`
  - timeout ~10s; cached with a long TTL (~24h) to avoid repeated SSH calls

Source: `codex_app_asar/.vite/build/main.js:35` (log tags `[resolveCodexHome]` and
`[resolveRemoteSshCodexHome]`).

Requirements interpretation:
- CODEX_HOME is the single root for host-local Codex state, even though the product is a desktop
  application.

### Global state file (desktop-owned JSON, host-scoped)

The Desktop Shell defines a base filename constant:
- `.codex-global-state.json`

And constructs the base path as:
- `path.join(CODEX_HOME, ".codex-global-state.json")`

Source: `codex_app_asar/.vite/build/main.js:552` (see `Ile=".codex-global-state.json"` and `vB=...`).

#### Host partitioning rule (hash suffix for non-local hosts)

The Desktop Shell derives a host-scoped global state file path via:
- `MK(basePath, hostId)` which returns:
  - `basePath` when `hostId` is missing or equals the local host id,
  - otherwise `kK(basePath, hostId)` (hash insertion).

Hash insertion behavior:
- `NK(hostId)` computes `sha256(hostId)` -> base64 -> base64url -> take the last 8 chars.
- `kK(path, hostId)` inserts `.NK(hostId)` before the file extension.

Source: `codex_app_asar/.vite/build/main.js:427` (`function OK`, `function NK`, `function kK`, `function MK`, `class qF`).

Resulting file naming scheme (requirements-level):
- Local host: `${CODEX_HOME}/.codex-global-state.json`
- Non-local host: `${CODEX_HOME}/.codex-global-state.<8-char-hash>.json`

DDD interpretation:
- This is a partitioning policy that prevents cross-host state collisions within a single
  CODEX_HOME root while keeping the on-disk representation opaque (hash) and stable for a given
  hostId.

### SQLite database (structured operational state)

The Desktop Shell creates a sqlite directory under CODEX_HOME:
- `${CODEX_HOME}/sqlite/` (created recursively at runtime)

Database filename is derived by `_H()`:
- `codex.db` for "prod"/production
- `codex-dev.db` otherwise (development)

Source: `codex_app_asar/.vite/build/main.js:37` (`function _H`, `ae.join(n,"sqlite")`, `be.mkdirSync(..., {recursive: true})`).

The same bundle includes schema migrations and tables for:
- `inbox_items`
- `automations`
- `automation_runs`

Source: `codex_app_asar/.vite/build/main.js:37` (within `bH(...)` migration list).

DDD interpretation:
- This store holds structured, queryable state that benefits from relational indexing and
  migrations (e.g., inbox and automation run history).

### Automations on disk (TOML)

The Desktop Shell defines:
- `XW="automations"` (directory under CODEX_HOME)
- `VE="automation.toml"` (per-automation TOML file)

And derives:
- `${CODEX_HOME}/automations/<id>/automation.toml`

Source: `codex_app_asar/.vite/build/main.js:286` (see `GE()`, `tF(id)`, `nF(id)`).

DDD interpretation:
- Automations have a file-backed representation suitable for portable, human-readable
  configuration, distinct from (but coexisting with) the sqlite representation.

## Responsibilities (engineering language)

This bounded context is responsible for:
- Resolving the persistence root (CODEX_HOME) deterministically.
- Providing host-scoped persistence for desktop settings/state via a JSON store (hash-partitioned
  by hostId for non-local hosts).
- Providing a relational store for operational state via sqlite (with migrations).
- Providing a file-backed automation definition format (TOML) under a stable directory structure.

## Ports and adapters (integration points)

Ports:
- Filesystem port rooted at CODEX_HOME (read/write directories and files).
- Host identity port (hostId string) used for state partitioning.
- Embedded database port (sqlite) used for structured state.

Adapters (as implemented in the Desktop Shell):
- JSON global state adapter: file-backed map persisted to `.codex-global-state*.json`.
- SQLite adapter: `better-sqlite3` with migrations and named tables.
- TOML automation adapter: `${CODEX_HOME}/automations/<id>/automation.toml`.

## Policies, commands, and events (persistence-level)

Policies:
- Partitioning policy for global state: non-local host ids map to a hashed filename variant.
- Environment policy for sqlite DB name: build flavor / NODE_ENV chooses `codex.db` vs `codex-dev.db`.
- Dual persistence policy for automations: automation definitions exist as TOML in addition to DB
  rows (relationship details clarified in later layers).

Commands/events (conceptual):
- InitializeStorageRoot (resolve CODEX_HOME and ensure subdirectories exist).
- PersistGlobalState (write JSON file when settings change).
- MigrateDatabase (apply sqlite migrations on startup).
- Read/WriteAutomationToml (manage on-disk automation definitions).

## Invariants and constraints

- CODEX_HOME is the root of desktop-owned persistence.
- Global state files must not collide across hosts sharing the same CODEX_HOME; the hash suffix
  scheme enforces this for non-local hosts.
- The sqlite directory is created under CODEX_HOME and the DB filename is environment-dependent.
- The automations directory structure under CODEX_HOME is stable and derivable from an automation id.

## Open questions

- Source of truth for automations: how TOML files and sqlite `automations` rows are reconciled
  (import/export, conflict resolution, and update ordering).
