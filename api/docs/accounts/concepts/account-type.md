---
area: accounts
type: concept
status: current
related:
  - ../reference/account-types.md
  - ./cash-account.md
---

# Account Type

Tipos suportados:

- `CASH`
- `BANK`
- `CREDIT_CARD`
- `INVESTMENT`

O módulo de accounts trata todos os tipos da mesma forma, com uma exceção: `CASH` é única por usuário (índice único parcial `UQ_accounts_user_cash`).

O único consumidor que distingue os tipos é o overview de [budgets](../../budgets/README.md): `BANK` e `CASH` formam o saldo operacional, `INVESTMENT` forma a reserva e `CREDIT_CARD` fica fora desses saldos.
