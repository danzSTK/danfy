---
area: accounts
type: concept
status: current
related:
  - ./account-type.md
  - ./default-account.md
  - ./archived-account.md
  - ./account-template.md
---

# Account

Uma account representa um lugar lógico onde o usuário acompanha dinheiro.

Campos principais:

- `userId`: dono da account.
- `name`: nome exibido ao usuário (3 a 255 caracteres).
- `type`: tipo da account.
- `initialBalanceCents`: saldo inicial usado no cálculo derivado; entre `0` e `100_000_000_000` na criação.
- `templateId`: referência obrigatória à identidade visual da account (`account_templates.id`).
- `includeInTotal`: define se entra nos totais agregados.
- `isArchived`: remove a account da listagem padrão.
- `isDefault`: account padrão do usuário (no máximo uma ativa por usuário, garantido por índice único parcial).

## Segurança

Todo acesso a account deve ser filtrado por `userId` do usuário autenticado. O `userId` nunca deve vir do body.

## Regra Central

O usuário deve sempre ter pelo menos uma account ativa no sistema.

A partir da `v0.3.0` (`DB-COMPAT-002` Fase 1), toda account possui `templateId` obrigatório tanto no domínio quanto no PostgreSQL (`NOT NULL`), sem os shims legados `color`/`icon` na aplicação ou no contrato HTTP. Na `v0.4.0` (`DB-COMPAT-002` Fase 2, migration `1789400000000-ContractAccountsDropLegacyVisualColumns`), as colunas físicas legadas `accounts.color` e `accounts.icon` foram removidas em definitivo do banco (`RETIRED`).
