---
area: accounts
type: flow
status: current
endpoint: PATCH /accounts/:id/default
related:
  - ../concepts/default-account.md
  - ../../integrations/accounts/set-default-account.md
---

# Set Default Account

Define a account padrão do usuário.

## Fluxo Atual

1. Busca account por `accountId + userId`.
2. Se não existir, retorna `404 ACCOUNT_NOT_FOUND`.
3. Se já for default, retorna `409 ACCOUNT_ALREADY_DEFAULT`.
4. Se estiver arquivada, retorna `409 ACCOUNT_CANNOT_BE_DEFAULT`.
5. Remove a marcação de default das accounts do usuário.
6. Marca a account como default.
7. Salva a alteração e atualiza o cache.

Os passos 5 e 6 são duas escritas, fora de uma transação explícita.
