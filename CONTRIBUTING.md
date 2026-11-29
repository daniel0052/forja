# Como contribuir

Obrigado pelo interesse. A Forja é só HTML, Markdown e JavaScript sem dependências: não há build nem instalação.

> Para **usar** a Forja num projeto seu, não faça fork nem clone: use **Use this template** (veja o README). Fork e clone são para contribuir com a própria Forja, via pull request.

## Onde mexer
| Quero mudar… | Arquivo |
|---|---|
| O que o agente gera, etapas, portões | `agents/workflow.md` |
| Controles de segurança, fatores de risco | `agents/security.md` (e a lista `TYPE_RISK_FACTORS` em `pipeline.html`) |
| Papéis e modelos | `agents/orchestration.md` |
| Perguntas, etapas e prompts da esteira | `pipeline.html` |
| Página inicial | `index.html` |
| Suporte a uma nova ferramenta de IA | `adapters/<ferramenta>/` e a tabela em `AGENTS.md` |

## Convenções
- Nomes de arquivos, pastas, funções, ids e chaves em inglês; textos para o usuário em português.
- `agents/` é neutro: nada que só funcione numa LLM específica.
- Se mudar o formato do `project.md`, suba o número em `forja:` no `buildMarkdown` da esteira, atualize `agents/workflow.md` e registre no `CHANGELOG.md`.

## Testar
1. Abra `pipeline.html` no navegador e passe pelos tipos e tamanhos que sua mudança afeta. O console não pode ter erros.
2. Para mudanças no workflow, rode a Forja num projeto de teste com pelo menos um agente e descreva o resultado no PR.

## Pull requests
Um assunto por PR, explicando o problema e como testou. Para mudanças grandes, abra uma issue antes.
