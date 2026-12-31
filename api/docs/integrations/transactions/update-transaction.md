---
area: transactions
type: integration
status: current
method: PATCH
path: /transactions/:id
---

# Update Transaction

Atualiza dados editáveis de uma transaction.

Esta rota não muda `status`. Para efetivar uma pendência, use [Confirm transaction](./confirm-transaction.md).

## Body

Todos os campos são opcionais, mas pelo menos um deve ser enviado.

```json
{
  "amountCents": 2500,
  "date": "2026-06-24",
  "description": "Valor corrigido"
}
```

Também podem ser enviados:

- `accountId`;
- `destinationAccountId`, somente para `TRANSFER`;
- `categoryId`, somente para `INCOME`/`EXPENSE`;
- `direction`, somente para `ADJUSTMENT`.

Os campos têm as mesmas regras de [Create transaction](./create-transaction.md#campos) (`amountCents` de `1` a `100000000000`, `description` com até `500` caracteres). `description: null` limpa a descrição, exceto em `ADJUSTMENT`, que exige descrição. Os demais campos não aceitam `null`.

O `type` é imutável depois da criação: enviar `type` nesta rota retorna `400 VALIDATION_ERROR`. Para corrigir o tipo de um lançamento, exclua-o e crie outro com o tipo certo. Uma `TRANSFER` não pode ser excluída; corrija-a com uma transferência reversa.

Em `TRANSFER` e `ADJUSTMENT` não envie `categoryId`: o backend mantém a category técnica.

## Response

`200 OK`

Retorna o modelo atualizado.

## Erros Esperados

- `VALIDATION_ERROR` (`400`; inclui o envio de `type`)
- `TRANSACTION_NOT_FOUND` (`404`)
- `TRANSACTION_UPDATE_EMPTY` (`409`): nenhum campo enviado.
- `INVALID_TRANSACTION` (`400`)
- `TRANSACTION_ACCOUNT_UNAVAILABLE` (`409`)
- `TRANSACTION_CATEGORY_UNAVAILABLE` (`400`)
- `TRANSACTION_CATEGORY_INCOMPATIBLE` (`400`)
- `ACCOUNT_AMOUNT_LIMIT_EXCEEDED` (`422`)
