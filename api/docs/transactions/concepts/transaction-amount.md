---
area: transactions
type: concept
status: current
related:
  - ./transaction.md
  - ./transaction-type.md
  - ../decisions/transaction-amount-is-positive.md
  - ../decisions/amount-and-volume-limits.md
---

# Transaction Amount

Transaction amount representa o valor monetário do lançamento.

Toda transaction armazena o valor como positivo, em centavos (`amountCents`, coluna `amount_cents`).

O tipo da transaction define como esse valor afeta o histórico financeiro.

## Objetivo

O objetivo do amount é registrar quanto dinheiro está envolvido no lançamento.

Ele não deve carregar sozinho a direção financeira.

A direção deve vir do type da transaction e, quando necessário, de campos próprios da modelagem.

## Limites

- `amountCents` é inteiro seguro com `1 <= amountCents <= 100_000_000_000` (R$ 1 bilhão), em DTO e domínio.
- O volume de cada account (`initialBalanceCents` + soma dos `amountCents` não deletados) não pode ultrapassar `Number.MAX_SAFE_INTEGER`; escritas que o ultrapassariam falham com `422 ACCOUNT_AMOUNT_LIMIT_EXCEEDED`.

Detalhes em [Amount and volume limits](../decisions/amount-and-volume-limits.md).

## Regra Principal

`amountCents` deve ser sempre maior que zero.

Exemplo correto:

```text
type = EXPENSE
amountCents = 10000
```

Exemplo errado:

```text
type = EXPENSE
amountCents = -10000
```

Uma despesa de R$ 100 é salva como `amountCents = 10000`.

O domínio decide que esse valor diminui saldo porque o type é `EXPENSE`.

## Impacto Por Type

### `INCOME`

`amount` representa o valor que entra.

Quando a transaction estiver efetivada, esse valor aumenta o saldo da account.

### `EXPENSE`

`amount` representa o valor que sai.

Quando a transaction estiver efetivada, esse valor diminui o saldo da account.

### `TRANSFER`

`amount` representa o valor movimentado entre accounts do mesmo usuário.

A mesma quantia sai da account de origem e entra na account de destino.

Transferência não deve usar valor negativo para representar saída.

### `ADJUSTMENT`

`amount` representa o valor da correção.

A direção vem do campo `direction` (`INCREASE` ou `DECREASE`), exclusivo de `ADJUSTMENT`. Veja [Adjustments are technical transactions](../decisions/adjustments-are-technical-transactions.md).

Mesmo em ajuste, `amount` continua positivo.

## Por Que Não Usar Valor Negativo

Valores negativos parecem simples no começo, mas deixam o domínio ambíguo.

Exemplos de problemas:

- despesa com valor negativo poderia virar receita na prática;
- receita com valor negativo poderia virar despesa;
- relatórios precisariam tratar várias combinações inválidas;
- transferência ficaria confusa porque tem saída e entrada ao mesmo tempo;
- ajuste poderia esconder a intenção real do usuário.

Por isso, a regra é simples:

```text
amount > 0
```

## Precisão Monetária

O valor é um inteiro em centavos: R$ 19,20 vira `1920`. Não há `float` no cálculo monetário.

No domínio, a regra é:

- o valor é inteiro seguro (`Number.isSafeInteger`), o que rejeita `NaN`, infinito e fracionários;
- o valor é maior que zero e respeita o teto por lançamento (veja Limites).

## Schema

`transactions.amount_cents` é `bigint` e a constraint `CHK_transactions_amount_cents` garante `amount_cents > 0`. O teto não tem `CHECK` no banco. Detalhes em [Schema](../reference/schema.md).

## Regra Central

Transaction amount sempre representa valor absoluto.

Quem decide o impacto financeiro é o domínio, não o sinal do número.
