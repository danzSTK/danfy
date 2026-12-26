---
area: platform
type: guide
status: current
last_reviewed: 2026-12-26
related:
  - ./README.md
  - ./issue-standards.md
---

# Board E Fluxo De Issues — Danfy

O board [Danfy Personal Finance App](https://github.com/users/danzSTK/projects/1) é a fonte única do que está pendente, em andamento e concluído na Danfy. Ele é privado, pertence à conta `danzSTK` e reúne issues do repositório principal (`api/`, `web/` e `sefaz-relay/`) e de `danfy-infra`.

Esta regra vale para pessoas e agentes nos dois repositórios. O repositório `personal-finance-frontend` está congelado após a importação do frontend para `web/`: issues de frontend são abertas no repositório principal, com o prefixo `[WEB]`.

## Onde Fica Cada Informação

| Informação | Lugar único | Valores |
|---|---|---|
| Situação | campo `Status` do board | `Todo`, `In Progress`, `In Review`, `Done` |
| Prioridade | campo `Priority` do board | `🔴 High`, `🟡 Medium`, `🟢 Low` |
| Etapa do caminho | campo `Etapa` do board | `1 · Segurança`, `2 · Dia a dia`, `3 · Dinheiro real`, `4 · Público`, `5 · Ponte`, `6 · Open Finance e IA` |
| Módulo | campo `Module` do board, definido pelo domínio (não pelo lado `api` ou `web`) | `Auth`, `User`, `Account`, `Transaction`, `Category`, `Infra`, `Assets`, `Invoices` (módulo `fiscal-notes`), `Observability`, `Budgets` |
| Tipo | tipo nativo da issue | `Bug`, `Feature`, `Task` |
| Dependência | issue pai e sub-issues | — |

Não use label de prioridade. Não crie opção, campo ou view no board sem pedido do usuário; se nenhum módulo servir, avise.

## Caminho Por Etapas

A view **Caminho** mostra o que leva o produto até o Open Finance e a IA, na ordem de execução.

- **Ideia é rascunho no board; issue é trabalho definido.** O rascunho vira issue quando as regras de negócio estiverem fechadas.
- Só a etapa atual e a próxima são detalhadas. As seguintes ficam em um cartão por etapa.
- O que surgir no meio do caminho entra como rascunho sem `Etapa`. Quem define a etapa é o usuário.
- Issue sem `Etapa` é backlog: continua válida, mas não está no caminho.
- Modelagem e estudo ficam no Notion; decisão fechada fica na spec do repositório; situação fica só no board.

## Ao Criar Uma Issue

1. Siga os [padrões de issues](./issue-standards.md).
2. Defina o tipo nativo.
3. Garanta que ela está no board. A adição automática cobre o repositório principal; no `danfy-infra`, adicione manualmente.
4. Preencha `Priority` e `Module`. Se a prioridade não estiver clara, proponha uma e informe ao usuário.

## Fluxo

```mermaid
flowchart LR
  A[Todo] -->|começou o trabalho| B[In Progress]
  B -->|PR pronta para revisão| C[In Review]
  C -->|merge e issue fechada| D[Done]
```

- **`In Progress`:** mova ao começar. No máximo **2 issues** ao mesmo tempo; havendo duas, avise antes de começar outra.
- **`In Review`:** mova quando a PR estiver pronta para revisão.
- **`Done`:** é automático quando a issue fecha. Significa "integrada", não "em produção".
- **Trabalho interrompido:** deixe na issue um comentário curto com o que falta antes de parar.

Não há sprints. O trabalho segue a etapa e, dentro dela, a ordem da view **Caminho**, sem prazo semanal. Para retomar depois de uma pausa, use a view **Agora**.

## Fechamento Da Issue

`Closes #<numero>` só funciona em PR para a branch padrão do repositório, com no máximo 10 issues por PR.

| Repositório | Branch padrão | PR de entrega | Fechamento |
|---|---|---|---|
| `personal-finance-backend` (`api/`, `web/`, `sefaz-relay/`) | `develop` | para `develop` | automático |
| `danfy-infra` | `main` | para `main` | automático |

Para fechar issue de outro repositório, use `Closes danzSTK/<repo>#<numero>`.

PRs não entram no board. A issue mostra as PRs vinculadas.

## Comandos

O token do `gh` precisa do escopo `project` (`gh auth refresh -s project`). Sem acesso ao board, informe o usuário; não pule a etapa em silêncio.

```bash
# o que está pendente
gh project item-list 1 --owner danzSTK --limit 300 --format json \
  -q '.items[] | select(.status != "Done") | "\(.status) \(.priority) \(.module) \(.title)"'

# adicionar uma issue
gh project item-add 1 --owner danzSTK --url <url-da-issue>

# descobrir ids de campos e opções
gh project field-list 1 --owner danzSTK --format json

# alterar um campo
gh project item-edit --project-id <id-do-projeto> --id <id-do-item> \
  --field-id <id-do-campo> --single-select-option-id <id-da-opcao>
```
