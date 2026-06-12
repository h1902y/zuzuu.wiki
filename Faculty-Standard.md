# The Faculty Standard

Every faculty stores its items the same way: **one file per item — markdown with a strict YAML frontmatter envelope.**

```markdown
---
id: no-root-wipe              # [a-z0-9-]
faculty: guardrails           # knowledge · memory · actions · instructions · guardrails
kind: rule                    # per-faculty kinds (fact/entity/command · episode · runbook/script · steering/amendment · rule)
title: "destructive delete at filesystem root"
status: active                # active | archived
created_at: 2026-06-12T18:54:18Z
provenance:                   # where it came from (sessions, refs)
payload:                      # faculty-typed machine fields, validated by <faculty>/schema.json
  action: deny
  tool: Bash
  pattern: "rm\\s+-[a-z]*r[a-z]*\\s+/(\\s|$)"
---
Optional prose body — rationale, instructions, notes.
```

- **Where:** `.zuzuu/<faculty>/items/<id>.md` (memory: `entries/`; actions: `actions/<slug>/ACTION.md` — SKILL.md-shaped folders with scripts as siblings).
- **Schemas:** the envelope is defined once at `.zuzuu/schema.json`; each faculty's `payload` is typed by `.zuzuu/<faculty>/schema.json`. `zuzuu faculty audit`/`doctor` report violations loudly; the enforcement gate stays fail-open.
- **Pipelines:** `zuzuu faculty items <faculty> --jsonl` streams envelopes one per line (grep/jq-friendly); `--json` gives an array; `zuzuu faculty schema <faculty> --json` prints the schema. The workbench consumes only this shape.
- **Why markdown + frontmatter, not JSON?** It's where the agent ecosystem's protocols converged (SKILL.md, AGENTS.md, rules files), it diffs beautifully in git, and one-file-per-item makes concurrent hook writes safe. JSON stays where it belongs: machine schemas and the transport.
- Migrating an older home: `zuzuu migrate --items` (also runs automatically on `zuzuu init`).

## A faculty is a module

Each faculty ships a **`faculty.json` manifest** — id, kinds, payload schema, declared hooks, and a `ui` descriptor (icon/accent/teaching copy) the workbench renders cards from. The five built-ins implement the full module contract (miner, digest section, proposal apply/validate; guardrails adds the tool gate). **A manifest-only "declarative faculty" works today**: drop `<name>/faculty.json` + `schema.json` into `.zuzuu/` and it appears in `zuzuu faculty overview`, gets workbench cards, and validates items — no code. Code hooks for third-party faculties arrive with the marketplace.

CLI: `zuzuu faculty overview --json` (all faculties, one call) · `zuzuu faculty manifest <f> --json` · `zuzuu sessions --json` · `zuzuu session inspect <id> --json` (trace summary + per-faculty mined signals).
