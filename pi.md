# Host guide — pi

[pi](https://www.npmjs.com/package/@earendil-works/pi-coding-agent) (`@earendil-works/pi-coding-agent`) is zuzuu's 5th supported host — and the eventual [[Roadmap|Stage-3]] owned-harness target. Here it's covered as a normal *wrapped* host.

| Capability | State |
|---|---|
| post-hoc capture | ✅ rich: `session → turn → tool` with real durations |
| live capture | ✅ extension (`zuzuu enable --host pi`) |
| guardrails gate | ✅ extension `tool_call` → `{block:true}` |

## Enable live capture + the gate
```bash
zuzuu enable --host pi       # writes .pi/extensions/mns.ts
zuzuu disable --host pi      # removes it
```
pi auto-discovers project extensions from `.pi/extensions/` and loads `.ts` natively (via jiti — no build step). The extension is graceful (fail-open; never blocks on an engine error):
- **Capture** — fires on `session_start` / `turn_end` / `session_shutdown` (detached) → re-parses the session.
- **Gate** — on `tool_call`, runs the shared zuzuu engine and returns `{ block: true, reason }` on a `deny`. pi awaits the handler, so the block lands before the tool runs. Verified end-to-end (a gated `bash` was blocked).

### ⚠️ Headless needs `--approve`
In non-interactive mode (`pi -p`, `--mode json/rpc`) pi does **not** show a trust prompt, so a project-local extension is silently skipped unless the project is already trusted — pass `--approve` (or trust the project once interactively). In print mode pi's UI is a no-op, so the gate **auto-decides**: `deny` hard-blocks, `ask` defers.

## How capture works
pi writes sessions to `~/.pi/.zuzuu/sessions/--<cwd-dashes>--/<timestamp>_<uuid>.jsonl` — JSONL with a `{type:"session",…}` header and entries linked by `id`/`parentId` (a tree), which maps directly onto zuzuu's span model. The zuzuu adapter parses that file (the extension passes its path via `ctx.sessionManager.getSessionFile()`). Tool calls in assistant messages pair with `role:"toolResult"` messages by `toolCallId` for real durations + error status.

## Worth knowing
- No clean per-session end on kill → `zuzuu doctor` reconciles from the session file on disk.
- Default provider/model come from `~/.pi/.zuzuu/settings.json`; any provider with a working key works (e.g. `--provider openrouter --model google/gemini-2.5-flash`).
