---
area: transactions
type: flow
status: deprecated
related:
  - ../concepts/transaction-deletion.md
  - ../decisions/transactions-can-be-deleted.md
---

# Archive Transaction

Este fluxo não existe: transactions não são arquivadas. Não há rota, campo ou estado de arquivamento no módulo.

## Decisão

Transaction representa histórico financeiro.

Se o usuário precisa remover uma transaction do histórico ativo, o comportamento de produto é delete.

Archive é usado para cadastros como account e category, não para transaction.

## Referência

Use:

- [Transaction deletion](../concepts/transaction-deletion.md)
- [Transactions can be deleted](../decisions/transactions-can-be-deleted.md)
- [Delete transaction](./delete-transaction.md)
