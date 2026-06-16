# Roadmap — the 5 + 3 map

Product-experience roadmap (six workstreams: home/onboarding → visual workbench → module-health UX → marketplace templates → tasks module → efficiency benchmark): [DESIGN §13](https://github.com/h1902y/zuzuu/blob/main/docs/DESIGN.md#13-product-experience--roadmap--the-six-workstreams-added-2026-06-12).

Live tracking: [issues](https://github.com/h1902y/zuzuu/issues) · [milestones](https://github.com/h1902y/zuzuu/milestones) · [board](https://github.com/users/h1902y/projects/1). Each module/component has an **epic** with its phased checklist.

## Five modules (we build these)

| Module | Epic | Phase 1 | Phase 2 | Phase 3 (designed) |
|---|---|---|---|---|
| **Knowledge** — what's TRUE | [#13](https://github.com/h1902y/zuzuu/issues/13) | entity resolution v1 → `knowledge/` ([#6](https://github.com/h1902y/zuzuu/issues/6), **v0.2**) | knowledge-ops eval lens | relational → graph → vector substrate ladder |
| **Memory** — what HAPPENED | [#14](https://github.com/h1902y/zuzuu/issues/14) | session distiller (trace → curated entry) | recall serving | reflection: episodes → semantic candidates |
| **Actions** — how to DO | [#15](https://github.com/h1902y/zuzuu/issues/15) | runbook serving proof | trace-mined action candidates | schema-assist → crystallization (typed DAG) |
| **Instructions** — who to BE | [#16](https://github.com/h1902y/zuzuu/issues/16) | serving proof ([#1](https://github.com/h1902y/zuzuu/issues/1)) | instructions mining from traces | generation pinning (rollback = flip pointer) |
| **Guardrails** — what NOT to do | [#17](https://github.com/h1902y/zuzuu/issues/17) | ✅ gate on all 5 hosts (Claude · Gemini · Codex-interactive · OpenCode · pi) | decisions → GUARDRAIL trace spans | inspector pipeline v2 (PII/redaction/rewrite) |

## Three host-anatomy components (we observe & steer, never own)

| Component | Epic | Our surfaces |
|---|---|---|
| **Cognition** (the loop) | [#18](https://github.com/h1902y/zuzuu/issues/18) | versioned instruction blocks ✓ · subagent trace nesting · MCP serving |
| **Model** (the engine) | [#19](https://github.com/h1902y/zuzuu/issues/19) | token/cost extraction → spans + `zuzuu status` |
| **Workspace** (the arena) | [#20](https://github.com/h1902y/zuzuu/issues/20) | git linkage ✓ · per-session diff stats ✓ · per-session worktrees ✓ (concurrent agents) · portable session manifest + restore ✓ · navigable recording markers ✓ · _next: cloud tier (containers, Fly sync) — infra-gated_ |

## The spine

**v0.2 — Knowledge phase 1** (entity resolution) → **v0.3 — the first eval lens** ([#10](https://github.com/h1902y/zuzuu/issues/10)): the piece that turns every module's phase-2 "mining" from manual to automatic — *observe → evaluate → propose → human approves → new generation*. That loop is the product ([DESIGN](https://github.com/h1902y/zuzuu/blob/main/docs/DESIGN.md)).
