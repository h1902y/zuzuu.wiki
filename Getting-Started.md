# Getting Started

## Prerequisites
- **Node ≥ 22** (the OpenCode adapter uses the built-in `node:sqlite`)
- For the *wrap-your-own-agent* path: at least one supported coding agent you've used (a session must exist to capture). **Not needed for `mns code`** — it brings OpenCode.

## Install
```bash
npm install -g motorsandsensors    # zero dependencies; provides the `mns` command
```

## Option A — `mns code` (no agent yet? one command)
```bash
cd your-project
mns code        # scaffolds the faculty home, installs + wires OpenCode, launches it
```
`mns code` is the **bundled-host** path: it ensures the `agent/` faculty home, **detects OpenCode and offers to install it** on first run (`npm i -g opencode-ai` — a runtime peer, never an npm dependency, so mns stays zero-dep), wires the mns plugin (live capture + the guardrails gate + the session digest), and launches the real `opencode` interactively. We **configure + launch, never fork or drive** it. Flags: `[dir]`, `--model M` (forwarded to OpenCode), `--yes` (skip the install prompt), `-- …` (passthrough to opencode).

## Option B — wrap the agent you already run · two minutes to a first trace
```bash
cd your-project
mns init        # scaffold the agent faculty home (agent/) — behaves like git init
mns status      # what hosts + sessions are visible on this machine
mns capture     # turn your latest agent session into an OpenTelemetry trace
mns trace --last
```

`mns capture` parses the session transcript your agent already wrote — no hooks, nothing running, nothing uploaded.

## Go invisible (live capture + guardrails)
```bash
mns enable                     # Claude Code: lifecycle hooks + the PreToolUse guardrails gate
mns enable --host gemini-cli   # Gemini CLI: settings.json hooks (capture + gate)
mns enable --host codex        # Codex: .codex/hooks.json (capture + gate; interactive only)
mns enable --host opencode     # OpenCode: a bus plugin (capture + tool.execute.before gate)
mns enable --host pi           # pi: a .pi/extensions/ extension (capture + tool_call gate)
```
All five hosts now have live capture **and** an enforced guardrails gate. Then just work. Sessions record themselves (`active → completed`); killed terminals are reconciled by `mns doctor` from the transcript still on disk — nothing is lost.

> pi headless (`pi -p`) needs `--approve` to load the project extension; Codex live capture + gate are interactive-only.

## Where your data lives
- `agent/sessions.json` — small **tracked** index; every session linked to the git commit it ran at
- `agent/.traces/*.otlp.jsonl` — OTLP/JSON trace blobs, **git-ignored**, local
- Nothing leaves your machine. No raw tool input/output on traces — byte sizes only.

## Verify
```bash
mns doctor      # environment, faculty home, lost-session reconcile
```
