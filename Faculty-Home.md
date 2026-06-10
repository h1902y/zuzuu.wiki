# The Faculty Home (`mns init`)

`mns init` scaffolds `.mns/` — everything mns owns in your project, like `.git/`. It is **git-style**: context-aware, idempotent, never destructive.

| You run it in… | What happens |
|---|---|
| an empty dir | full scaffold + `AGENTS.md`/`CLAUDE.md` created pointing your agent at its faculties |
| an existing project | `.mns/` added + a small versioned block injected into your existing instruction files — your text is never touched |
| an initialized project | "Reinitialized" — restores missing pieces only; re-running is byte-identical |

## The five faculties

| Folder | Faculty | What belongs there |
|---|---|---|
| `knowledge/` | semantic — what's TRUE | verified project facts/entities (ground truth for the agent) |
| `memory/` | episodic — what HAPPENED | curated session recollections, distilled from traces |
| `actions/` | procedural — how to DO | named runbooks/procedures |
| `instructions/` | directive — who to BE | project steering (`project.md`) |
| `guardrails/` | protective — what NOT to do | **enforced** rules (`rules.json`) — see [[Guardrails]] |

The injected instruction-file block tells your agent to read these with its own tools — works on any host, zero MCP.

`.mns/` also holds the observe layer: `sessions.json` (tracked index), `traces/` (OTLP blobs, ignored), `live/` (transient liveness state, ignored).
