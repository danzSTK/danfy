---
area: transactions
type: decision
status: current
related:
  - ../concepts/transaction-amount.md
  - ../concepts/transaction-type.md
  - ../reference/invariants.md
  - ../../database/schema.md
---

# Transaction Amount Is Positive

## Decisão

Toda transaction armazena o valor como positivo, em centavos (`amountCents` na API e no domínio, coluna `amount_cents`).

O sinal financeiro não deve vir de número negativo.

A direção financeira deve ser definida pelo domínio, principalmente pelo `TransactionType` e por campos explícitos quando necessário.

## Contexto

Em sistemas financeiros simples, é comum representar entradas como valores positivos e saídas como valores negativos.

Essa abordagem parece prática no começo, mas cria ambiguidade conforme o domínio cresce.

Como transactions podem representar income, expense, transfer e adjustment, o número sozinho não deve carregar a semântica financeira.

## Motivos

- Evita ambiguidade na leitura do histórico.
- Impede combinações inválidas, como expense negativo ou income negativo.
- Mantém consistência entre `INCOME`, `EXPENSE`, `TRANSFER` e `ADJUSTMENT`.
- Simplifica validação de entrada.
- Facilita relatórios e cálculos derivados.
- Alinha o domínio com a constraint do banco (`CHK_transactions_amount_cents`).
- Deixa a intenção financeira explícita no type e não escondida no sinal do número.

## Consequências

Uma transaction `EXPENSE` de R$ 100 é salva como:

```text
type = EXPENSE
amountCents = 10000
```

E não como:

```text
type = EXPENSE
amountCents = -10000
```

Uma transaction `INCOME` de R$ 100 é salva como:

```text
type = INCOME
amountCents = 10000
```

Transferências devem continuar usando `amount` positivo.

A saída da account de origem e a entrada na account de destino são decididas pela regra de transferência, não por valor negativo.

Ajustes também mantêm `amount` positivo.

A direção do ajuste vem do campo `direction`, não do sinal do número.

## Regra Técnica

O domínio rejeita qualquer transaction com `amountCents <= 0` (`INVALID_TRANSACTION`) e o DTO rejeita antes (`VALIDATION_ERROR`).

O banco mantém constraint equivalente.

Regra:

```text
amount_cents > 0
```

A interpretação financeira deve vir do comportamento da transaction, não do sinal de `amount`.

## Relação Com Schema

`CHK_transactions_amount_cents` garante `amount_cents > 0`. O teto por lançamento é regra de domínio, não de banco ([Amount and volume limits](./amount-and-volume-limits.md)).

## Regra Central

`amount` é sempre valor absoluto.

O domínio decide se esse valor entra, sai, transfere ou ajusta.
