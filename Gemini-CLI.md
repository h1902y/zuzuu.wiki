# Host guide — Gemini CLI

| Capability | State |
|---|---|
| post-hoc capture | ✅ thin: `session → turn` (user prompts) |
| live capture | ✅ hooks (`SessionStart` · `AfterAgent` · `SessionEnd`) |
| guardrails gate | ✅ `BeforeTool` → blocks via `{decision:"deny"}` |

## Enable live capture + the gate
```bash
mns enable --host gemini-cli      # writes project .gemini/settings.json hooks
mns disable --host gemini-cli     # removes only mns's hook entries
```
Hooks fire in **both** interactive and headless (`gemini -p`) mode, and **project-level `.gemini/settings.json` is honored** (no global config needed). Each hook command is wrapped to always exit 0 — it can never break your agent. Generated `.gemini/settings.json` is git-ignored.

## How capture works
Gemini's `~/.gemini/tmp/<project>/logs.json` is a flat user-prompt timeline — no tool calls (those live in separate `chats/` checkpoint files, not yet parsed). So Gemini traces show the prompt cadence of a session, without the tool tree. Live capture re-parses that log on each `AfterAgent` (turn) and `SessionEnd`; Gemini emits a **clean `SessionEnd`**, so sessions close cleanly (no staleness reconcile needed).

**Completeness varies by host by design** — same core, thinner adapter where the host logs less. The *hook surface* is now full (capture + gate); the *transcript richness* is the remaining gap. Recovering Gemini tool spans from checkpoints: [#3](https://github.com/h1902y/motorsandsensors/issues/3).

## The gate
A denied tool call (per `agent/guardrails/rules.json`) is blocked before it runs and the agent is told why — verified end-to-end: a gated `read_file` returned *"blocked by an mns guardrail."* Gemini has no "ask" decision, so `ask`-action rules defer to Gemini's own approval prompt; only `deny` hard-blocks. See [[Guardrails]].
