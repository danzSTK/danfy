---
area: accounts
type: concept
status: current
related:
  - ../decisions/account-balance-is-derived.md
  - ../reference/open-questions.md
  - ../../transactions/flows/balance-adjustment.md
---

# Account Balance

Saldo de account é um valor derivado do histórico.

Fórmula conceitual:

```text
initialBalanceCents + impactos de transactions
```

## Regra

O saldo não deve ser persistido como coluna na account.

O `initialBalanceCents` é a entrada inicial do cálculo. Ele é definido na criação da account e nenhum endpoint o altera depois. Correções de saldo acontecem por transações do type `ADJUSTMENT` (veja [Balance adjustment](../../transactions/flows/balance-adjustment.md)).

## Impacto Das Transactions

Para uma account específica:

- `INCOME` efetiva soma valor quando a account é a account da transaction.
- `EXPENSE` efetiva subtrai valor quando a account é a account da transaction.
- `TRANSFER` efetiva subtrai valor da account de origem e soma valor na account de destino.
- `ADJUSTMENT` efetivo soma ou subtrai conforme `direction`.

Transactions `PENDING` não afetam saldo atual. Quando a leitura informa `projectedUntil`, o saldo projetado é `initialBalanceCents` somado às transactions `EFFECTIVE` e `PENDING` com `date <= projectedUntil`.

Transactions deletadas não afetam saldo atual nem projeções.

## Snapshot

O saldo é sempre calculado na leitura (`AccountBalanceRepository`); não existe snapshot nem coluna de saldo.

## Limite De Volume

O volume da account (`initialBalanceCents` + soma de `amount_cents` de todas as transactions não deletadas em que ela participa, de qualquer status e type) não pode passar de `Number.MAX_SAFE_INTEGER`. Isso garante que saldo atual, saldo projetado e somas por período cabem em inteiro seguro. A regra é aplicada na escrita (ver [Amount and volume limits](../../transactions/decisions/amount-and-volume-limits.md)); `initialBalanceCents` de account nova é limitado a `100_000_000_000`.

## Saldo Negativo

Nenhuma regra do backend bloqueia saldo negativo: a leitura devolve o valor calculado, inclusive abaixo de zero. A política de produto continua em aberto; veja [Open questions](../reference/open-questions.md).
