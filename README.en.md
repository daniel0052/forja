# Forja

**A method for building software with AI, from client scope to tested code.**

> The interface and generated documents are in Brazilian Portuguese. File names, functions, ids and keys are in English.

A browser-based pipeline turns the client conversation into a `project.md`. Any AI coding agent (Claude Code, Codex, Antigravity, Gemini CLI, Copilot, Cursor…) reads that file and generates the spec, decisions (ADRs), plan, tasks, visual tokens and then test-first code. Works with any LLM, on Windows, macOS and Linux, with nothing to install.

## Quick start
```bash
git clone https://github.com/<your-user>/forja.git
cd forja
```
Open `index.html` in a browser and click **Abrir a esteira** (open the pipeline).

1. **Fill the pipeline** (`pipeline.html`): project type (`web`, `mobile`, `desktop`, `game`, `api`, `cli`), size (`small`, `medium`, `large`), risk track (`low`, `high`) and risk factors, then summary, roles and permissions, rules, stack, audience and visual direction. AI help works by copy/paste with any LLM. Export `project.md`.
2. **Prepare the project folder:** open your agent in the `forja` folder and ask `prepare the project in /path/to/new-project`. It follows [`AGENTS.md`](AGENTS.md).
3. **Run Forja in the project:** `/forja` (Claude Code, Antigravity, Gemini CLI), the `forja` prompt (Copilot) or "run Forja" (Cursor, Codex, others).
4. **Implement:** `/forja implement US-01` writes tests from acceptance criteria first, then code.

On the `high` track the agent stops at three human review gates: after the spec; after decisions, plan, tasks and visual; and after each implemented story.

## Repository
- `index.html`, `pipeline.html`: home page and pipeline.
- `agents/workflow.md`: steps and rules per type, size and track.
- `agents/security.md`: OWASP (Top 10, API, MASVS, ASVS, LLM) and Brazilian LGPD controls per risk factor.
- `agents/orchestration.md`: roles, parallel agents and model per role.
- `adapters/`: shortcuts for each tool.

## Disclaimer
Security and privacy rules are a starting point and do not replace security audits, human code review or legal advice.

## License
[MIT](LICENSE)
