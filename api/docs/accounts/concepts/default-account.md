---
area: accounts
type: concept
status: current
related:
  - ../flows/set-default-account.md
  - ../flows/archive-account.md
---

# Default Account

A default account é a conta padrão do usuário.

## Regras Atuais

- Uma account arquivada não pode virar default.
- Uma account default não pode ser arquivada.
- Para arquivar uma account default, outra account precisa virar default antes.

## Garantias

- Cada usuário tem no máximo uma account default ativa (índice único parcial `UQ_accounts_user_default_active` e `CHECK` que impede default arquivada).
- Ao criar uma account sem default ativa, ela vira default automaticamente; com `isDefault=true`, ela assume o lugar da default anterior.
- `PATCH /accounts/:id/default` em uma account que já é default retorna `409 ACCOUNT_ALREADY_DEFAULT`.

## Uso

A default é uma marcação exposta no contrato (`isDefault`) para o consumidor. Nenhum outro módulo do backend a usa para escolher destino de transactions.
