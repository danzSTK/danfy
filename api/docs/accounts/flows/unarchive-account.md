---
area: accounts
type: flow
status: current
endpoint: PATCH /accounts/:id/unarchive
related:
  - ../concepts/archived-account.md
  - ../../integrations/accounts/unarchive-account.md
---

# Unarchive Account

Restaura uma account arquivada.

## Fluxo Atual

1. Busca account por `accountId + userId`.
2. Se não existir, retorna `404 ACCOUNT_NOT_FOUND`.
3. Se não estiver arquivada, retorna `409 ACCOUNT_NOT_ARCHIVED`.
4. Marca account como ativa. Ela volta sem ser default.
5. Salva a alteração e atualiza o cache.
