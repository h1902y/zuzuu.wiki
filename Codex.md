# Host guide — Codex

| Capability | State |
|---|---|
| post-hoc capture | ✅ rich: `session → turn → tool` with real durations |
| live capture | — (post-hoc only today) |
| guardrails gate | — |

## How capture works
Codex writes rollout files to `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl` — `{timestamp, type, payload}` lines. Tool calls (`function_call`) pair with results (`function_call_output`) by `call_id`.

## Worth knowing
- Turns are read from `event_msg/user_message` — the clean prompt text (the raw message items carry injected environment/permissions noise).
- Codex output carries no explicit per-tool error flag yet, so tool spans read OK — error modeling tracked in [#7](https://github.com/h1902y/motorsandsensors/issues/7).
