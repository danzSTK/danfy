---
area: transactions
type: index
status: current
related:
  - ../accounts/README.md
  - ../categories/README.md
  - ../database/schema.md
  - ../integrations/transactions/README.md
  - ../fiscal-notes/README.md
  - ../assets/README.md
  - ../storage/README.md
---

# Transactions

Este diretório documenta as regras de negócio, decisões arquiteturais e fluxos internos do domínio de transactions.

`transactions` registra os lançamentos financeiros do usuário autenticado: receitas, despesas, transferências entre accounts próprias e ajustes de saldo.

O módulo cobre criação, listagem com resumo, busca por id, atualização, confirmação de pendência, delete de lançamentos que não sejam transferência, reajuste de saldo por saldo alvo e a galeria de comprovantes (anexos) de receitas e despesas.

Para o contrato HTTP consumido pelo frontend, use [Transactions integration](../integrations/transactions/README.md).

## Mapa

### Conceitos

- [Transaction](./concepts/transaction.md)
- [Transaction type](./concepts/transaction-type.md)
- [Transaction status](./concepts/transaction-status.md)
- [Transaction date](./concepts/transaction-date.md)
- [Transaction amount](./concepts/transaction-amount.md)
- [Transaction deletion](./concepts/transaction-deletion.md)
- [Transaction attachment (Galeria)](./concepts/transaction-attachment.md)

### Fluxos

- [Create transaction](./flows/create-transaction.md)
- [Update transaction](./flows/update-transaction.md)
- [Delete transaction](./flows/delete-transaction.md)
- [Archive transaction (descontinuado)](./flows/archive-transaction.md)
- [Confirm pending transaction](./flows/confirm-pending-transaction.md)
- [Balance adjustment](./flows/balance-adjustment.md)
- [Add transaction attachments (Upload e Otimização)](./flows/add-transaction-attachment.md)
- [Delete transaction attachments (Individual e em Cascata)](./flows/delete-transaction-attachment.md)

### Decisões

- [Transaction amount is positive](./decisions/transaction-amount-is-positive.md)
- [Pending transactions do not affect current balance](./decisions/pending-transactions-do-not-affect-current-balance.md)
- [Transfers are neutral](./decisions/transfers-are-neutral.md)
- [Adjustments are technical transactions](./decisions/adjustments-are-technical-transactions.md)
- [Transactions can be deleted](./decisions/transactions-can-be-deleted.md)
- [Private bucket and Presigned URLs](./decisions/private-bucket-and-presigned-urls.md)
- [Attachment limits and types](./decisions/attachment-limits-and-types.md)
- [Amount and volume limits](./decisions/amount-and-volume-limits.md)

### Referência

- [Invariants](./reference/invariants.md)
- [Schema](./reference/schema.md)
- [Open questions](./reference/open-questions.md)

## Estado Atual

Implementado:

- tabela `transactions` com vínculo a `users`, `accounts` e `categories`;
- `amount_cents > 0` protegido por constraint, e tetos de valor por lançamento e de volume por account aplicados no domínio ([Amount and volume limits](./decisions/amount-and-volume-limits.md));
- types `INCOME`, `EXPENSE`, `TRANSFER` e `ADJUSTMENT`, imutáveis depois da criação;
- status `PENDING` e `EFFECTIVE`, com confirmação de pendência (`PATCH /transactions/:id/confirm`);
- `GET /transactions` com paginação, ordenação por data, filtros por status, type, account (origem ou destino), category (com subcategorias por padrão) e período, busca textual `search` na descrição e `summary` calculado sobre o mesmo filtro; sem `type`, a listagem traz só `INCOME` e `EXPENSE`;
- `GET /transactions/:id`, `PATCH /transactions/:id` e `DELETE /transactions/:id` (soft delete por `deleted_at`; `TRANSFER` não pode ser deletada);
- reajuste automático de saldo por saldo alvo (`POST /transactions/balance-adjustments`), com cálculo do delta e lock transacional na account;
- tabela `transaction_attachments` com galeria ordenada de até 3 comprovantes privados por transação (`INCOME`/`EXPENSE`): upload, listagem com Presigned URLs, reordenação (`PATCH /transactions/:id/attachments/positions`), remoção individual e otimização assíncrona via BullMQ;
- `attachmentsCount` e `hasFiscalNote` na resposta de transação; `DELETE /transactions/:id` também marca a nota fiscal ativa da despesa como removida (veja [Fiscal notes](../fiscal-notes/README.md));
- endpoints HTTP protegidos em `TransactionsController` e `TransactionAttachmentsController`.

Não existem em transactions: arquivamento, recorrência, parcelamento, fatura de cartão e estorno.

## Limite Desta Documentação

Este diretório não deve documentar regras profundas de `accounts`, `categories`, cartão de crédito, faturas, recorrência, investimentos ou relatórios avançados.

Quando uma transaction depender desses domínios, esta documentação deve referenciar a documentação dona da regra em vez de duplicá-la.
