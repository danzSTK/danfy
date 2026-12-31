---
area: accounts
type: reference
status: current
related:
  - ../concepts/account-type.md
---

# Account Types

Enum `AccountType`, persistido em `accounts.account_type` com `CHECK` (`CHK_accounts_type`).

| Tipo | Uso | Regra específica |
|---|---|---|
| `CASH` | Dinheiro físico; é o tipo da account default criada no onboarding | Única por usuário (`UQ_accounts_user_cash`) |
| `BANK` | Conta bancária comum | Nenhuma |
| `CREDIT_CARD` | Cartão de crédito | Nenhuma no módulo accounts; fora dos saldos do overview de budgets |
| `INVESTMENT` | Investimento | Nenhuma no módulo accounts; é a reserva no overview de budgets |

O módulo de accounts não impõe outras diferenças entre os tipos. `type` aceita qualquer valor do enum em `POST /accounts` e `PATCH /accounts/:id`.
