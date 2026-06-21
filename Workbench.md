# The Workbench (`zz web`)

The visual way to run zuzuu — a local browser app over your project and its `.zuzuu/` home. **Nothing leaves your machine**: a localhost daemon (token-gated) serves the UI; every note mutation goes through the `zz` CLI itself (one gate, one source of truth).

```bash
zz web        # the bundled workbench — ships with the CLI; launches and prints the URL
```

## Home

`zz web` lands on **Home**: your agent's status (active generation · pending approvals), the live digest, the five module cards (click to drill in), the generations timeline, and recent sessions. The whole loop runs from here:

- **Start agent session ▾** — pick a detected host in a real embedded terminal. OpenCode is always available (it launches `zz code`, which installs it on demand).
- **Review N proposals** — the graduation ceremony in the browser (below).
- **Open workbench** — the IDE view.

**No zuzuu home yet?** Home becomes onboarding: *Set up zuzuu* runs `zz init` in a visible terminal (its narrated output is the tour), then *Enable* runs `zz enable`.

## The review ceremony

Pending proposals, ranked, one card at a time — the change, its evidence, the score, the miner's rationale. **Approve / Reject (with a reason) / Skip.** Approvals apply through the CLI gate; each approval writes the note + **mints a generation**. Rejections archive with your reason. The same ceremony opens from the status-bar chip, the Agent sidebar tab, or Home. Mirrors `zz review`.

## Sessions are branches (invisible git)

Every agent session runs on its own `zz/session-<id>` branch — created when the session opens, checkpointed after every turn (secret files are never swept in), and **squash-merged back as one clean `session:` commit on main** when it ends. You never touch git: one main, one working branch. If a session is interrupted, the next visit shows **"You left work here — Continue / Merge / Discard"**. CLI: `zz session status|merge|continue|discard`. Conflicts are never auto-resolved (the branch stays for your hands), and nothing is ever pushed.

## Run several agents at once

Each session gets **its own git worktree** (a separate checked-out copy on its session branch, under `.zuzuu/.worktrees/`, git-ignored), so you can run **multiple agents concurrently** without colliding over one working tree — and your main checkout never switches branches. Merges on exit are serialized; a conflict leaves that worktree in place. `zz doctor` surfaces a worktree left by a crashed session. CLI: `zz session worktree list|open|close|discard`.

## Save & restore · replay

- **What changed** — every session has a *Changes* view (`zz session diff <id>`): the files it touched, with per-file diffs.
- **Session manifest** — `zz session manifest <id>` shows (and `--write` saves) a portable, content-addressed definition of a session (host, state, branch/commit, counts). It's git-tracked, so it travels with your repo.
- **Restore** — `zz session restore <id>` reconstitutes a session's worktree from its manifest so you can pick the work back up.
- **Replay** — a saved `.cast` recording plays back with a seekable scrubber and **per-command chapter markers** (from the shell-integration's command marks).

## Requirements & notes

- One install: `npm i -g @zuzuucodes/cli` includes the workbench (its runtime deps are `optionalDependencies` — a failed native build degrades the workbench, never the CLI; `--omit=optional` skips it). The daemon refuses to reimplement note writes — mutations always go through the CLI.
- Node ≥ 22. The daemon binds localhost only, with a per-launch token. Direct entry: the `zuzuu-web <project-dir>` binary also ships with the CLI.
