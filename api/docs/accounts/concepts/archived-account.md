---
area: accounts
type: concept
status: current
related:
  - ../flows/archive-account.md
  - ../flows/unarchive-account.md
---

# Archived Account

Uma account arquivada deixa de aparecer na listagem padrão.

## Regras Atuais

- Contas arquivadas só aparecem quando o usuário pede explicitamente (`includeArchived=true`).
- Contas arquivadas não aceitam alterações comuns: `PATCH /accounts/:id` retorna `409 ACCOUNT_ARCHIVED`.
- Uma account arquivada não pode virar default.
- Uma account arquivada não recebe novas transactions (origem ou destino de `TRANSFER`).
- O resumo de saldo (`GET /accounts/summary`) ignora contas arquivadas, a menos que `includeArchived=true`.

## Uso

Arquivar preserva histórico sem remover a account do sistema.
