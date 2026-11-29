# AGENTS.md: Forja

Você é um agente de IA (qualquer LLM ou ferramenta) aberto na pasta da Forja. Funciona em Windows, macOS e Linux: use os comandos de arquivo da sua própria ferramenta, sem depender de script de sistema.

## O que é esta pasta
- `index.html`: página inicial com o passo a passo.
- `pipeline.html`: esteira que gera o `project.md` (o usuário preenche no navegador).
- `agents/workflow.md`: fluxo spec-driven (spec, decisions, plan, tasks, visual, implement).
- `agents/security.md` e `agents/orchestration.md`: segurança por trilha e papéis/modelos.
- `adapters/`: atalhos opcionais por ferramenta.

## Quando o usuário pedir "prepare o projeto em <pasta>"
Este é o caminho sem internet. O normal é o usuário baixar o **kit** na última etapa da esteira, que já traz tudo isto. Crie exatamente os mesmos arquivos do kit, sempre todos, sem perguntar por ferramenta:

| Criar em `<pasta>` | Conteúdo |
|---|---|
| `.forja/workflow.md`, `.forja/security.md`, `.forja/orchestration.md` | cópia de `agents/` |
| `AGENTS.md` | o bloco abaixo (crie, ou acrescente ao final se já existir) |
| `CLAUDE.md`, `GEMINI.md` | uma linha: `Read and follow AGENTS.md.` (se já existir, acrescente a linha) |
| `.claude/commands/forja.md` | cópia de `adapters/claude/forja.md` |
| `.agents/workflows/forja.md` | cópia de `adapters/antigravity/forja.md` |
| `.gemini/commands/forja.toml` | cópia de `adapters/gemini/forja.toml` |
| `.github/prompts/forja.prompt.md` | cópia de `adapters/copilot/forja.prompt.md` |
| `.cursor/rules/forja.mdc` | cópia de `adapters/cursor/forja.mdc` |

Bloco do `AGENTS.md`:
```
## Forja
When asked for /forja or a Forja step (spec, decisions, plan, tasks, visual, implement <id>), read .forja/workflow.md and follow it.
```

Se `<pasta>/project.md` não existir, avise que ele precisa ser gerado em `pipeline.html` e salvo na raiz da pasta. No fim, liste o que criou e diga o próximo passo: abrir o agente na pasta do projeto e pedir `/forja` ou "rode a Forja". Não altere nenhum outro arquivo do projeto.

A lista de arquivos é a mesma de `KIT_FILES` em `pipeline.html`: se mudar uma, mude a outra.

## Quando o usuário pedir para mudar a Forja
Edite `agents/workflow.md` (regras do agente) ou `pipeline.html` (esteira). Mantenha `agents/` neutro: nada específico de uma única LLM. Nomes de arquivos, funções e chaves em inglês; textos para o usuário em português.
