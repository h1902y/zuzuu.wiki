# The Faculty Home (`zuzuu init`)

`zuzuu init` scaffolds **`agent/`** — your coding agent's home, **in the open**. Unlike a hidden dotfolder, you see it the moment you open the project: the five faculties are obvious subdirs, `agent/README.md` explains the whole model, and everything here is yours to read, edit, and version in git. Only machine internals are dot-prefixed + git-ignored (`agent/.traces/`, `agent/.live/`, `agent/knowledge/.index.db`). It is **git-style**: context-aware, idempotent, never destructive.

> Came from an older version? `agent/` replaces the old hidden `.mns/`. Legacy projects auto-migrate on the next `zuzuu init` (or run `zuzuu migrate --home`) — git records clean renames.

**See it explained, any time:** `zuzuu explain` (the 5 faculties + how graduation works) · `zuzuu inbox` (what's pending your approval) · `zuzuu review` (approve/reject — each approval mints a generation checkpoint) · `zuzuu generation show <id>` (what changed).

| You run it in… | What happens |
|---|---|
| an empty dir | full scaffold + `AGENTS.md`/`CLAUDE.md` created pointing your agent at its faculties |
| an existing project | `agent/` added + a small versioned block injected into your existing instruction files — your text is never touched |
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

`agent/` also holds the observe layer: `sessions.json` (tracked index), `traces/` (OTLP blobs, ignored), `live/` (transient liveness state, ignored).
