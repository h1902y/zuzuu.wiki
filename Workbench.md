# The Workbench (`zuzuu web`)

The visual way to run zuzuu — a local browser app over your project and its `.zuzuu/` module home. **Nothing leaves your machine**: a localhost daemon (token-gated) serves the UI; every module mutation goes through the `zuzuu` CLI itself.

```bash
zuzuu web        # the bundled workbench — ships with the CLI; launches and prints the URL
```

## Home

`zuzuu web` lands on **Home**: your agent's status (active generation · pending approvals), the live digest, the five module cards (click to drill in), the generations timeline, and recent sessions. Three buttons run the whole loop:

- **Start agent session ▾** — pick a detected host (Claude Code · Gemini CLI · Codex · pi, greyed when not installed; OpenCode is always available — it launches `zuzuu code`, which installs it on demand). The host opens in a real embedded terminal, pre-wired with capture + the guardrails gate.
- **Review N proposals** — the graduation ceremony in the browser (below).
- **Open workbench** — the IDE view.

**No zuzuu home yet?** Home becomes onboarding: *Set up zuzuu* runs `zuzuu init` in a visible terminal (its narrated output is the tour), then *Enable live capture* runs `zuzuu enable`.

## The review ceremony

Pending proposals, ranked by `zuzuu eval`, one card at a time — payload, evidence, score · confidence, the miner's rationale. **Approve / Reject (with a reason) / Skip.** Approvals apply through the CLI gate; finishing (or closing early — same as quitting `zuzuu review`) **mints a generation** from everything you approved. Rejections archive with your reason. The same ceremony opens from the status-bar chip (`⟡ gen_001 · N pending`), the Agent sidebar tab, or Home.

## Sessions are branches (invisible git)

Every agent session runs on its own `zz/session-<id>` branch — created when the session opens, checkpointed after every agent turn (secret files are never swept in), and **squash-merged back as one clean `session:` commit on main** when it ends. You never touch git: one main, one working branch, never more. If a session is interrupted, the next visit shows **"You left work here — Continue / Merge & start fresh"**; the footer shows `● session · N checkpoints` while one is live. CLI equivalents: `zuzuu session status|merge|continue|discard`. Conflicts are never auto-resolved (the branch stays for your hands), and nothing is ever pushed.

Starting a session is a card, not a shell: pick a detected host (Claude Code · Gemini CLI · Codex · pi · OpenCode) and its own interface fills the pane — no `user@host %` prompt, the host CLI runs directly. Sessions are host sessions, period — there is no plain-terminal mode.

## Run several agents at once

Each agent session gets **its own git worktree** (a separate checked-out copy of your project on its session branch, under `.zuzuu/.worktrees/`, git-ignored), so you can run **multiple agents concurrently** — each works in isolation without colliding over one working tree, and your main checkout never switches branches under you. Start a second host and it opens its own session tab alongside the first. When a session ends it squash-merges back to main as usual (merges are serialized, so two finishing at once never clash); a conflict leaves that worktree in place for your hands. `zuzuu doctor` cleans up worktrees left by a crashed session. CLI: `zuzuu session worktree list|open|close|discard`.

## What changed · save & restore a session

- **What changed** — every session has a *Changes* view (and `zuzuu session diff <id>`): the files it added/changed, with per-file diffs, for both live and finished sessions.
- **Session manifest** — `zuzuu session manifest <id>` shows (and `--write` saves to `.zuzuu/manifests/<id>.json`) a portable, content-addressed definition of a session: host, state, branch/commit, trace pointer, counts. It's git-tracked, so it travels with your repo.
- **Restore** — `zuzuu session restore <id>` reconstitutes a session's worktree from its manifest (re-opening its branch, or recreating a gone branch from the recorded commit) so you can pick the work back up.

## Replay a recording

Save a session's terminal output as an asciicast (`.cast`) and the workbench plays it back with a seekable scrubber. Recordings include **per-command chapter markers** (from the shell-integration's command marks), so you can jump straight to the command you care about instead of scrubbing blind.

## The workbench

Three panes: **files** (left, with search folded in as a transient ⌘F state) · **the session** (center — your host's own interface) · **the brain** (right panel). The right panel rests on **Pulse** — generation, pending approvals, the live digest, the generations timeline, recent sessions — , cards per module: pending proposals (approve/reject inline), items that open straight into the built-in editor, `project.md` and `rules.json` front-and-center. Select any file and the panel becomes a full Monaco editor; `‹ modules` flips back without losing your tabs.

- **Status-bar chips** — active generation + pending count (one click to review), and the session indicator (checkpoints · merge · continue).
- Everything refreshes live when `.zuzuu/` changes (run `zuzuu distill` in the terminal and watch the badge move).

## Requirements & notes

- Everything ships in one install: `npm i -g @zuzuucodes/cli` includes the workbench (its runtime deps are optional — a failed native build degrades the workbench, never the CLI; `--omit=optional` skips it for minimal installs). The daemon refuses to reimplement module writes — mutations always go through the CLI (one gate, one source of truth).
- Node ≥ 22. The daemon binds localhost only, with a per-launch token.
- Direct daemon entry (instead of `zuzuu web`): the `zuzuu-web <project-dir>` binary ships with the CLI.
