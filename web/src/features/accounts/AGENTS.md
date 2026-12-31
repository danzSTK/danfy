# Módulo `accounts` — Instruções Locais

Este módulo gerencia contas financeiras da Danfy, o catálogo de templates visuais (institucionais e personalizados), o saldo consolidado com filtro de período, o resumo detalhado por período e ações de arquivamento/restauração/conta padrão.

## Documentação Obrigatória

Antes de planejar, editar ou revisar código neste módulo, leia:
- `docs/accounts/README.md` — Índice geral, cobertura e mapa de leitura do módulo.
- `docs/accounts/concepts/account-and-template-model.md` — Relação entre `Account` e `AccountTemplate` (`INSTITUTIONAL` vs. `CUSTOM`), resolução visual e resquícios da compatibilidade `DB-COMPAT-002`.
- `docs/accounts/concepts/balance-and-period-summary.md` — Saldo derivado, `initialBalanceCents`, `projectedUntil` (`DateOnly`) e resumo por período.
- `docs/accounts/flows/list-and-filter-accounts.md` — Listagem, espera pelo provisionamento da conta inicial, filtro de período e contas arquivadas.
- `docs/accounts/flows/create-and-update-account.md` — Fluxo em 2 etapas (identidade → dados) e regras de edição.
- `docs/accounts/flows/account-detail-and-summary.md` — Detalhe responsivo e busca lazy de receitas/despesas do período.
- `docs/accounts/flows/archive-and-default-account.md` — Arquivar, restaurar e definir conta padrão.
- `docs/accounts/decisions/` — DEC-001 (template como fonte visual), DEC-002 (criação começa pela identidade) e DEC-003 (resumo do detalhe é lazy).
- `docs/accounts/components/account-components.md` — Árvore Atomic Design, donos de estado e dependências.
- `docs/accounts/reference/api-and-contracts.md` — Endpoints consumidos, query keys, códigos de erro e gaps conhecidos.
- `docs/architecture/module-boundaries.md` — Fronteiras com `transactions`, `auth` e API pública em `src/features/accounts/index.ts`.

## Regras de Fronteira e Invariantes

- **`account.template` é a fonte visual primária:** o contrato atual devolve `templateId` e `template` sempre preenchidos e não devolve `color`/`icon` (removidos na `v0.3.0` do backend; `DB-COMPAT-002` está `RETIRED`). Os campos raiz `color`/`icon` e o ramo `template === null` continuam só como fallback no código. Nunca envie `color`/`icon` em mutações (o backend responde `400 VALIDATION_ERROR`); identidade visual vai somente em `template`. Consuma `logoUrl` como retornado pela API (com fallback para ícone/cor em `onError`) sem montar URLs de CDN manualmente.
- **Classe visual imutável na edição:** contas `INSTITUTIONAL` não trocam de instituição nem viram `CUSTOM` na edição; uma conta com `template === null` (forma que o contrato atual não devolve) envia `template: { type: 'custom', colorToken, iconKey }` ao salvar.
- **`initialBalanceCents` é imutável na edição:** represente sempre em inteiros seguros de centavos (`.numeric`), exiba como somente leitura em `edit` e nunca envie no `PATCH /accounts/:id`.
- **Exibição monetária e privacidade (`MoneyValue`):** toda exibição de saldo ou resumo monetário em leitura (ex.: `AccountsPage`, `AccountCard`, `AccountFormSheet` em `edit`) deve usar `<MoneyValue scope="balance" />` (`@/shared/components/atoms/MoneyValue`) para respeitar o modo de privacidade (`all` e `balances`); `CurrencyInput` permanece visível sem máscara durante edição/criação ativa.
- **Restrições de tipo e ações:** criação na UI fixa `type: 'BANK'` e `isDefault: false` (`CASH` é provisionada automaticamente pelo backend). Respeite `canArchiveAccount` (`type !== 'CASH' && !isDefault && !isArchived`) e `canSetDefaultAccount` (`!isArchived && !isDefault`). Não existe `DELETE /accounts/:id` neste módulo.
- **Reajuste de saldo cross-feature:** contas ativas (`!isArchived`) habilitam `Reajustar saldo` no `AccountActionsMenu` e no `AccountDetailsPanel` (fechando o detalhe antes de abrir o sheet); contas arquivadas ocultam a ação do menu e mantêm o botão desabilitado no detalhe com aviso. `AccountsPage` deve importar `BalanceAdjustmentSheet` e `BalanceAdjustmentSheetState` exclusivamente via barrel público `@/features/transactions`.
- **Resumo do detalhe é estritamente lazy:** `GET /transactions` (`limit=1`, `status=EFFECTIVE`, sem `type`) só dispara quando o detalhe da conta está aberto (`enabled: isDetailsOpen`) e faz narrowing obrigatório em `summary.object === 'transaction_summary.overview'`.
- **Datas civis (`DateOnly`):** `projectedUntil`, `dateFrom` e `dateTo` são strings `YYYY-MM-DD` sem conversão via `Date`/`toISOString()`.
- **Provisionamento da conta inicial:** com `includeArchived` desligado e lista vazia, `AccountsPage` refaz `GET /accounts` até 4 vezes, 1800ms após cada resposta, antes de exibir o estado vazio.
- **Resumo consolidado:** os cards de `/accounts` vêm de `GET /accounts/summary` com `projectedUntil` (último dia do mês selecionado); `AGGREGATE_AMOUNT_OUT_OF_RANGE` não tem retry nem botão de tentar de novo. Período e `includeArchived` vivem em `useState` (não estão na URL).
- **API pública e cache:** mantenha `src/features/accounts/index.ts` restrito à API pública (`AccountIdentity` e tipos `Account`, `AccountTemplate`, `AccountTemplateInput`). Query keys: `['accounts', { includeArchived, projectedUntil }]`, `['accounts', 'summary', { includeArchived, includeExcludedFromTotal, projectedUntil }]` e `['account-templates']`. Mutações invalidam `ACCOUNT_QUERY_KEYS.accounts` (`['accounts']`) e o prefixo literal `ACCOUNT_EXTERNAL_QUERY_KEY_PREFIXES.budgets` (`['budgets']`), ambos com `exact: false`, sem importar de `src/features/budgets/` e preservando o cache de `['account-templates']`.
- **Sincronização documental:** toda mudança em fluxos, templates, contratos de erro ou invariantes exige atualização de `docs/accounts/` e deste `AGENTS.md` na mesma entrega.
