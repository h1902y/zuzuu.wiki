# Getting Started

## Prerequisites
- **Node ≥ 22** (the OpenCode adapter uses the built-in `node:sqlite`)
- At least one supported coding agent you've actually used — a session must exist to capture.

## Install
```bash
npm install -g motorsandsensors    # zero dependencies; provides the `mns` command
```

## Two minutes to a first trace
```bash
cd your-project
mns init        # scaffold the agent faculty home (.mns/) — behaves like git init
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
- `.mns/sessions.json` — small **tracked** index; every session linked to the git commit it ran at
- `.mns/traces/*.otlp.jsonl` — OTLP/JSON trace blobs, **git-ignored**, local
- Nothing leaves your machine. No raw tool input/output on traces — byte sizes only.

## Verify
```bash
mns doctor      # environment, faculty home, lost-session reconcile
```
