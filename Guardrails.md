# Guardrails — enforced, not advisory

Declarative rules evaluated **on every tool call** before it runs, installed by `mns enable`. The same host-agnostic engine runs on **all five hosts** — Claude Code (`PreToolUse`), Gemini CLI (`BeforeTool`), Codex (`PreToolUse`, interactive only), OpenCode (plugin `tool.execute.before`), and pi (extension `tool_call`) — only the per-host block-response format differs.

## Rules
`agent/guardrails/rules.json`:
```json
{
  "version": 1,
  "rules": [
    { "id": "no-root-wipe",  "action": "deny", "tool": "Bash", "pattern": "rm\\s+-[a-z]*r[a-z]*\\s+/(\\s|$)", "reason": "destructive delete at filesystem root" },
    { "id": "no-secret-reads", "action": "deny", "tool": "*", "pattern": "\\.env(\\.|\\b)|id_rsa|\\.pem\\b", "reason": "secret material should not enter the context" },
    { "id": "confirm-force-push", "action": "ask", "tool": "Bash", "pattern": "git\\b.*\\bpush\\b.*--force", "reason": "force-push rewrites shared history" }
  ]
}
```
- `action`: `deny` (block, with your reason shown to the agent) · `ask` (escalate to the human permission prompt) · `allow`
- `tool`: exact tool name or `*`; `pattern`: regex over the tool's input
- **Severity wins**: deny > ask > allow — rule order can never silently disarm a deny
- Edit, commit, done — rules are plain data, versioned in git

## Design guarantees
- **Fail-open:** a malformed rule, bad regex, or missing file blocks **nothing** — a guardrail bug must never break your agent. Errors mean the host's normal permission flow applies. (On OpenCode/pi the gate runs in-host: the block throw/`{block}` is computed structurally, so an engine or spawn error can never be mistaken for a deny.)
- **Observed:** every matched decision is logged (`agent/.live/guardrails-<session>.jsonl`) — the safety trail joins the trace.
- The gate exits 0 always; silence = no opinion.

## Per-host block format
| Host | How a `deny` blocks |
|---|---|
| Claude Code, Codex | `hookSpecificOutput:{permissionDecision:"deny"}` (Codex interactive-only) |
| Gemini CLI | `{decision:"deny",reason}` |
| OpenCode | plugin **throws** from `tool.execute.before` |
| pi | extension returns `{block:true,reason}` from `tool_call` |

**`ask`:** native human prompt on Claude Code; on the others `ask` **defers** to the host's own permission flow (only `deny` hard-blocks). The full inspector pipeline (PII/redaction/rewrite) is still [design](https://github.com/h1902y/motorsandsensors/issues/17).
