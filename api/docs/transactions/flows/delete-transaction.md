---
area: transactions
type: flow
status: current
endpoint: DELETE /transactions/:id
related:
  - ../concepts/transaction-deletion.md
  - ../decisions/transactions-can-be-deleted.md
  - ../reference/invariants.md
  - ./delete-transaction-attachment.md
---

# Delete Transaction

Remove uma transaction do histórico ativo do usuário, quando a regra de domínio permitir.

## Entrada

Recebe apenas o `id` da transaction por path param.

`userId` vem da sessão autenticada.

## Fluxo

1. Em transação de banco, use case busca transaction não deletada do usuário com lock (`FOR UPDATE`).
2. Entidade valida se a transaction pode ser deletada (`TRANSFER` não pode).
3. Entidade preenche `deletedAt`.
4. Use case trava as accounts envolvidas e o repository salva a transaction.
5. Use case faz soft delete da nota fiscal ativa vinculada, se houver.
6. Use case marca os assets dos anexos em `READY` ou `FAILED` como `DELETE_PENDING` ([Delete transaction attachments](./delete-transaction-attachment.md)).
7. Controller responde `204 No Content`.

Os passos 3 a 6 acontecem na mesma transação de banco: se algum falhar, nada é deletado.

## Regras

- `TRANSFER` não pode ser deletada, pendente ou efetivada.
- `PENDING` deletada sai de pendências e projeções.
- `EFFECTIVE` deletada deixa de afetar saldo atual.
- Delete é comportamento de produto; internamente usa `deletedAt`.
- Repetir o `DELETE` para uma transaction já deletada responde `404`.

## Erros

Principais codes:

- `TRANSACTION_NOT_FOUND` (`404`);
- `TRANSACTION_CANNOT_DELETE_TRANSFER` (`409`).
