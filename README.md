# Forja

**Método para criar sistemas com IA, do escopo do cliente ao código testado.**

Uma esteira no navegador transforma a conversa com o cliente em um `project.md`. Um agente de IA de código (Claude Code, Codex, Antigravity, Gemini CLI, Copilot, Cursor…) lê esse arquivo e gera spec, decisões, plano, tarefas, identidade visual e, depois, código com testes. Funciona com qualquer LLM, em Windows, macOS e Linux, sem instalar nada.

![Esteira da Forja](assets/pipeline.jpg)

## Por que usar
- **Todo projeto passa pelo mesmo caminho:** escopo, regras de negócio, perfis e permissões, stack, público-alvo, visual e segurança, sempre no mesmo formato.
- **O rigor acompanha o risco:** projeto de baixo risco a IA conduz sozinha; projeto de alto risco tem portões onde você revisa spec, testes e diff.
- **Spec-driven:** cada critério de aceite vira teste antes do código, e cada decisão técnica vira ADR.
- **Tipo e tamanho mudam o resultado:** um portfólio pequeno não recebe a burocracia de um sistema grande; um jogo recebe GDD; uma API recebe contrato OpenAPI.
- **Stack livre:** linguagem, framework, banco, hospedagem e arquitetura são escolha sua. O que ficar em branco o agente propõe em ADR.

## Início rápido

```bash
git clone https://github.com/<seu-usuario>/forja.git
cd forja
```

Abra `index.html` no navegador (duplo clique, ou `start index.html` no Windows, `open index.html` no macOS, `xdg-open index.html` no Linux) e clique em **Abrir a esteira**.

> Se o repositório tiver o GitHub Pages ativo, dá para usar a esteira direto pelo site do projeto, sem clonar.

## Como usar

### 1. Preencha a esteira
A esteira tem até 8 etapas; as que não se aplicam ao tipo e tamanho do projeto são puladas.

1. **Tipo e risco:** web, mobile, desktop, jogo, API ou CLI; pequeno, médio ou grande; fatores de risco comuns e próprios do tipo.
2. **Resumo:** poucas linhas; a IA completa perfis, funcionalidades, regras e perguntas.
3. **Perfis e permissões:** matriz de quem pode fazer o quê.
4. **Escopo e regras:** funcionalidades, regras de negócio, integrações e respostas às perguntas da IA.
5. **Técnico:** stack, arquitetura, formato da spec e agentes.
6. **Público-alvo:** idade, contexto, dispositivo, familiaridade com tecnologia, acessibilidade.
7. **Visual:** seis direções com prévia do seu produto e verificação de contraste.
8. **Exportar:** baixe ou copie o `project.md`.

**A IA da esteira** funciona por copiar e colar: cada botão mostra um prompt para colar no ChatGPT, Gemini, Claude ou outra LLM, e um campo para colar a resposta. Também dá para preencher tudo à mão. Aberta como artefato dentro do Claude, a IA responde direto na página.

### 2. Prepare a pasta do projeto
Crie a pasta do novo projeto e salve nela o `project.md`. Abra seu agente **na pasta `forja`** e peça:

```text
prepare o projeto em /caminho/do/novo-projeto
```

O agente segue o [`AGENTS.md`](AGENTS.md): copia `agents/` para `.forja/` no projeto, cria o `AGENTS.md` do projeto e os atalhos das ferramentas que o time usa.

### 3. Rode a Forja no projeto
Abra o agente **na pasta do novo projeto**:

| Ferramenta | Como chamar |
|---|---|
| Claude Code | `/forja` |
| Antigravity | `/forja` (workflow) |
| Gemini CLI | `/forja` |
| Copilot (VS Code) | prompt `forja` no chat |
| Cursor, Codex e outros | "rode a Forja" |

- **Risco baixo:** o agente gera spec, decisões, plano, tarefas e visual de uma vez.
- **Risco alto:** o agente para em 3 portões para sua revisão: depois da spec; depois de decisões, plano, tarefas e visual; e depois de cada história implementada.

Etapas isoladas: `spec`, `decisions`, `plan`, `tasks`, `visual`.

### 4. Implemente
```text
/forja implement US-01
```
O agente escreve os testes primeiro, a partir dos critérios de aceite, e depois o código.

## O que o agente gera

```text
novo-projeto/
├─ project.md          saída da esteira
├─ AGENTS.md           regras do projeto para qualquer agente
├─ .forja/             instruções da Forja
├─ docs/
│  ├─ spec.md  stories/  questions.md  dashboard.md
│  ├─ adr/  data-model.md  plan.md  security.md  tasks.md
│  ├─ api/openapi.yaml web com back-end e API
│  └─ gdd.md  playtest.md   jogos
└─ design/
   ├─ tokens.json
   └─ preview.html
```

## Estrutura deste repositório

```text
forja/
├─ index.html          página inicial com o passo a passo
├─ pipeline.html       a esteira
├─ AGENTS.md           o que o agente faz nesta pasta
├─ agents/
│  ├─ workflow.md      etapas, tipo, tamanho, trilha, regras de web e API
│  ├─ security.md      OWASP Top 10, API Top 10, MASVS, ASVS, LLM Top 10, LGPD, controles por fator de risco
│  └─ orchestration.md papéis, vários agentes e modelo por papel
└─ adapters/           atalhos: claude, antigravity, gemini, copilot, cursor
```

## Privacidade
A esteira roda inteira no seu navegador. As respostas ficam no armazenamento local do navegador; nada é enviado a servidores da Forja, porque eles não existem. O único recurso externo carregado são as fontes do Google Fonts. Quando você usa a IA por copiar e colar, o que vai para a LLM é só o que você colar nela.

Não coloque dados reais de pacientes, clientes ou senhas no `project.md`: ele descreve o sistema, não guarda os dados dele.

## Aviso
As regras de segurança e LGPD da Forja são um ponto de partida baseado em referências públicas (OWASP, LGPD). Elas **não substituem** auditoria de segurança, revisão de código por pessoas nem orientação jurídica. Na trilha de alto risco, a revisão humana é parte obrigatória do método.

## Convenções
Nomes de arquivos, pastas, funções, ids e chaves em inglês. Textos para o usuário e conteúdo dos documentos em português.

## Contribuir
Veja [CONTRIBUTING.md](CONTRIBUTING.md). Mudanças estão no [CHANGELOG.md](CHANGELOG.md).

## Licença
[MIT](LICENSE)
