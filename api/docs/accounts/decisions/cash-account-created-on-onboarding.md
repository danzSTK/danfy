---
area: accounts
type: decision
status: current
related:
  - ../concepts/cash-account.md
  - ../flows/onboarding-cash-account.md
---

# CASH Account Criada No Onboarding

## Decisão

Criar automaticamente uma account `CASH` no onboarding de um novo usuário/acesso, a partir do evento `user.created`.

Os valores padrão (nome `Carteira`, saldo inicial `0`, `includeInTotal=true`, default, template `CUSTOM` privado sem cor nem ícone) existem apenas para satisfazer os campos obrigatórios da account sem bloquear o uso do app durante o onboarding; o usuário pode editar nome, template e `includeInTotal` depois.

## Motivos

- Garantir que todo usuário tenha pelo menos uma account.
- Evitar que fluxos iniciais fiquem sem destino financeiro.
- Criar uma base estrutural para validações e fallback.

## Consequência

Usuário não deve criar `CASH` manualmente. O índice único `UQ_accounts_user_cash` impede uma segunda `CASH`, mas o backend não bloqueia `POST /accounts` com `type=CASH` antes de chegar ao banco. Veja [CASH account](../concepts/cash-account.md).
