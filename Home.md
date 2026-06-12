# zuzuu

**Give the coding agent you already run — Claude Code, Codex, Gemini CLI, OpenCode, pi — evolving faculties, with host-agnostic OpenTelemetry session tracing.** Zero dependencies.

```bash
npm install -g @zuzuucodes/cli
zuzuu code                     # no agent yet? one command: faculty-equipped OpenCode
# — or wrap the agent you already run —
zuzuu init && zuzuu enable
```

## This wiki

The **extended user guide** — how-tos, per-host detail, troubleshooting. The repo keeps the canon:

| Where | What |
|---|---|
| [README](https://github.com/h1902y/zuzuu#readme) | front door — what works today |
| [docs/DESIGN.md](https://github.com/h1902y/zuzuu/blob/main/docs/DESIGN.md) | the canonical design & decisions |
| [docs/LOG.md](https://github.com/h1902y/zuzuu/blob/main/docs/LOG.md) | the build journal (hypothesis → proof → conclusions) |
| **this wiki** | guides for *using* what's shipped |

> Everything documented here is shipped **and verified against real sessions** — the project's standing rule. Designed-but-unbuilt things live in DESIGN, not here.

## Pages

- [[Getting Started]] — install → first trace in two minutes
- [[Workbench]] — the visual way to run zuzuu (`zuzuu web`)
- [[Faculty Standard]] — one envelope, every faculty (items, schemas, pipelines)
- [[Faculty Home]] — what `zuzuu init` scaffolds and why
- [[Knowledge]] — items, triple search, the review gate
- [[Guardrails]] — enforced rules on tool calls
- Host guides: [[Claude Code]] · [[Codex]] · [[Gemini CLI]] · [[OpenCode]] · [[pi]]
- [[Troubleshooting]] — `zuzuu doctor` and the usual suspects
- [[Roadmap]] — where this is going
