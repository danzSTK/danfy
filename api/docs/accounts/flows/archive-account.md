---
area: accounts
type: flow
status: current
endpoint: PATCH /accounts/:id/archive
related:
  - ../concepts/default-account.md
  - ../concepts/archived-account.md
  - ../concepts/cash-account.md
  - ../../integrations/accounts/archive-account.md
---

# Archive Account

Arquiva uma account preservando seu histórico.

## Fluxo Atual

1. Busca account por `accountId + userId`.
2. Se não existir, retorna `404 ACCOUNT_NOT_FOUND`.
3. Se for default, retorna `409 ACCOUNT_CANNOT_BE_ARCHIVED`.
4. Se houver transaction `PENDING`, não deletada, com `date` posterior a hoje em que a account seja origem ou destino, retorna `409 ACCOUNT_HAS_SCHEDULED_TRANSACTIONS`.
5. Se não existir outra account ativa do usuário, retorna `409 ACCOUNT_MUST_REMAIN_ACTIVE`.
6. Marca account como arquivada.
7. Salva a alteração e atualiza o cache.

## Idempotência

Arquivar uma account que já está arquivada passa pelas mesmas verificações e termina em `204` sem alterar nada.

## Regras De Tipo

`CASH` não tem regra própria de arquivamento: ela só fica protegida enquanto for a default. Veja [CASH account](../concepts/cash-account.md).
