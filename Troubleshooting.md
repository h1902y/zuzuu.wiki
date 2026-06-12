# Troubleshooting

**Start with `zuzuu doctor`** — it checks Node version, git, the faculty home, detected hosts, and reconciles lost sessions.

| Symptom | Cause / fix |
|---|---|
| `no host detected` | No supported agent has data on this machine. Use one once (in any project), then retry. |
| `zuzuu capture` finds no session for this repo | The agent must have run *in this project* at least once (Claude scopes transcripts by directory). |
| Session stuck at `active` after a killed terminal | Expected — no host emits an end signal on kill. Run `zuzuu doctor`; it captures the full session from the transcript and marks it `abandoned`. |
| Guardrail didn't block | Rules **fail open** by design: check `rules.json` parses (`zuzuu doctor`), the `tool` matches, and the regex hits the tool *input*. Matched decisions log to `.zuzuu/.live/guardrails-<session>.jsonl`. |
| Faculty block missing from `CLAUDE.md`/`AGENTS.md` | Re-run `zuzuu init` (idempotent; also upgrades older block versions in place). |
| Node errors on OpenCode capture | Node ≥ 22 required (`node:sqlite`). |
| Codex live capture / gate not firing | Codex hooks fire **interactively only** — `codex exec` (headless) fires none (v0.138.0). Run `codex` interactively and trust the hooks (`/hooks`). Headless Codex still works with post-hoc `zuzuu capture`. |
| Gemini gate didn't block, but the model refused anyway | The model may **self-censor** before issuing the tool call, so the gate never sees it — that's the model, not zuzuu. To confirm the gate itself, use a rule the model won't pre-refuse. Real blocks log to `.zuzuu/.live/guardrails-<session>.jsonl`. |
| pi: extension / gate not loading headless | `pi -p` shows no trust prompt, so a project-local `.pi/extensions/` is skipped unless trusted. Pass `--approve` (or trust the project once interactively). |
| OpenCode/pi gate seems silent (no block, no capture) | First check the host's **model actually ran** — an invalid/quota'd API key means no tool call ever happens, so nothing to gate or capture. Confirm with any working provider (e.g. OpenRouter: `--provider openrouter --model google/gemini-2.5-flash` for pi; `opencode auth login` for OpenCode). The zuzuu plumbing is independent of the model. |
| `opencode run` hangs after a tool call | A known upstream OpenCode issue (process doesn't exit post-tool); the gate decision still fires *before* the tool, so blocks + the guardrails log land regardless. Pass `-m <provider/model>`. |

Still stuck? [Open a bug](https://github.com/h1902y/zuzuu/issues/new/choose) with `zuzuu doctor` output.
