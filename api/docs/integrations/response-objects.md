---
area: integrations
type: contract
status: current
related:
  - ../platform/response-objects/README.md
---

# Response Objects

Responses JSON podem declarar o shape retornado com a propriedade `object`.

Consumers devem usar `object` para identificar o payload antes de acessar propriedades específicas, principalmente em endpoints com response dinâmico.

## Exemplo

```json
{
  "object": "transaction.list",
  "data": [],
  "summary": {
    "object": "transaction_summary.overview"
  }
}
```

## Identifiers

Identifiers seguem o padrão `module.shape` ou `module_context.shape`.

Valores:

| Object                         | Uso                                                                                  |
| ------------------------------ | ------------------------------------------------------------------------------------ |
| `transaction.list`             | Response raiz de `GET /transactions`.                                                |
| `transaction_attachment.item`  | Item de anexo retornado por `GET` e `POST /transactions/:id/attachments`.            |
| `transaction_summary.type`     | Summary simples quando `GET /transactions` recebe `type`.                            |
| `transaction_summary.overview` | Summary agrupado quando `GET /transactions` não recebe `type`.                       |
| `account.item`                 | Conta (`POST /accounts`, `PATCH /accounts/:id` e cada item do array devolvido por `GET /accounts`). |
| `account.summary`              | Resumo de saldo de `GET /accounts/summary`.                                          |
| `account_template.item`        | Template institucional (`GET /account-templates` e campo `template` de `account.item`). |
| `account.list`                 | Valor reservado: nenhuma resposta o usa hoje (`GET /accounts` devolve um array de `account.item`). |
| `category.item`                | Categoria plana (`POST /categories`, `PATCH /categories/:id`, subcategoria em `GET /categories/:id` e elementos de `children[]`). |
| `category.tree_item`           | Categoria raiz com `children[]` (itens de `GET /categories` e raiz em `GET /categories/:id`). |
| `category.list`                | Response raiz paginado de `GET /categories`.                                         |
| `fiscal_note.preview`          | Pré-visualização sanitizada e sugestão de despesa de `POST /fiscal-notes/preview`.   |
| `fiscal_note.import`           | Resposta atômica (`transaction` + `fiscalNote`) de `POST /fiscal-notes/import`.       |
| `fiscal_note.item`             | Detalhe completo de `FiscalNote` (`GET /fiscal-notes/:id`, `GET`/`POST /transactions/:id/fiscal-note` e `fiscalNote` de `import`). |
| `fiscal_note.list`             | Response raiz paginado de `GET /fiscal-notes`.                                       |
| `fiscal_note.summary`          | Item leve de listagem em `data[]` de `GET /fiscal-notes` (sem `items[]`/`payments[]`). |
| `fiscal_note.summary_totals`   | Totais financeiros agregados no campo `summary` de `GET /fiscal-notes`.              |
| `user.changelog_seen`          | Confirmação de leitura do changelog em `POST /users/me/changelog-seen`.              |
| `email_verification.confirmation` | Confirmação de e-mail em `POST /auth/email-verification/confirm`.                 |
| `email_verification.resend`    | Resultado do reenvio de `POST /auth/email-verification/resend` (`202`, ou `200` se o e-mail já está verificado). |
| `email_verification.resend_status.available` | Estado do reenvio em `GET /auth/email-verification/resend/status`: reenvio disponível. |
| `email_verification.resend_status.blocked` | Estado do reenvio: bloqueado (`available: false`, com `retryAfterSeconds`).   |
| `email_verification.resend_status.already_verified` | Estado do reenvio: e-mail já verificado.                      |
| `auth.password_change`         | Resultado de `POST /auth/password/change`.                                           |
| `auth.password_change_status`  | Estado de alteração de senha em `GET /auth/password/change/status`.                |
| `auth_provider.email_link`     | Confirmação de `POST /auth/providers/link/email`.                                    |
| `budget.item`                  | Item de orçamento persistido (`POST`/`PATCH /budgets`) e cada item/subcategoria em `GET /budgets`. |
| `budget.overview`              | Response raiz do painel mensal consolidado de `GET /budgets`.                        |
| `budget.summary.current`       | Resumo financeiro (`Safe-to-Spend`) quando `periodType = "CURRENT"` em `GET /budgets`. |
| `budget.summary.past`          | Resumo de fechamento histórico quando `periodType = "PAST"` em `GET /budgets`.       |
| `budget.summary.future`        | Resumo de planejamento futuro quando `periodType = "FUTURE"` em `GET /budgets`.      |
| `budget.copy_result`           | Relatório detalhado da cópia idempotente entre meses em `POST /budgets/copy`.        |
| `health.readiness`             | Estado mínimo (`up`/`down`) das dependências críticas em `GET /health/readiness` (`200` ou `503`). |

## Regra Para Consumers

Não assuma que uma propriedade existe sem conferir o `object` quando o endpoint documentar mais de um shape possível.
