# Host guide — Codex

| Capability | State |
|---|---|
| post-hoc capture | ✅ rich: `session → turn → tool` with real durations |
| live capture | ✅ hooks (`SessionStart` · `Stop`) — **interactive only** |
| guardrails gate | ✅ `PreToolUse` — **interactive only** |

## Enable live capture + the gate
```bash
zuzuu enable --host codex      # writes repo-local .codex/hooks.json
zuzuu disable --host codex     # removes only zuzuu's hook entries
```
On first run, Codex asks you to trust the hooks — accept (or `/hooks` → trust). Generated `.codex/hooks.json` is git-ignored.

### ⚠️ Interactive only
`codex exec` (headless) fires **no hooks and no `notify`** (verified, v0.138.0) — so live capture + the gate work only when you run Codex **interactively** (`codex`). Headless Codex still works with post-hoc `zuzuu capture`. This fits zuzuu's interactive-first stance, so it's a scope note, not a limitation in practice.

## How capture works
Codex writes rollout files to `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl` — `{timestamp, type, payload}` lines; the hook payload's `transcript_path` points straight at the current rollout, which the adapter parses directly. Tool calls (`function_call`) pair with results (`function_call_output`) by `call_id`. Codex emits no clean session-end (`Stop` is per-turn, like Claude), so killed sessions are reconciled by `zuzuu doctor` from the rollout on disk.

## Worth knowing
- Turns are read from `event_msg/user_message` — the clean prompt text (raw message items carry injected environment/permissions noise).
- The gate uses the **same `hookSpecificOutput` block schema as Claude Code** (`{permissionDecision:"deny", permissionDecisionReason}`); reliable for the `Bash` shell tool — verified end-to-end blocking a gated read. Error modeling for tool spans: [#7](https://github.com/h1902y/zuzuu/issues/7).
