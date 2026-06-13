# The Module Standard

Every module stores its items the same way: **one file per item — markdown with a strict YAML frontmatter envelope.**

```markdown
---
id: no-root-wipe              # [a-z0-9-]
module: guardrails           # knowledge · memory · actions · instructions · guardrails
kind: rule                    # per-module kinds (fact/entity/command · episode · runbook/script · steering/amendment · rule)
title: "destructive delete at filesystem root"
status: active                # active | archived
created_at: 2026-06-12T18:54:18Z
provenance:                   # where it came from (sessions, refs)
payload:                      # module-typed machine fields, validated by <module>/schema.json
  action: deny
  tool: Bash
  pattern: "rm\\s+-[a-z]*r[a-z]*\\s+/(\\s|$)"
---
Optional prose body — rationale, instructions, notes.
```

- **Where:** `.zuzuu/<module>/items/<id>.md` (memory: `entries/`; actions: `actions/<slug>/ACTION.md` — SKILL.md-shaped folders with scripts as siblings).
- **Schemas:** the envelope is defined once at `.zuzuu/schema.json`; each module's `payload` is typed by `.zuzuu/<module>/schema.json`. `zuzuu module audit`/`doctor` report violations loudly; the enforcement gate stays fail-open.
- **Pipelines:** `zuzuu module items <module> --jsonl` streams envelopes one per line (grep/jq-friendly); `--json` gives an array; `zuzuu module schema <module> --json` prints the schema. The workbench consumes only this shape.
- **Why markdown + frontmatter, not JSON?** It's where the agent ecosystem's protocols converged (SKILL.md, AGENTS.md, rules files), it diffs beautifully in git, and one-file-per-item makes concurrent hook writes safe. JSON stays where it belongs: machine schemas and the transport.
- Migrating an older home: `zuzuu migrate --items` (also runs automatically on `zuzuu init`).

## A module is a module

Each module ships a **`module.json` manifest** — id, kinds, payload schema, declared hooks, and a `ui` descriptor (icon/accent/teaching copy) the workbench renders cards from. The five built-ins implement the full module contract (miner, digest section, proposal apply/validate; guardrails adds the tool gate). **A manifest-only "declarative module" works today**: drop `<name>/module.json` + `schema.json` into `.zuzuu/` and it appears in `zuzuu module overview`, gets workbench cards, and validates items — no code. Code hooks for third-party modules arrive with the marketplace.

CLI: `zuzuu module overview --json` (all modules, one call) · `zuzuu module manifest <f> --json` · `zuzuu sessions --json` · `zuzuu session inspect <id> --json` (trace summary + per-module mined signals).

## Generations are per-module

Each module owns its **generation** lineage — approving its proposals advances *that* module (`Knowledge → gen_006`), independent of the others. A **checkpoint** pins one generation per module into a coherent whole-brain version you can roll back to. CLI: `zuzuu module <m> generations | generation rollback <id>` · `zuzuu checkpoint list | mint | rollback <id>`. Rollback restores item bytes exactly; displaced items are parked in `_rolledback/`, never deleted.
