---
area: transactions
type: flow
status: current
endpoint: PATCH /transactions/:id/confirm
related:
  - ../concepts/transaction-status.md
  - ../concepts/transaction-date.md
  - ../decisions/pending-transactions-do-not-affect-current-balance.md
---

# Confirm Pending Transaction

Confirma uma transaction pendente como realizada.

## Entrada

O body pode ser vazio ou conter os mesmos campos editáveis do update (o `type` é imutável: enviá-lo retorna `400 VALIDATION_ERROR`):

- `accountId`;
- `destinationAccountId`;
- `categoryId`, somente para `INCOME` ou `EXPENSE`;
- `amountCents`;
- `date`;
- `description`;
- `direction`.

## Fluxo

1. Em transação de banco, use case busca transaction não deletada do usuário com lock (`FOR UPDATE`).
2. Use case rejeita transaction já `EFFECTIVE`.
3. Use case trava as accounts atuais e as do patch e valida as referências, conforme o `type` armazenado, resolvendo category técnica para `TRANSFER`/`ADJUSTMENT`.
4. Entidade aplica o patch opcional.
5. Entidade muda status para `EFFECTIVE`.
6. Entidade preenche `effectiveAt` com o instante da confirmação (`date` só muda se vier no patch).
7. Serviço de volume revalida `initial + soma dos lançamentos <= Number.MAX_SAFE_INTEGER` apenas quando o patch aumenta o volume de alguma account (valor maior, conta nova); confirmar sem patch não consulta o volume.
8. Repository salva e retorna a transaction.

Confirmar duas vezes não é idempotente: a segunda chamada responde `409 TRANSACTION_ALREADY_EFFECTIVE` e não altera nada.

## Impacto

Depois de confirmada, a transaction passa a afetar saldo atual conforme seu type.

## Erros

Principais codes:

- `TRANSACTION_NOT_FOUND` (`404`);
- `TRANSACTION_ALREADY_EFFECTIVE` (`409`);
- `INVALID_TRANSACTION` (`400`);
- `TRANSACTION_ACCOUNT_UNAVAILABLE` (`409`);
- `TRANSACTION_CATEGORY_UNAVAILABLE` (`400`);
- `TRANSACTION_CATEGORY_INCOMPATIBLE` (`400`);
- `ACCOUNT_AMOUNT_LIMIT_EXCEEDED` (`422`, só quando o patch aumenta o volume).
