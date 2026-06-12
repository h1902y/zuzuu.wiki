# Host guide — Claude Code

**The richest host.** Everything works here.

| Capability | State |
|---|---|
| post-hoc capture | ✅ rich: `session → turn → tool`, real durations, OK/ERROR status |
| live capture | ✅ `SessionStart` / `Stop` / `SessionEnd` hooks |
| guardrails gate | ✅ `PreToolUse` — deny/ask before the tool runs |

## How capture works
Claude Code writes transcripts to `~/.claude/projects/<encoded-cwd>/<sessionId>.jsonl`. `zuzuu capture` parses them — `tool_use` blocks pair with `tool_result` by id, giving exact durations and error status.

## Live mode (`zuzuu enable`)
Writes hooks into `.claude/settings.json` (tagged, idempotent, removable with `zuzuu disable`). Every hook command is wrapped `… || true` — if zuzuu is ever missing, your agent is unaffected. Also adds narrow deny rules so the agent can't read zuzuu's own observability internals (`.zuzuu/.traces/`, `.zuzuu/.live/`) — the faculty folders stay readable.

## Worth knowing
- `Stop` fires **per turn**, not at session end; `SessionEnd` is the real end (with a reason).
- A killed terminal emits nothing — `zuzuu doctor` reconciles it to `abandoned` from the transcript, with the full trace intact.
