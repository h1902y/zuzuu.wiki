# The Module Standard — one envelope

Everything in zuzuu is an **envelope**: a markdown body + YAML frontmatter, distinguished by `type`. A **note** is an envelope; a **module**'s manifest is the same envelope. There is no second format.

```markdown
---
type: rule                       # the ONLY required field (OKF rule)
title: No destructive delete at filesystem root
action: deny
tool: Bash
pattern: rm\s[-\w\s]*\s['"]?/['"]?(?=\s|$|[;&|'"])
---
Blocks `rm -rf /` (bare root) and its long-flag/quoted/tab variants;
allows deletes under a path like `/tmp/x`.
```

- **Only `type` is required**, and **unknown keys are always preserved** — so the brain can learn new vocabulary without migrations. The frontmatter we emit is the JSON-compatible subset of YAML (so a real YAML parser can read it), but zuzuu parses it itself, with **zero dependencies**.
- **The id is the filename**, never a frontmatter field: `.zuzuu/<module>/items/<id>.md`.
- **Why markdown + frontmatter, not JSON?** It's where the agent ecosystem converged (SKILL.md, AGENTS.md, rules files), it diffs beautifully in git, and one-file-per-note makes concurrent hook writes safe. JSON stays where it belongs: the index and the transport.

## note › module › project

| level | what it is | on disk |
|---|---|---|
| **note** | the atom — one fact, optionally runnable | `<module>/items/<id>.md` |
| **module** | a goal-shaped collection of notes | `<module>/module.md` (the manifest) + `items/` + `proposals/` |
| **project** | the home for one repo | `.zuzuu/` (git-citizen, at the repo root) |

A **module is generic** — it differs from another only by its `module.md` manifest, which declares `zu_type`/`note_type`, an `enhance.goal`, an optional `schema`, and which **capabilities** it exposes. There is no per-module code: adding a module is dropping a `module.md` in.

A **runnable note** carries a `run` (and an optional `policy` with a containment tier + a `run.allow` allowlist) — that's how `zz act` executes a curated procedure. See [[Knowledge]] and [[Guardrails]] for typed examples.

## Inspect it
```bash
zz module list                       # the modules + their capabilities
zz query <module> [text]             # search notes (FTS + a typed link graph)
zz check [module]                    # integrity: broken links · orphans · stale
```
Migrating an older home (per-module `module.json` + kind-typed items)? `zz migrate` upgrades it to the envelope model.

## Generations are per-module

Each module owns its **generation** lineage — approving a proposal advances *that* module, independent of the others. A **checkpoint** pins one generation per module into a coherent whole-brain version. Rollback restores note bytes exactly by flipping a pointer — never a `git revert`.

```bash
zz module <m> generations            # the lineage (● = active)
zz module <m> rollback <n>           # restore a pinned moment
```
