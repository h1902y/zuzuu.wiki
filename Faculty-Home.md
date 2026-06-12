# The Faculty Home (`zuzuu init`)

`zuzuu init` scaffolds **`.zuzuu/`** — your agent's home, **hidden like `.git` and just as yours**. It stays out of your file tree (no name clashes, no clutter in an existing project), but nothing about it is opaque: everything inside is plain text you can read, edit, and version in git, and the CLI is the porcelain — `zuzuu status` / `zuzuu explain` / `zuzuu digest` show you exactly what the agent knows and what's pending your approval. The only *visible* change `init` makes is a small managed block in your instruction files (`CLAUDE.md`/`AGENTS.md`) and three `.gitignore` lines — `init` narrates all of this when you run it. Machine internals are further dot-prefixed + git-ignored inside the home (`.zuzuu/.traces/`, `.zuzuu/.live/`, `.zuzuu/knowledge/.index.db`). It is **git-style**: context-aware, idempotent, never destructive.

> Came from an older version? `.zuzuu/` replaces the earlier visible `agent/` home (and the `.mns/` before that). Legacy `agent/` projects auto-migrate on the next `zuzuu init` (or run `zuzuu migrate --home`) — the migration only touches an `agent/` dir that contains zuzuu's `agent.json`, so an unrelated `agent/` folder of yours is never moved. Git records clean renames.

**See it explained, any time:** `zuzuu explain` (the 5 faculties + how graduation works) · `zuzuu inbox` (what's pending your approval) · `zuzuu review` (approve/reject — each approval mints a generation checkpoint) · `zuzuu generation show <id>` (what changed).

| You run it in… | What happens |
|---|---|
| an empty dir | full scaffold + `AGENTS.md`/`CLAUDE.md` created pointing your agent at its faculties |
| an existing project | `.zuzuu/` added + a small versioned block injected into your existing instruction files — your text is never touched |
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

`.zuzuu/` also holds the observe layer: `sessions.json` (tracked index), `.traces/` (OTLP blobs, ignored), `.live/` (transient liveness state, ignored).
