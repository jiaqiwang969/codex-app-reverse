# M-01 Disk Image (Codex.dmg) - DDD Requirements Mirror

This document mirrors `docs/01-dmg.md` while re-walking the same discovery path against the
workspace artifacts, then translating the results into DDD-style engineering language.

## Sources and traceability

Primary source notes:
- `docs/01-dmg.md`

Reproduction commands (run from repo root):
```bash
hdiutil imageinfo Codex.dmg
hdiutil attach -nobrowse -readonly Codex.dmg
ls -la "/Volumes/Codex Installer 1"
```

## Bounded context and purpose

Bounded context: Distribution & Installation (macOS DMG)

Purpose:
- Deliver a user-installable macOS artifact as a single file (`Codex.dmg`).
- Provide a conventional "drag-install" UX by exposing an `.app` bundle and an `Applications`
  link on the mounted volume.

In DDD terms, this context is *not* part of the runtime domain; it is a packaging/deployment
boundary that produces the deployment unit executed by macOS (`Codex.app`).

See:
- `docs/M-00-context-map.md` (context map, incremental)
- `docs/M-00-ubiquitous-language.md` (canonical terms)

## Observed facts (validated)

### Distribution artifact characteristics

From `hdiutil imageinfo Codex.dmg` (re-check, local environment):
- Format: `UDZO` (compressed, read-only)
- Encrypted: `false`
- Partition scheme: GUID; includes an HFS+ filesystem partition

Interpretation (requirements-level):
- The distribution artifact is *immutable* for end-users during installation (read-only mount),
  which constrains any install-time mutation to occur via copying `Codex.app` out of the mounted
  volume rather than in-place modification.

### Mounted volume contract

From `hdiutil attach -nobrowse -readonly Codex.dmg` (re-check, local environment):
- An HFS volume is attached and mounted at an OS-chosen path under `/Volumes`.
- In this workspace, the observed mount point is `/Volumes/Codex Installer 1`.

Requirement note:
- The mount point name/path is observational and should be treated as *environment-dependent*.
  Any automation must discover it rather than hard-coding it.

### Top-level contents (install UX)

From `ls -la "/Volumes/Codex Installer 1"` (re-check, local environment):
- `Codex.app` (the deployment unit delivered to users)
- `Applications -> /Applications` (symlink enabling drag-install UX)
- Finder/UX metadata (e.g., `.background/`, `.VolumeIcon.icns`, `.DS_Store`)

## Responsibilities (engineering language)

This context is responsible for:
- Packaging the Desktop App deployment unit (`Codex.app`) into a macOS-native distribution
  container (`Codex.dmg`).
- Providing an install workflow affordance (an `Applications` symlink) consistent with common
  macOS drag-install patterns.
- Preserving immutability/integrity properties implied by a read-only disk image format.

Out of scope for this context:
- The runtime behavior of the app (Electron, IPC, app-server protocol).
- Updates, telemetry, auth, and other runtime flows.

## Ports and adapters (integration points)

Primary ports:
- "Attach/mount disk image" capability provided by macOS (invoked via `hdiutil` or Finder).
- Filesystem copy semantics to install the `.app` bundle into `/Applications`.

Adapters (typical implementations):
- CLI adapter: `hdiutil` (used for deterministic inspection/mounting).
- GUI adapter: Finder/Drag-and-drop.

## Policies, commands, and events (install-time only)

Command (user-driven):
- Install: copy `Codex.app` from mounted volume into `/Applications`.

Event (OS/user observable):
- DiskImageAttached: the OS creates a mounted volume for the DMG.
- AppBundleCopied: the `.app` bundle is copied into the Applications directory.

Note: These are installation-level events, not runtime domain events.

## Invariants and constraints

- The DMG is treated as read-only when mounted for installation (`-readonly`), aligning with the
  expectation that users do not modify the mounted contents.
- The DMG top-level contents must include exactly the artifacts required for drag-install UX:
  `Codex.app` and an `Applications` symlink.

## Open questions

- None for this layer.
