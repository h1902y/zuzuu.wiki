# The Workbench (`zuzuu web`)

The visual way to run zuzuu — a local browser app over your project and its `.zuzuu/` faculty home. **Nothing leaves your machine**: a localhost daemon (token-gated) serves the UI; every faculty mutation goes through the `zuzuu` CLI itself.

```bash
zuzuu web        # the bundled workbench — ships with the CLI; launches and prints the URL
```

## Home

`zuzuu web` lands on **Home**: your agent's status (active generation · pending approvals), the live digest, the five faculty cards (click to drill in), the generations timeline, and recent sessions. Three buttons run the whole loop:

- **Start agent session ▾** — pick a detected host (Claude Code · Gemini CLI · Codex · pi, greyed when not installed; OpenCode is always available — it launches `zuzuu code`, which installs it on demand). The host opens in a real embedded terminal, pre-wired with capture + the guardrails gate.
- **Review N proposals** — the graduation ceremony in the browser (below).
- **Open workbench** — the IDE view.

**No zuzuu home yet?** Home becomes onboarding: *Set up zuzuu* runs `zuzuu init` in a visible terminal (its narrated output is the tour), then *Enable live capture* runs `zuzuu enable`.

## The review ceremony

Pending proposals, ranked by `zuzuu eval`, one card at a time — payload, evidence, score · confidence, the miner's rationale. **Approve / Reject (with a reason) / Skip.** Approvals apply through the CLI gate; finishing (or closing early — same as quitting `zuzuu review`) **mints a generation** from everything you approved. Rejections archive with your reason. The same ceremony opens from the status-bar chip (`⟡ gen_001 · N pending`), the Agent sidebar tab, or Home.

## The workbench (IDE view)

The classic three panes — file tree · embedded terminal (real PTY) · Monaco editor/preview — plus the zuzuu layer:

- **Agent sidebar tab** — pending-review count, digest peek, and faculty quick-links that open `.zuzuu/<faculty>/README.md` (and `instructions/project.md`) straight in the editor. Faculty files are plain markdown/JSON — edit and commit like anything else.
- **Status-bar chip** — active generation + pending count, one click to review.
- Everything refreshes live when `.zuzuu/` changes (run `zuzuu distill` in the terminal and watch the badge move).

## Requirements & notes

- Everything ships in one install: `npm i -g @zuzuucodes/cli` includes the workbench (its runtime deps are optional — a failed native build degrades the workbench, never the CLI; `--omit=optional` skips it for minimal installs). The daemon refuses to reimplement faculty writes — mutations always go through the CLI (one gate, one source of truth).
- Node ≥ 22. The daemon binds localhost only, with a per-launch token.
- Direct daemon entry (instead of `zuzuu web`): the `zuzuu-web <project-dir>` binary ships with the CLI.
