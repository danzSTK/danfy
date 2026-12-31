---
area: accounts
type: decision
status: current
decision-id: DEC-001
decision-status: accepted
related:
  - ../README.md
  - ../concepts/account-and-template-model.md
  - ../flows/create-and-update-account.md
  - ../components/account-components.md
  - ../../specs/accounts/account-templates-flow/specs/decisions.md
---

# `account.template` é a fonte visual primária da conta

## Problema

Contas carregam `templateId` e `template`. Enquanto `DB-COMPAT-002` esteve ativa, `color` e `icon` na raiz coexistiam com o template (o backend os removeu do contrato na `v0.3.0` e aposentou a compatibilidade na `v0.4.0`). Sem uma fonte visual primária clara, cards, detalhes e seletores de transações divergiriam entre contas institucionais, personalizadas e sem template.

## Decisão

Definir `account.template` como fonte visual primária e concentrar a resolução em `resolveAccountVisual` + `AccountIdentity`:
- contas institucionais exibem `logoUrl` retornado pela API (com fallback automático para ícone + tom em `onError`);
- contas personalizadas exibem ícone e `colorToken` do template;
- contas sem `template` (forma que o contrato atual não devolve) ainda usam `account.color`/`account.icon` como fallback no código, até serem editadas;
- todos os tokens visuais (20 customizados + 10 institucionais) são mapeados para variáveis estáticas `--account-*` em `src/index.css`.

## Consequência

- Garante apresentação consistente entre `/accounts` e todos os seletores/detalhes de `/transactions` via API pública `AccountIdentity`.
- O frontend não monta URLs de CDN/storage nem hardcoda cores fora do sistema de tokens.
- O fallback legado fica concentrado em `resolveAccountVisual`, `getAccountColorToken` e `getAccountIcon` (`src/features/accounts/utils/account.utils.ts`) e em `getAccountFormDefaults`/`buildUpdateAccountDto` (`AccountFormSheet`).
