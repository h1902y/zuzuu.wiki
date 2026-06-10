# Host guide — OpenCode

| Capability | State |
|---|---|
| post-hoc capture | ✅ rich: `session → turn → tool` with durations + status |
| live capture | ✅ plugin (`mns enable --host opencode`) |
| guardrails gate | ⏳ next ([#2](https://github.com/h1902y/motorsandsensors/issues/2)) |

## How capture works
OpenCode (≥1.16) stores sessions in SQLite (`~/.local/share/opencode/opencode.db`). mns reads it via Node's built-in `node:sqlite` — still zero dependencies. Tool parts carry `state.time.start/end` and status, so spans get real durations and errors.

## Live mode
`mns enable --host opencode` drops a plugin in `.opencode/plugin/mns.js` that fires on `session.created` / `session.idle` — try-wrapped and detached, it can never break OpenCode. `mns disable --host opencode` removes it.

## Worth knowing
- `session.idle` is **per-turn** (like Claude's `Stop`); `session.deleted` only fires on deletion. So OpenCode has the same no-clean-end shape as Claude — `mns doctor` reconciles.
- Requires Node ≥ 22 for the SQLite reader.
