---
area: transactions
type: reference
status: current
related:
  - ../../database/schema.md
  - ./invariants.md
  - ../concepts/transaction-attachment.md
---

# Schema

Esta nota acompanha o schema atual de `transactions`.

A fonte de detalhe completa é [Schema do Banco](../../database/schema.md).

## Estado Atual

A tabela `transactions` representa lançamentos financeiros do usuário.

Ela suporta:

- `INCOME`;
- `EXPENSE`;
- `TRANSFER`;
- `ADJUSTMENT`.

Ela também diferencia:

- `PENDING`: previsão, não afeta saldo atual;
- `EFFECTIVE`: realidade financeira, afeta saldo atual quando não deletada.

## Colunas Principais

- `id`: identificador da transaction.
- `user_id`: dono da transaction.
- `account_id`: account principal; em transferência, é a origem.
- `destination_account_id`: destino quando `type = TRANSFER`.
- `category_id`: category usada para classificar a transaction.
- `type`: natureza financeira.
- `status`: previsão ou efetivada.
- `amount_cents`: valor absoluto em centavos.
- `date`: data financeira principal.
- `effective_at`: momento em que a transaction virou realidade financeira.
- `description`: observação; obrigatória para `ADJUSTMENT`.
- `direction`: `INCREASE` ou `DECREASE`, somente para `ADJUSTMENT`.
- `deleted_at`: soft delete técnico.

## Checks Relevantes

- `amount_cents > 0`;
- `PENDING` exige `effective_at IS NULL`;
- `EFFECTIVE` exige `effective_at IS NOT NULL`;
- `TRANSFER` exige `destination_account_id` diferente de `account_id`;
- não-`TRANSFER` exige `destination_account_id IS NULL`;
- `ADJUSTMENT` exige `direction IS NOT NULL`;
- não-`ADJUSTMENT` exige `direction IS NULL`;
- `ADJUSTMENT` exige `description IS NOT NULL` e não vazia;
- `TRANSFER` não pode ser soft-deletada (`CHK_transactions_transfer_not_deleted`);
- `type` e `status` restritos aos valores do domínio (`CHK_transactions_type`, `CHK_transactions_status`).

## Índices Relevantes

Todos parciais em `deleted_at IS NULL`:

- listagem por usuário/data/id (`idx_transactions_user_date_id`);
- filtro por status (`idx_transactions_user_status_date`);
- cálculo por account principal efetivada (`idx_transactions_account_effective`);
- cálculo por destination account efetivada (`idx_transactions_destination_account_effective`);
- consulta por category (`idx_transactions_category_date`).

## `transaction_attachments`

Associação da galeria de comprovantes: uma linha por anexo, ligando uma transaction a um asset do bucket privado.

- `id`, `transaction_id`, `asset_id`, `position` (`smallint`), `created_at`, `updated_at`;
- `transaction_id -> transactions.id ON DELETE CASCADE` e `asset_id -> assets.id ON DELETE RESTRICT`;
- `UQ_transaction_attachments_transaction_asset`: o mesmo asset não entra duas vezes na mesma transaction;
- `UQ_transaction_attachments_transaction_position`: posição única por transaction (`DEFERRABLE INITIALLY DEFERRED`, para trocar posições de uma vez);
- `CHK_transaction_attachments_position`: `position` de `0` a `2`.

O limite de 3 anexos decorre desse `CHECK`; a regra "só `INCOME`/`EXPENSE`" é do domínio. Veja [Transaction attachment](../concepts/transaction-attachment.md).
## Observação

O banco protege invariantes estruturais, mas as regras de ownership, account arquivada, category arquivada, compatibilidade category/type e os tetos de valor e de volume por account pertencem à aplicação/domínio.
