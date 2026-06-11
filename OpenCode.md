# Host guide — OpenCode

> **OpenCode is also zuzuu's bundled default host.** `zuzuu code` ([[Getting Started|Getting-Started]]) installs + wires + launches it in one command — the fastest way to a faculty-equipped agent if you don't already run one.

| Capability | State |
|---|---|
| post-hoc capture | ✅ rich: `session → turn → tool` with durations + status |
| live capture | ✅ plugin (`zuzuu enable --host opencode`) |
| guardrails gate | ✅ plugin `tool.execute.before` (throws to block) |

## How capture works
OpenCode (≥1.16) stores sessions in SQLite (`~/.local/share/opencode/opencode.db`). zuzuu reads it via Node's built-in `node:sqlite` — still zero dependencies. Tool parts carry `state.time.start/end` and status, so spans get real durations and errors.

## Enable live capture + the gate
```bash
zuzuu enable --host opencode      # writes .opencode/plugins/mns.js
zuzuu disable --host opencode     # removes it
```
The plugin (in `.opencode/plugins/`, the documented default — a legacy singular `.opencode/plugin/` is migrated automatically) does two things, both try-wrapped/fail-open so they can never break OpenCode:
- **Capture** — fires on `session.created` / `session.idle` / `session.deleted` (detached, fire-and-forget) → re-parses the session.
- **Gate** — `tool.execute.before` runs the shared zuzuu guardrails engine and **throws** on a `deny`, which blocks the tool; OpenCode surfaces the reason. Verified end-to-end (a gated `read` was blocked with *"guardrail block-notes: notes are gated"*).

## The gate, precisely
`tool.execute.before(input, output)` — `input.tool` is the tool name, `input.sessionID` the session, and the tool's args are on **`output.args`**. zuzuu blocks by throwing; the throw is structural (only an intentional `deny` throws — any engine/spawn error fails open and the tool proceeds). `ask`-action rules **defer** to OpenCode's own permission flow (the `permission.ask` hook doesn't fire for auto-allowed tools, so it isn't relied on as the gate). See [[Guardrails]].

## Worth knowing
- `session.idle` is **per-turn** (like Claude's `Stop`); `session.deleted` only fires on deletion. Same no-clean-end shape as Claude — `zuzuu doctor` reconciles. `properties.sessionID` is present on every session event.
- Requires Node ≥ 22 for the SQLite reader.
