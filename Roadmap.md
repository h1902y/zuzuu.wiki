# Roadmap — the 5 + 3 map

Live tracking: [issues](https://github.com/h1902y/motorsandsensors/issues) · [milestones](https://github.com/h1902y/motorsandsensors/milestones) · [board](https://github.com/users/h1902y/projects/1). Each faculty/component has an **epic** with its phased checklist.

## Five faculties (we build these)

| Faculty | Epic | Phase 1 | Phase 2 | Phase 3 (designed) |
|---|---|---|---|---|
| **Knowledge** — what's TRUE | [#13](https://github.com/h1902y/motorsandsensors/issues/13) | entity resolution v1 → `knowledge/` ([#6](https://github.com/h1902y/motorsandsensors/issues/6), **v0.2**) | knowledge-ops eval lens | relational → graph → vector substrate ladder |
| **Memory** — what HAPPENED | [#14](https://github.com/h1902y/motorsandsensors/issues/14) | session distiller (trace → curated entry) | recall serving | reflection: episodes → semantic candidates |
| **Actions** — how to DO | [#15](https://github.com/h1902y/motorsandsensors/issues/15) | runbook serving proof | trace-mined action candidates | schema-assist → crystallization (typed DAG) |
| **Instructions** — who to BE | [#16](https://github.com/h1902y/motorsandsensors/issues/16) | serving proof ([#1](https://github.com/h1902y/motorsandsensors/issues/1)) | instructions mining from traces | generation pinning (rollback = flip pointer) |
| **Guardrails** — what NOT to do | [#17](https://github.com/h1902y/motorsandsensors/issues/17) | ✅ gate on Claude · Gemini · Codex (interactive) · OpenCode port ([#2](https://github.com/h1902y/motorsandsensors/issues/2)) | decisions → GUARDRAIL trace spans | inspector pipeline v2 (PII/redaction/rewrite) |

## Three host-anatomy components (we observe & steer, never own)

| Component | Epic | Our surfaces |
|---|---|---|
| **Cognition** (the loop) | [#18](https://github.com/h1902y/motorsandsensors/issues/18) | versioned instruction blocks ✓ · subagent trace nesting · MCP serving |
| **Model** (the engine) | [#19](https://github.com/h1902y/motorsandsensors/issues/19) | token/cost extraction → spans + `mns status` |
| **Workspace** (the arena) | [#20](https://github.com/h1902y/motorsandsensors/issues/20) | git linkage ✓ · per-session diff stats · worktree scoping |

## The spine

**v0.2 — Knowledge phase 1** (entity resolution) → **v0.3 — the first eval lens** ([#10](https://github.com/h1902y/motorsandsensors/issues/10)): the piece that turns every faculty's phase-2 "mining" from manual to automatic — *observe → evaluate → propose → human approves → new generation*. That loop is the product ([DESIGN](https://github.com/h1902y/motorsandsensors/blob/main/docs/DESIGN.md)).
