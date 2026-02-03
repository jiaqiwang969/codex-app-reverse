# Collaboration Modes (`collaborationMode/*`) And How They Affect Turns

This note documents the “collaboration mode” feature in Codex Desktop, which is a first-class
protocol surface in `codex app-server` and influences how turns are executed (prompting + model
settings).

## Protocol Surface

The app-server exposes:
- `collaborationMode/list` -> returns `CollaborationModeMask[]` (preset-like descriptors)
- `turn/start` accepts an optional `collaborationMode` override:
  - “Takes precedence over model, reasoning_effort, and developer instructions if set.”

Schema:
- `docs/_generated/app-server-schema/v2/CollaborationModeListResponse.json`
- `docs/_generated/app-server-schema/v2/TurnStartParams.json`

## Renderer: Feature Gating (Electron vs Extension)

The renderer reads a Statsig experiment: `codex-vsce-collaboration-mode`.

Special-case for Electron:
- `windowType === "electron"` forces:
  - `isCollabWithoutPreset: true`
  - `isCollabWithPreset: false`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2298` (`function useCollaborationModeEnabled() { ... }`)

Implication:
- In this DMG build, collaboration modes are always enabled, but **without** preset-provided model
  / reasoning values (the UI keeps those tied to the user’s current model settings).

## Renderer: Fetching Mode Masks (`collaborationMode/list`)

Hook:
- `useCollaborationModeMasks()`

Behavior:
- calls `appServerManager.listCollaborationModes()` -> `sendRequest("collaborationMode/list", {})`
- builds a map keyed by `mode` and only keeps entries where `mask.mode != null`
- selects a fixed ordered subset of modes:
  - `ORDERD_COLLABORATION_MODE = ["plan", "code"]`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2298` (`function useCollaborationModeMasks() { ... listCollaborationModes ... }`)

## Renderer: Building The Active `CollaborationMode` Object

Hook:
- `useCollaborationMode(conversationId?)`

High-level logic:
- selected mode kind defaults to:
  - `"code"` when `isCollabWithoutPreset` (Electron)
  - otherwise `"custom"`
- builds a list of selectable modes from the masks:
  - `mode` comes from the mask (`plan`/`code`)
  - `developer_instructions` comes from the mask
  - `model` and `reasoning_effort` are:
    - **with preset**: mask values (optionally overridden per-mode by UI overrides)
    - **without preset (Electron)**: always the current model settings

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2298` (`function useCollaborationMode(...) { ... }`)

## How It Flows Into Turn Execution

The renderer’s `startTurn(...)` includes:
- `collaborationMode: <CollaborationMode|null>`
- and when `collaborationMode` is set, it intentionally avoids overriding:
  - `model` (sent as `null`)
  - `effort` (sent as `null`)

This matches the protocol contract that collaboration mode takes precedence.

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`async startTurn(...) { ... collaborationMode ... model:null ... effort:null ... }`)

Related:
- `docs/66-agent-modes-permissions-and-turn-start-overrides.md` (turn overrides and “sticky” semantics)

