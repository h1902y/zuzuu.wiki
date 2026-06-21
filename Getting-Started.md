# Getting Started

## Prerequisites
- **Node ≥ 22** (the OpenCode adapter uses the built-in `node:sqlite`).
- For the *wrap-your-own-agent* path: at least one supported coding agent you've used (a session must exist to observe). **Not needed for `zz code`** — it brings OpenCode.

## Install
```bash
npm install -g @zuzuucodes/cli    # zero dependencies; provides the `zz` (or `zuzuu`) command
```

## Option A — `zz code` (no agent yet? one command)
```bash
cd your-project
zz code           # scaffold the home, install + wire OpenCode, launch it
```
`zz code` ensures the `.zuzuu/` home, **detects OpenCode and offers to install it** on first run (`npm i -g opencode-ai` — a runtime peer, never an npm dependency, so zuzuu stays zero-dep), wires the hooks, and launches the real `opencode` interactively. We **configure + launch, never fork or drive** it. Flags: `[dir]`, `--model M`, `--yes` (skip the install prompt), `-- …` (passthrough to opencode).

## Option B — wrap the agent you already run
```bash
cd your-project
zz init           # scaffold the home (.zuzuu/, hidden like .git) — behaves like git init
zz enable         # wire the lifecycle hooks + the enforced guardrails gate
```

`zz init` is a **git-citizen**: it plants `.zuzuu/` at your repo root and never `git init`s its own. `zz enable` installs the host hook block so the agent's lifecycle events + every tool call route through zuzuu — invisible, fail-open (it can never break your agent).

## Use your agent, then grow the brain
Work normally. Then mine what happened into proposals you review:

```bash
zz observe                       # re-read your real sessions → evidence-backed proposals
zz review                        # see them, ranked
zz review approve actions <id>   # the human gate → writes the note + pins a generation
zz act actions <id>              # run the procedure it just learned
```

`zz observe` re-parses the session transcript your agent already wrote (**Design B** — we never drive the host) and mines recurring commands, hot files, and failures into typed proposals routed to the right module. **Nothing enters the brain without your `zz review` approval** — the human gate is the moat.

Other verbs: `zz query <module> [text]` (FTS + graph) · `zz check` (broken links · orphans · stale) · `zz enhance` · `zz digest` (the session-start brief) · `zz session` (every session is a git branch) · `zz module <m> generations|rollback` · `zz migrate` (upgrade a pre-v2 home).

## Where your data lives
- `.zuzuu/<module>/items/<id>.md` — your notes, plain text, tracked in git.
- `.zuzuu/sessions.json` — a small **tracked** index; each session linked to the git commit it ran at.
- `.zuzuu/.live/` — transient session state, **git-ignored**.
- Nothing leaves your machine; transcripts are read **read-only**.

## Verify
```bash
zz doctor         # node + git + the home + detected hosts + a crashed session's leftover branch
```
