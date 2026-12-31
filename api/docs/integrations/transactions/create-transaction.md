---
area: transactions
type: integration
status: current
method: POST
path: /transactions
---

# Create Transaction

Cria uma transaction para o usuário autenticado.

## Request

```http
POST /transactions
Content-Type: application/json
```

### Body - Expense

```json
{
  "accountId": "a6e1a79f-6fbd-441d-93b7-458de6cf1f35",
  "categoryId": "4d8d1ac9-6ce7-4d51-8899-6e9dfd430952",
  "type": "EXPENSE",
  "status": "EFFECTIVE",
  "amountCents": 1990,
  "date": "2026-06-23",
  "description": "Mercado"
}
```

### Body - Transfer

```json
{
  "accountId": "origin-account-id",
  "destinationAccountId": "destination-account-id",
  "type": "TRANSFER",
  "amountCents": 5000,
  "date": "2026-06-23"
}
```

### Body - Adjustment

```json
{
  "accountId": "account-id",
  "type": "ADJUSTMENT",
  "amountCents": 1000,
  "date": "2026-06-23",
  "direction": "INCREASE",
  "description": "Correção de saldo inicial"
}
```

## Campos

| Campo                  | Tipo                                           | Obrigatório                 | Regra                                                                                       |
| ---------------------- | ---------------------------------------------- | --------------------------- | ------------------------------------------------------------------------------------------- |
| `accountId`            | `uuid`                                         | Sim                         | Account ativa do usuário. Para `TRANSFER`, é a origem.                                      |
| `destinationAccountId` | `uuid`                                         | Só em `TRANSFER`            | Account ativa do usuário, diferente de `accountId`. Não pode ser enviada nos outros types.  |
| `categoryId`           | `uuid`                                         | Só em `INCOME`/`EXPENSE`    | Ver [Category](#category).                                                                  |
| `type`                 | `INCOME \| EXPENSE \| TRANSFER \| ADJUSTMENT`  | Sim                         | Imutável depois da criação.                                                                 |
| `status`               | `PENDING \| EFFECTIVE`                         | Não                         | Default `EFFECTIVE`. `PENDING` não preenche `effectiveAt` e não afeta o saldo atual.        |
| `amountCents`          | `integer`                                      | Sim                         | Valor absoluto em centavos, de `1` a `100000000000`.                                        |
| `date`                 | `DateOnly`                                     | Sim                         | `YYYY-MM-DD`.                                                                               |
| `description`          | `string \| null`                               | Não; obrigatória em `ADJUSTMENT` | Até `500` caracteres; o backend remove espaços nas pontas e trata texto vazio como `null`. |
| `direction`            | `INCREASE \| DECREASE`                         | Só em `ADJUSTMENT`         | Não pode ser enviada nos outros types.                                                      |

Campos fora dessa lista são rejeitados com `400 VALIDATION_ERROR`.

## Category

Para `INCOME` e `EXPENSE`, envie `categoryId` de uma category gerenciável retornada por `GET /categories`.

Para `TRANSFER` e `ADJUSTMENT`, não envie `categoryId`: o backend resolve a category técnica do usuário automaticamente.

## Datas

`date` é `DateOnly`: envie como string `YYYY-MM-DD`.

Não converta `date` para datetime antes de enviar. `2026-06-28` deve ser enviado exatamente como `"2026-06-28"`.

Campos como `effectiveAt`, `createdAt` e `updatedAt` são instantes UTC retornados pelo backend.

## Response

`201 Created`

Retorna o modelo de transaction.

## Limites De Valor

- `amountCents`: inteiro entre `1` e `100000000000` (R$ 1 bilhão); acima disso `400 VALIDATION_ERROR`.
- O total movimentado em cada account (`initialBalanceCents` + soma de todos os lançamentos não excluídos, incluindo transferências de entrada e saída) não pode passar de `9007199254740991` centavos. Quando passaria, a API responde `422 ACCOUNT_AMOUNT_LIMIT_EXCEEDED` e não cria o lançamento. Exiba uma mensagem pedindo para reduzir o valor ou remover lançamentos antigos.

## Erros Esperados

- `VALIDATION_ERROR` (`400`)
- `INVALID_TRANSACTION` (`400`): combinação de campos inválida (ex.: `direction` fora de `ADJUSTMENT`, `ADJUSTMENT` sem `direction` ou sem `description`, `destinationAccountId` fora de `TRANSFER`).
- `TRANSACTION_CATEGORY_UNAVAILABLE` (`400`): category inexistente, arquivada, técnica ou ausente em `INCOME`/`EXPENSE`.
- `TRANSACTION_CATEGORY_INCOMPATIBLE` (`400`): category de tipo diferente do `type` da transaction.
- `TRANSACTION_ACCOUNT_UNAVAILABLE` (`409`): account (ou destino da `TRANSFER`) inexistente, arquivada ou de outro usuário; `TRANSFER` sem destino ou com origem igual ao destino.
- `ACCOUNT_AMOUNT_LIMIT_EXCEEDED` (`422`)
