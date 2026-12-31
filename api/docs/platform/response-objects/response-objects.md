---
area: platform
type: contract
status: current
related:
  - ../../integrations/response-objects.md
---

# Response Objects

Response objects declaram o shape do payload retornado usando a propriedade `object`.

Essa regra existe para evitar ambiguidade em consumers, especialmente quando um endpoint pode retornar mais de um shape.

## Regra

Todo response DTO novo deve declarar:

```json
{
  "object": "module.shape"
}
```

O valor de `object` deve vir do catálogo centralizado:

```text
api/src/common/models/constants/response-object.constants.ts
```

## Naming

Use identifiers estáveis separados por módulo/shape:

- `transaction.list` — `GET /transactions`
- `transaction_summary.type` e `transaction_summary.overview` — campo `summary` de `GET /transactions`
- `transaction_attachment.item` — `GET` e `POST /transactions/:id/attachments`
- `account.item` (`RESPONSE_OBJECT_TYPES.ACCOUNT_ITEM`) — `AccountResponseDto` (`POST /accounts`, `PATCH /accounts/:id` e itens de `GET /accounts`, que devolve um array)
- `account.summary` — `GET /accounts/summary`
- `account_template.item` — campo `template` de `account.item` e itens de `GET /account-templates`
- `account.list` — constante reservada, ainda sem DTO que a use
- `category.item` (`RESPONSE_OBJECT_TYPES.CATEGORY_ITEM`) — `CategoryResponseDto` (`POST /categories`, `PATCH /categories/:id`, subcategorias em `GET /categories/:id` e itens em `children[]`)
- `category.tree_item` (`RESPONSE_OBJECT_TYPES.CATEGORY_TREE_ITEM`) — `CategoryTreeItemResponseDto` (itens raiz em `GET /categories` e categoria raiz em `GET /categories/:id`)
- `category.list` (`RESPONSE_OBJECT_TYPES.CATEGORY_LIST`) — `ListCategoriesResponseDto` (`GET /categories`)
- `budget.item`, `budget.overview`, `budget.summary.current`, `budget.summary.past`, `budget.summary.future` e `budget.copy_result` — `POST`/`PATCH /budgets`, `GET /budgets` e `POST /budgets/copy`
- `fiscal_note.list` (`RESPONSE_OBJECT_TYPES.FISCAL_NOTE_LIST`) — `ListFiscalNotesResponseDto` (`GET /fiscal-notes`)
- `fiscal_note.summary` (`RESPONSE_OBJECT_TYPES.FISCAL_NOTE_SUMMARY`) — `FiscalNoteSummaryResponseDto` (itens de `GET /fiscal-notes`)
- `fiscal_note.summary_totals` (`RESPONSE_OBJECT_TYPES.FISCAL_NOTE_SUMMARY_TOTALS`) — `ListFiscalNotesSummaryDto` (campo `summary` de `GET /fiscal-notes`)
- `fiscal_note.preview` (`RESPONSE_OBJECT_TYPES.FISCAL_NOTE_PREVIEW`)
- `fiscal_note.import` (`RESPONSE_OBJECT_TYPES.FISCAL_NOTE_IMPORT`)
- `fiscal_note.item` (`RESPONSE_OBJECT_TYPES.FISCAL_NOTE_ITEM`)
- `email_verification.confirmation`, `email_verification.resend`, `email_verification.resend_status.available`, `email_verification.resend_status.blocked` e `email_verification.resend_status.already_verified` — `POST /auth/email-verification/confirm`, `POST /auth/email-verification/resend` e `GET /auth/email-verification/resend/status`
- `auth.password_change` e `auth.password_change_status` — `POST /auth/password/change` e `GET /auth/password/change/status`
- `auth_provider.email_link` — `POST /auth/providers/link/email`
- `user.changelog_seen` (`RESPONSE_OBJECT_TYPES.USER_CHANGELOG_SEEN`) — `MarkChangelogSeenResponseDto` (`POST /users/me/changelog-seen`)
- `health.readiness` (`RESPONSE_OBJECT_TYPES.HEALTH_READINESS`) — `ReadinessResponseDto` (`GET /health/readiness`)

O identifier descreve o shape, não uma classe TypeScript interna.

## Dynamic Responses

Quando um endpoint puder retornar shapes diferentes, cada shape deve ter DTO próprio e `object` próprio.

Exemplo:

- summary simples de transactions: `transaction_summary.type`;
- summary agrupado de transactions: `transaction_summary.overview`.

Consumers podem usar `object` para fazer narrowing seguro antes de acessar propriedades específicas.
