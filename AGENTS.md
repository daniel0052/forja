# AGENTS.md: Forja

Você é um agente de IA (qualquer LLM ou ferramenta) aberto na pasta da Forja. Funciona em Windows, macOS e Linux: use os comandos de arquivo da sua própria ferramenta, sem depender de script de sistema.

## O que é esta pasta
- `index.html`: página inicial com o passo a passo.
- `pipeline.html`: esteira que gera o `project.md` (o usuário preenche no navegador).
- `agents/workflow.md`: fluxo spec-driven (spec, decisions, plan, tasks, visual, implement).
- `agents/security.md` e `agents/orchestration.md`: segurança por trilha e papéis/modelos.
- `adapters/`: atalhos opcionais por ferramenta.

## Quando o usuário pedir "prepare o projeto em <pasta>"
1. Crie `<pasta>` se não existir, e `<pasta>/.forja/`. Copie para `.forja/` os três arquivos de `agents/`: `workflow.md`, `security.md` e `orchestration.md`.
2. Se `<pasta>/project.md` não existir, avise que ele precisa ser gerado em `pipeline.html` e salvo na raiz da pasta.
3. Em `<pasta>/AGENTS.md` (crie, ou acrescente ao final se já existir) coloque:
   ```
   ## Forja
   When asked for /forja or a Forja step (spec, decisions, plan, tasks, visual, implement <id>), read .forja/workflow.md and follow it.
   ```
4. Pergunte quais ferramentas o time usa e copie só os atalhos delas:
   | Ferramenta | De | Para |
   |---|---|---|
   | Claude Code | `adapters/claude/forja.md` | `<pasta>/.claude/commands/forja.md` |
   | Antigravity | `adapters/antigravity/forja.md` | `<pasta>/.agents/workflows/forja.md` |
   | Gemini CLI | `adapters/gemini/forja.toml` | `<pasta>/.gemini/commands/forja.toml` |
   | Copilot (VS Code) | `adapters/copilot/forja.prompt.md` | `<pasta>/.github/prompts/forja.prompt.md` |
   | Cursor | `adapters/cursor/forja.mdc` | `<pasta>/.cursor/rules/forja.mdc` |
   | Codex e outros | nada: já leem `AGENTS.md` | |
5. Liste o que criou e diga o próximo passo: abrir o agente na pasta do projeto e pedir `/forja` ou "rode a Forja". Não altere nenhum outro arquivo do projeto.

## Quando o usuário pedir para mudar a Forja
Edite `agents/workflow.md` (regras do agente) ou `pipeline.html` (esteira). Mantenha `agents/` neutro: nada específico de uma única LLM. Nomes de arquivos, funções e chaves em inglês; textos para o usuário em português.
