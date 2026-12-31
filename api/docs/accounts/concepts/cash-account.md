---
area: accounts
type: concept
status: current
related:
  - ../decisions/cash-account-created-on-onboarding.md
  - ../decisions/one-cash-account-per-user.md
  - ./default-account.md
  - ../../integrations/accounts/default-cash-provisioning.md
---

# CASH Account

`CASH` representa dinheiro físico/disponível.

É também o tipo da account default criada pelo sistema no onboarding. O `CreateDefaultAccountUseCase` consulta se o usuário já tem uma `CASH` antes de criar, o que torna o provisionamento idempotente.

## Regras Atuais

- Criada automaticamente no onboarding (evento `user.created`), com nome `Carteira`, `initialBalanceCents=0`, `includeInTotal=true`, `isDefault=true` e um template `CUSTOM` privado também chamado `Carteira`.
- Única por usuário: índice único parcial `UQ_accounts_user_cash` (`account_type = 'CASH'`).
- Pode alterar nome, template e `includeInTotal`.
- Não existe operação de delete de account.

## Não Impostas Pelo Backend

Além do índice de unicidade, o backend não trata `CASH` de forma especial:

- `POST /accounts` e `PATCH /accounts/:id` aceitam `type=CASH`. Com a `CASH` do onboarding já existente, o índice único rejeita a operação e essa violação não é traduzida em erro de domínio da account.
- A `CASH` só não é arquivada enquanto for a account default (regra da default). Depois que outra account vira default, ela pode ser arquivada.
- O tipo da `CASH` pode ser trocado por `PATCH /accounts/:id`.

O contrato de integração orienta o frontend a não oferecer essas ações para `CASH`; veja [Default CASH provisioning](../../integrations/accounts/default-cash-provisioning.md).
