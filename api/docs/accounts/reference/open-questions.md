---
area: accounts
type: reference
status: open
related:
  - ../concepts/account-balance.md
  - ../concepts/cash-account.md
  - ../concepts/account-type.md
---

# Open Questions

## Saldo Negativo

Ainda está aberto se uma account pode ficar com saldo negativo. Hoje nada no backend bloqueia: o saldo derivado pode ficar abaixo de zero.

Possibilidades:

- Permitir saldo negativo e tratar como dado real.
- Bloquear saídas que deixem a account negativa.
- Permitir por tipo de account, por exemplo `BANK` sim e `CASH` não.

## Edição De `initialBalanceCents`

O saldo inicial só é definido na criação. Correções acontecem por transactions `ADJUSTMENT` (veja [Balance adjustment](../../transactions/flows/balance-adjustment.md)). Ainda está aberto se o saldo inicial deve ser editável enquanto a account não tiver movimentação; um fluxo desse tipo teria de respeitar o teto do saldo inicial e o limite de volume da account.

## Restrições Da CASH

Hoje só a unicidade da `CASH` é garantida (índice no banco). Está aberto se o backend deve também impedir arquivar a `CASH`, trocar o tipo dela ou criar `CASH` por `POST /accounts`, ou se isso fica só como orientação de UI.

## CREDIT_CARD E INVESTMENT

Os tipos existem e aceitam as mesmas operações de `BANK`, mas o módulo de accounts não tem regras próprias para eles (veja [Account type](../concepts/account-type.md)).
