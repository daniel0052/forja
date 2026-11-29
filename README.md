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

## Como usar: 3 passos

Não precisa clonar nem instalar nada.

### 1. Preencha a esteira
Abra **https://daniel0052.github.io/forja/** e clique em **Abrir a esteira**. Responda as etapas e, no fim, escolha a ferramenta de IA que vai usar e clique em **Baixar kit do projeto (.zip)**.

### 2. Descompacte o kit na pasta do projeto
Crie uma pasta para o projeto (ex.: `Documentos/meu-portfolio`) e descompacte o kit dentro dela:

```text
meu-portfolio/
├─ project.md                 suas respostas da esteira
├─ AGENTS.md                  avisa o agente que existe a Forja
├─ CLAUDE.md  GEMINI.md       o mesmo aviso, para Claude Code e Gemini
├─ .forja/                    tudo da Forja fica aqui
│  ├─ workflow.md  security.md  orchestration.md
│  └─ adapters/               atalhos de todas as ferramentas
└─ .agents/workflows/forja.md atalho /forja só da ferramenta escolhida (aqui, Antigravity)
```

O atalho precisa ficar fora de `.forja/` porque cada ferramenta só procura no lugar dela (Claude Code em `.claude/commands/`, Antigravity em `.agents/workflows/`, Gemini em `.gemini/commands/`, Copilot em `.github/prompts/`, Cursor em `.cursor/rules/`). Escolhendo "Codex ou outra", o kit não traz atalho e você pede "rode a Forja".

O que **não** vem para o projeto: a esteira, o README, a licença e o resto do repositório da Forja. Eles são a ferramenta; o projeto recebe só o que o agente lê.

Pastas que começam com ponto podem ficar ocultas no explorador de arquivos. É normal: o agente enxerga.

### 3. Abra seu agente na pasta e rode a Forja

| Ferramenta | Como chamar |
|---|---|
| Claude Code | `/forja` |
| Antigravity | `/forja` |
| Gemini CLI | `/forja` |
| Copilot (VS Code) | prompt `forja` no chat |
| Cursor, Codex e outros | "rode a Forja" |

- **Risco baixo:** o agente gera spec, decisões, plano, tarefas e visual de uma vez.
- **Risco alto:** o agente para em 3 portões para sua revisão: depois da spec; depois de decisões, plano, tarefas e visual; e depois de cada história implementada.

Depois, implemente história por história:

```text
/forja implement US-01
```

O agente escreve os testes primeiro, a partir dos critérios de aceite, e depois o código. Para refazer só uma parte: `/forja spec`, `/forja decisions`, `/forja plan`, `/forja tasks` ou `/forja visual`.

## Começar um projeto a partir do modelo
A Forja é um **repositório modelo**: serve para criar projetos, não para receber o código deles. Para ter a esteira e as instruções dentro do seu projeto, crie um repositório novo a partir dela:

- **Pelo GitHub:** botão **Use this template → Create a new repository**.
- **Pelo terminal** (GitHub CLI):

  ```bash
  gh repo create meu-projeto --template daniel0052/forja --private --clone
  ```

O repositório novo é seu, sem o histórico da Forja e sem ligação com ela: seus pushes vão para o seu projeto.

> **Não use `git clone` da Forja para começar um projeto.** O clone fica ligado a este repositório (`origin`). Se já clonou, desligue antes de qualquer push:
> ```bash
> git remote remove origin
> ```
> Use `git clone` só para contribuir com a própria Forja (veja [CONTRIBUTING.md](CONTRIBUTING.md)).

## Usar sem internet
Crie seu projeto a partir do modelo (seção acima) e abra `pipeline.html` no navegador (duplo clique). O kit funciona igual quando há internet para montar o `.zip`. Sem internet, use **Baixar só o project.md** e, com o agente aberto na pasta `forja`, peça:

```text
prepare o projeto em /caminho/do/projeto
```

O agente segue o [`AGENTS.md`](AGENTS.md) e copia as instruções para o projeto.

## A esteira em detalhe
Até 8 etapas; as que não se aplicam ao tipo e tamanho do projeto são puladas.

1. **Tipo e risco:** web, mobile, desktop, jogo, API ou CLI; pequeno, médio ou grande; fatores de risco comuns e próprios do tipo.
2. **Resumo:** poucas linhas; a IA completa perfis, funcionalidades, regras e perguntas.
3. **Perfis e permissões:** matriz de quem pode fazer o quê.
4. **Escopo e regras:** funcionalidades, regras de negócio, integrações e respostas às perguntas da IA.
5. **Técnico:** stack, arquitetura, formato da spec e agentes.
6. **Público-alvo:** idade, contexto, dispositivo, familiaridade com tecnologia, acessibilidade.
7. **Visual:** seis direções com prévia do seu produto e verificação de contraste.
8. **Baixar kit:** o `.zip` com o `project.md` e as instruções; ou só o `project.md`.

**A IA da esteira** funciona por copiar e colar: cada botão mostra um prompt para colar no ChatGPT, Gemini, Claude ou outra LLM, e um campo para colar a resposta. Também dá para preencher tudo à mão. Campos vazios são avisados antes de baixar; o agente supõe e registra cada um como dúvida.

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
