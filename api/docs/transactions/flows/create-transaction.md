---
area: transactions
type: flow
status: current
endpoint: POST /transactions
related:
  - ../concepts/transaction.md
  - ../concepts/transaction-type.md
  - ../concepts/transaction-status.md
  - ../concepts/transaction-date.md
  - ../concepts/transaction-amount.md
  - ../reference/invariants.md
---

# Create Transaction

Cria uma transaction para o usuário autenticado.

## Entrada

O controller recebe:

- `accountId`;
- `destinationAccountId` quando `type = TRANSFER`;
- `categoryId` quando `type = INCOME` ou `EXPENSE`;
- `type`;
- `status`, opcional;
- `amountCents`;
- `date`;
- `description`;
- `direction` quando `type = ADJUSTMENT`.

`userId` vem da sessão autenticada.

## Fluxo

1. DTO valida formato de entrada; `date` permanece `DateOnly` (string `YYYY-MM-DD`).
2. Use case abre uma transação de banco e trava as accounts envolvidas (`FOR UPDATE`, em ordem determinística), serializando mutações de saldo.
3. Use case valida account e destination account pelo usuário autenticado.
4. Use case valida category gerenciável para `INCOME`/`EXPENSE` ou resolve category técnica para `TRANSFER`/`ADJUSTMENT`.
5. Use case valida compatibilidade entre transaction type e category type.
6. Factory cria a entidade de domínio (`status` padrão `EFFECTIVE`).
7. Serviço de volume garante `initial + soma dos lançamentos <= Number.MAX_SAFE_INTEGER` nas accounts envolvidas (origem e, em `TRANSFER`, destino), na mesma transação e depois do lock das accounts.
8. Repository persiste a transaction.
9. Controller retorna `201 Created` com `TransactionResponseDto`.

## Regras

- `amountCents` deve ser inteiro positivo e no máximo `100_000_000_000` (R$ 1 bilhão).
- O volume de cada account envolvida não pode ultrapassar `Number.MAX_SAFE_INTEGER`; caso contrário `422 ACCOUNT_AMOUNT_LIMIT_EXCEEDED` e nada é persistido.
- `PENDING` nasce sem `effectiveAt`.
- `EFFECTIVE` (padrão) nasce com `effectiveAt` igual ao instante da criação.
- `TRANSFER` exige origem e destino diferentes.
- `TRANSFER` usa category técnica resolvida pelo backend.
- `ADJUSTMENT` exige `direction` e `description`.
- `ADJUSTMENT` usa category técnica resolvida pelo backend.
- `categoryId` enviado para `TRANSFER`/`ADJUSTMENT` é ignorado.
- `direction` só vale para `ADJUSTMENT`; `destinationAccountId` só para `TRANSFER`. Qualquer outra combinação falha com `400 INVALID_TRANSACTION`.
- Category arquivada não pode ser usada.
- Account arquivada não pode ser usada.

## Erros

Principais codes:

- `VALIDATION_ERROR` (`400`);
- `INVALID_TRANSACTION` (`400`);
- `TRANSACTION_ACCOUNT_UNAVAILABLE` (`409`): account ou destino inexistente, de outro usuário, arquivado, ou origem igual ao destino;
- `TRANSACTION_CATEGORY_UNAVAILABLE` (`400`);
- `TRANSACTION_CATEGORY_INCOMPATIBLE` (`400`);
- `ACCOUNT_AMOUNT_LIMIT_EXCEEDED` (`422`).

Se qualquer passo falha, a transação de banco é revertida e nada é persistido. Não há chave de idempotência: repetir o `POST` cria outra transaction.
