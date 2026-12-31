---
area: accounts
type: reference
status: current
last_reviewed: 2026-12-31
related:
  - ../README.md
  - ../flows/list-and-filter-accounts.md
  - ../flows/create-and-update-account.md
  - ../flows/account-detail-and-summary.md
  - ../flows/archive-and-default-account.md
  - ../../architecture/api-error-handling.md
---

# Referência — API, Rotas, Erros e Gaps de `accounts`

## Rotas Frontend

| Rota | Guard | Estado em URL | Observação |
| --- | --- | --- | --- |
| `/accounts` | `PrivateRoute` | Nenhum no momento (`selectedPeriod` e `includeArchived` em `useState`) | Título `Danfy \| Contas` |

## Endpoints Consumidos e Query Keys

| Operação | Hook | Query Key (`ACCOUNT_QUERY_KEYS`) | Cache / Invalidação |
| --- | --- | --- | --- |
| `GET /accounts` | `useAccounts(params)` | `['accounts', { includeArchived, projectedUntil }]` | `staleTime: 30_000`, `retry < 2` |
| `GET /accounts/summary` | `useAccountSummary(params)` | `['accounts', 'summary', { includeArchived, includeExcludedFromTotal, projectedUntil }]` | `staleTime: 30_000`, `retry < 2` |
| `GET /account-templates` | `useAccountTemplates({ enabled })` | `['account-templates']` | `staleTime: 300_000` (5m), `retry < 2` |
| `GET /transactions` *(cross-feature)* | `useTransactions(params, { enabled: isDetailsOpen })` | `['transactions', 'list', params]` | `staleTime: 30_000`, `retry < 2`; lazy ao abrir detalhe da conta (`limit=1`, `status=EFFECTIVE`) |
| `POST /accounts` | `useCreateAccount()` | — | Invalida `['accounts']` e `['budgets']` (`exact: false`) |
| `PATCH /accounts/:id` | `useUpdateAccount()` | — | Invalida `['accounts']` e `['budgets']` (`exact: false`) |
| `PATCH /accounts/:id/archive` | `useArchiveAccount()` | — | Invalida `['accounts']` e `['budgets']` (`exact: false`) |
| `PATCH /accounts/:id/unarchive` | `useUnarchiveAccount()` | — | Invalida `['accounts']` e `['budgets']` (`exact: false`) |
| `PATCH /accounts/:id/default` | `useSetDefaultAccount()` | — | Invalida `['accounts']` e `['budgets']` (`exact: false`) |

`['accounts']` (`ACCOUNT_QUERY_KEYS.accounts`) é prefixo das listas e dos resumos de contas. `['budgets']` vem de `ACCOUNT_EXTERNAL_QUERY_KEY_PREFIXES.budgets`, prefixo literal que evita importar `budgets`. `['account-templates']` não é invalidado por mutações de conta. Mutações de `transactions` (inclusive `BalanceAdjustmentSheet`) também invalidam `['accounts']`.

## Códigos de Erro Mapeados (`src/shared/errors/`)

- **Específicos de `accounts` (15):** `ACCOUNT_ALREADY_DEFAULT`, `ACCOUNT_ARCHIVED`, `ACCOUNT_ARCHIVED_MUTATION`, `ACCOUNT_CANNOT_BE_ARCHIVED`, `ACCOUNT_CANNOT_BE_DEFAULT`, `ACCOUNT_HAS_SCHEDULED_TRANSACTIONS`, `ACCOUNT_MUST_REMAIN_ACTIVE`, `ACCOUNT_NOT_ARCHIVED`, `ACCOUNT_NOT_FOUND`, `ACCOUNT_TEMPLATE_NOT_FOUND`, `ACCOUNT_TEMPLATE_INPUT_CONFLICT`, `ACCOUNT_UPDATE_EMPTY`, `INVALID_ACCOUNT`, `INVALID_ACCOUNT_TEMPLATE`, `INVALID_ACCOUNT_NAME`. `ACCOUNT_TEMPLATE_INPUT_CONFLICT` continua mapeado no frontend, mas deixou de existir no backend (removido na `v0.3.0`; ausente de `../api/docs/integrations/errors.md`).
- **Compartilhados que aparecem em `accounts`:** `AGGREGATE_AMOUNT_OUT_OF_RANGE` (`GET /accounts/summary`, `recovery: 'none'`, sem retry automático) e `VALIDATION_ERROR` (field errors do formulário).
- **Contextos em `resolveApiError.ts`:** `accounts.list`, `accounts.summary`, `accounts.templates`, `accounts.create`, `accounts.update`, `accounts.archive`, `accounts.unarchive`, `accounts.set-default` (além de `transactions.list` no detalhe).

## Fontes de Integração no Backend

- `../api/docs/integrations/accounts/README.md`
- `../api/docs/integrations/accounts/default-cash-provisioning.md`
- `../api/docs/integrations/accounts/list-accounts.md`
- `../api/docs/integrations/accounts/get-account-summary.md`
- `../api/docs/integrations/accounts/list-account-templates.md`
- `../api/docs/integrations/accounts/create-account.md`
- `../api/docs/integrations/accounts/update-account.md`
- `../api/docs/integrations/accounts/archive-account.md`
- `../api/docs/integrations/accounts/unarchive-account.md`
- `../api/docs/integrations/accounts/set-default-account.md`
- `../api/docs/integrations/transactions/list-transactions.md`
- `../api/docs/integrations/errors.md`

## Gaps e Divergências Observadas no Código

1. **Período e arquivadas fora da URL:** `AccountsPage` guarda `selectedPeriod` e `includeArchived` em `useState` local, sem persistência na query string.
2. **Duplicação de utilitários de data:** `accountPeriod.utils.ts` duplica `getCurrentYearMonth`, `getMonthStartDateOnly` e `getMonthEndDateOnly` de `src/shared/utils/dateOnly.ts`, e `AccountsPage` define `shiftAccountPeriod` local em vez de usar `shiftYearMonth`.
3. **Símbolos não utilizados:** `AccountStatusPill.tsx`, `USER_CREATABLE_ACCOUNT_TYPES`, `mergeAccountIconMetadata`, `createInstitutionalAccountSchema`, `createCustomAccountSchema` e `updateAccountSchema`.
4. **Resquícios de compatibilidade `DB-COMPAT-002`:** o backend removeu `color`/`icon` da conta na `v0.3.0` (e aposentou a compatibilidade na `v0.4.0`) e sempre devolve `templateId` e `template` não nulos (`../api/docs/integrations/accounts/README.md`). O frontend ainda declara `Account.color`/`icon` (`@deprecated`) e `templateId`/`template` como anuláveis (`account.types.ts`), mantém o ramo `template === null` em `resolveAccountVisual`, `getAccountFormDefaults` e `buildUpdateAccountDto`, e mantém `ACCOUNT_TEMPLATE_INPUT_CONFLICT` em `apiErrorCodes.ts`.
5. **`Editar conta` em conta arquivada:** o `Dialog` de detalhe no desktop sempre mostra `Editar conta`, enquanto o `AccountActionsMenu` oculta `Editar` para conta arquivada; o backend rejeita a edição (`409`).
6. **Divergência histórica de spec:** a spec histórica `account-sheet-metadata-cents` mencionava reusar `GET /categories/metadata` e toggle `isDefault` na criação; o código vigente usa `GET /account-templates` + constantes locais e não oferece toggle `isDefault` no `AccountFormSheet`.
