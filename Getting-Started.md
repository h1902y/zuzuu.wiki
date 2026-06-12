# Getting Started

## Prerequisites
- **Node ≥ 22** (the OpenCode adapter uses the built-in `node:sqlite`)
- For the *wrap-your-own-agent* path: at least one supported coding agent you've used (a session must exist to capture). **Not needed for `zuzuu code`** — it brings OpenCode.

## Install
```bash
npm install -g @zuzuucodes/cli    # zero dependencies; provides the `zz` (or `zuzuu`) command
```

## Option A — `zuzuu code` (no agent yet? one command)
```bash
cd your-project
zuzuu code        # scaffolds the faculty home, installs + wires OpenCode, launches it
```
`zuzuu code` is the **bundled-host** path: it ensures the `.zuzuu/` faculty home, **detects OpenCode and offers to install it** on first run (`npm i -g opencode-ai` — a runtime peer, never an npm dependency, so zuzuu stays zero-dep), wires the zuzuu plugin (live capture + the guardrails gate + the session digest), and launches the real `opencode` interactively. We **configure + launch, never fork or drive** it. Flags: `[dir]`, `--model M` (forwarded to OpenCode), `--yes` (skip the install prompt), `-- …` (passthrough to opencode).

## Option B — wrap the agent you already run · two minutes to a first trace
```bash
cd your-project
zuzuu init        # scaffold the faculty home (.zuzuu/, hidden like .git) — behaves like git init
zuzuu status      # what hosts + sessions are visible on this machine
zuzuu capture     # turn your latest agent session into an OpenTelemetry trace
zuzuu trace --last
```

`zuzuu capture` parses the session transcript your agent already wrote — no hooks, nothing running, nothing uploaded.

## Go invisible (live capture + guardrails)
```bash
zuzuu enable                     # Claude Code: lifecycle hooks + the PreToolUse guardrails gate
zuzuu enable --host gemini-cli   # Gemini CLI: settings.json hooks (capture + gate)
zuzuu enable --host codex        # Codex: .codex/hooks.json (capture + gate; interactive only)
zuzuu enable --host opencode     # OpenCode: a bus plugin (capture + tool.execute.before gate)
zuzuu enable --host pi           # pi: a .pi/extensions/ extension (capture + tool_call gate)
```
All five hosts now have live capture **and** an enforced guardrails gate. Then just work. Sessions record themselves (`active → completed`); killed terminals are reconciled by `zuzuu doctor` from the transcript still on disk — nothing is lost.

> pi headless (`pi -p`) needs `--approve` to load the project extension; Codex live capture + gate are interactive-only.

## Where your data lives
- `.zuzuu/sessions.json` — small **tracked** index; every session linked to the git commit it ran at
- `.zuzuu/.traces/*.otlp.jsonl` — OTLP/JSON trace blobs, **git-ignored**, local
- Nothing leaves your machine. No raw tool input/output on traces — byte sizes only.

## Verify
```bash
zuzuu doctor      # environment, faculty home, lost-session reconcile
```
