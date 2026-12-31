---
area: transactions
type: integration
status: current
method: DELETE
path: /transactions/:id
---

# Delete Transaction

Remove uma transaction do histórico ativo.

## Response

`204 No Content`

## Regras

- `INCOME`, `EXPENSE` e `ADJUSTMENT` podem ser deletadas.
- `TRANSFER` não pode ser deletada.
- Transaction deletada não aparece nas listagens comuns.
- Transaction deletada não afeta saldo atual ou previsto.
- A nota fiscal ativa vinculada à transaction também é removida, e os anexos são enviados para remoção do storage.

## Erros Esperados

- `TRANSACTION_NOT_FOUND` (`404`): inclui transaction já deletada.
- `TRANSACTION_CANNOT_DELETE_TRANSFER` (`409`)
