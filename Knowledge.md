# The Knowledge faculty

What's TRUE about your project — as **items you can read in git** and your agent treats as ground truth.

## An item

`agent/knowledge/items/<id>.md` — text in your voice + typed metadata, registry-governed:

```markdown
---
id: test-command
type: command
created_at: 2026-06-10T12:00:00Z
status: active
attributes:
  command: npm test
relations:
  - type: relates-to
    target: ci-pipeline
provenance:
  - session: ses_abc
    ref: distill:commands
---
The test suite runs with npm test.
```

Types, attribute keys (with value validation), and relation types (with inverses) live in `agent/knowledge/registry/` — also reviewable files.

## Three searches, one store

A derived SQLite index (`index.db`, git-ignored, regenerable — files stay the truth) serves:

```bash
mns recall "test command"                  # lexical (ranked)
mns recall --type command                  # relational filters (+ --attr k=v)
mns recall --related-to test-command       # graph traversal (+ --rel type, --depth n)
mns recall "how do tests run" --semantic   # vector (needs a local ollama — optional)
```

## How knowledge gets in (always through you)

| Path | What happens |
|---|---|
| `mns remember "fact" --type …` | direct write — **you are the gate** |
| `mns distill --all` | mines your real sessions (recurring commands, hot files, failing tools) → evidence-backed **proposals** |
| agent inbox | your agent drops one fact per file in `knowledge/inbox/` (the injected block tells it to) → proposals |
| **`mns review`** | the gate: walk proposals y/n/e/s — approve writes the item, reject archives with your reason. **Nothing enters knowledge silently.** |

Entity resolution runs before you see a proposal: near-duplicates get matched to existing items (`enrich` merges new evidence in; `duplicate` adds nothing; `new` creates). Even *schema* goes through the gate — an unregistered key showing up repeatedly becomes a registry proposal.

`mns knowledge audit` checks health (registry drift, dangling relations); `mns knowledge reindex` rebuilds the index (+ embeds, when ollama is around).
