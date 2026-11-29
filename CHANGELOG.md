# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/). A versão do formato do `project.md` está no campo `forja:` do cabeçalho; quando ela muda, o agente precisa da versão correspondente de `agents/`.

## [0.1.0] - 2026-11-29
Primeira versão pública. Formato do `project.md`: `forja: 4`.

### Adicionado
- Esteira (`pipeline.html`) em 8 etapas, com etapas puladas conforme tipo e tamanho.
- Tipo (`web`, `mobile`, `desktop`, `game`, `api`, `cli`), tamanho (`small`, `medium`, `large`) e trilha de risco (`low`, `high`).
- Fatores de risco comuns e por tipo, cada um ligado a controles em `agents/security.md`.
- IA na esteira por copiar e colar em qualquer LLM, ou integrada quando aberta como artefato do Claude.
- Matriz de permissões por perfil, integrações, público-alvo e seis direções visuais com verificação de contraste WCAG.
- `agents/workflow.md`: etapas `spec`, `decisions`, `plan`, `tasks`, `visual`, `implement`, com 3 portões de revisão na trilha alta.
- `agents/orchestration.md`: papéis, paralelismo e modelo por papel.
- Atalhos para Claude Code, Antigravity, Gemini CLI, Copilot e Cursor; Codex e outros via `AGENTS.md`.
- Opção de saída compatível com GitHub Spec Kit.
