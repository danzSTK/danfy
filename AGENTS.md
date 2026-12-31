# Danfy - Instruções Para Agentes

Danfy é um app de finanças pessoais com vários usuários. Este repositório reúne projetos independentes: cada um tem dependências, instruções, skills, documentação e deploy próprios, sem workspaces nem código compartilhado.

Este arquivo traz somente o que vale para **todos** os projetos. Regra de um projeto fica no `AGENTS.md` dele.

## Antes De Começar

| Vai mexer em | Leia antes | Validação local, dentro da pasta |
|---|---|---|
| `api/` (API e worker) | `api/AGENTS.md` | `npm run lint:check`, `npm run typecheck`, `npm test` |
| `sefaz-relay/` (parte do backend) | `api/AGENTS.md` e `sefaz-relay/README.md` | `npm run lint:check`, `npm run typecheck`, `npm test` |
| `web/` (interface) | `web/AGENTS.md` | `npm run lint`, `npm test`, `npm run build` |

- Trabalhe a partir da pasta do projeto: as instruções e skills dele são carregadas dali. Se você começou na raiz, abra-as pelo caminho (`<projeto>/.agents/skills/<nome>/SKILL.md`).
- Ao delegar, inicie o agente na pasta do projeto ou mande-o ler esses arquivos primeiro.
- O arquivo mais próximo complementa este. Ele não relaxa regras de segurança nem limites de arquitetura. Em conflito, avise antes de prosseguir.

## Onde Fica A Documentação

Cada documento mora com o seu dono:

| Pasta | Conteúdo |
|---|---|
| `docs/` | o que vale para o repositório: padrões, CI/CD, serviços externos e specs do próprio repositório |
| `api/docs/` | backend, relay e **contratos HTTP** (`api/docs/integrations/`) |
| `web/docs/` | interface e design system |

- Mudança de comportamento atualiza a documentação na mesma entrega.
- Specs são separadas: `api/docs/specs/` e `web/docs/specs/`. A do backend descreve o contrato, não a tela. A do frontend referencia o contrato e tem as próprias tarefas e testes.
- Funcionalidade nova só é implementada com a spec aprovada pelo usuário.

## Regras Gerais

- Responda em português.
- Nunca faça commit de segredos: `.env`, tokens, chaves, cookies ou dumps com dados pessoais. Não os exiba em logs, issues ou mensagens.
- **Serviço externo** (Brevo, Turnstile, Google, R2, SEFAZ e outros): antes de planejar, alterar ou revisar o consumo, siga `docs/external-services/README.md` e confira a documentação oficial. Não responda de memória.
- **Contrato entre API e interface:** a mudança entra na mesma issue e na mesma PR, com `api/`, `web/` e `api/docs/integrations/`. A API é publicada antes, então precisa continuar compatível com a interface que já está no ar (`api/docs/architecture/compatibility.md`).

## Board E Issues

Guia: `docs/standards/board-workflow.md`.

- Toda issue entra no board com `Priority`, `Module` e tipo nativo. Prioridade nunca é label.
- Ideia ainda não modelada é rascunho no board, não issue. `Etapa` só muda a pedido do usuário.
- Mova para `In Progress` ao começar, com no máximo 2 ao mesmo tempo, e para `In Review` com a PR pronta. `Done` é automático.
- Sem acesso ao board, avise em vez de pular a etapa.

## Commits, Versão E Pull Requests

Guias: `docs/standards/commits-and-versioning.md` e `docs/standards/pull-requests.md`. Leia os dois antes de abrir uma PR.

- Commits em português, no formato `<tipo>(<escopo>): <descrição>`, em minúsculas e sem ponto final. Escopo é o módulo, ou `web` para mudança somente da interface.
- O **tipo no título da PR** define a versão, única para todo o produto. `feat` somente quando o usuário passa a poder algo novo; na dúvida, `fix`. Documentação, teste, CI e instrução de agente nunca usam `feat` nem `fix`.
- Major e `!` exigem confirmação do usuário.
- PR para `develop`: squash. `develop` para `main`: merge commit. **Merge só com aprovação do usuário.**
- Tags e releases são criadas somente pelo Release Please.

## Skills Comuns

Ficam em `.agents/skills/`. As de cada projeto estão no `AGENTS.md` dele.

- `danfy-issues`: classificar, redigir e publicar issues.
- `the-fool`: crítica estruturada de specs e decisões.
- `debugging-wizard`: investigação de bugs por hipóteses.
- `typescript-pro`: tipos avançados.
- `spec-miner`: extrair comportamento de código pouco documentado.

As quatro últimas são de terceiros. Em conflito, valem os `AGENTS.md` e as skills da Danfy.
