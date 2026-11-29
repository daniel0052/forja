# Forja

**A method for building software with AI, from client scope to tested code.**

> The interface and generated documents are in Brazilian Portuguese. File names, functions, ids and keys are in English.

A browser-based pipeline turns the client conversation into a `project.md`. Any AI coding agent (Claude Code, Codex, Antigravity, Gemini CLI, Copilot, Cursor…) reads that file and generates the spec, decisions (ADRs), plan, tasks, visual tokens and then test-first code. Works with any LLM, on Windows, macOS and Linux, with nothing to install.

## Quick start
Use the pipeline online at https://daniel0052.github.io/forja/, or start a project from this **template repository**: **Use this template**, or `gh repo create my-project --template daniel0052/forja --private --clone`. Don't `git clone` Forja to start a project: the clone stays linked to this repository (`origin`). Clone only to contribute.

1. **Fill the pipeline** at https://daniel0052.github.io/forja/ (or open `pipeline.html`): project type, size, risk track and risk factors, then summary, roles and permissions, rules, stack, audience and visual direction. AI help works by copy/paste with any LLM. At the end, click **Baixar kit do projeto (.zip)**.
2. **Unzip the kit into your project folder.** It contains `project.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.forja/` and a `/forja` shortcut for each tool.
3. **Open your agent in that folder and run Forja:** `/forja` (Claude Code, Antigravity, Gemini CLI), the `forja` prompt (Copilot) or "run Forja" (Cursor, Codex, others). Then `/forja implement US-01` writes tests from acceptance criteria first, then code.

Offline: download only `project.md`, open your agent in the `forja` folder and ask `prepare the project in /path/to/project` (see [`AGENTS.md`](AGENTS.md)).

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
