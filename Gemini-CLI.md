# Host guide — Gemini CLI

| Capability | State |
|---|---|
| post-hoc capture | ✅ thin: `session → turn` (user prompts) |
| live capture | — |
| guardrails gate | — |

## How capture works
Gemini's `~/.gemini/tmp/<project>/logs.json` is a flat user-prompt timeline — no tool calls (those live in separate checkpoint files, not yet parsed). So Gemini traces show the prompt cadence of a session, without the tool tree.

**Completeness varies by host by design** — same core, thinner adapter where the host logs less. Recovering Gemini tool spans from checkpoints: [#3](https://github.com/h1902y/motorsandsensors/issues/3).
