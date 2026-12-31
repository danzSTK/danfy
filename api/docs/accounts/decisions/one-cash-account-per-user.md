---
area: accounts
type: decision
status: current
related:
  - ../concepts/cash-account.md
  - ./cash-account-created-on-onboarding.md
---

# Uma CASH Account Por Usuário

## Decisão

Cada usuário terá exatamente uma account `CASH`.

## Motivos

- Simplifica validações.
- Evita ambiguidade sobre dinheiro físico/default estrutural.
- Mantém uma account mínima sempre disponível.
- Dá ao provisionamento do onboarding uma chave natural de idempotência: se já existe `CASH`, nada é criado.

## Consequência

O banco bloqueia uma segunda `CASH` por usuário com o índice único parcial `UQ_accounts_user_cash` (`account_type = 'CASH'`), criado na migration `1778202300000-AddUniqueCashAccountPerUser`. Essa violação não é traduzida em erro de domínio da account.
