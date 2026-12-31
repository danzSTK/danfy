---
area: transactions
type: flow
status: current
related:
  - ../README.md
  - ../concepts/transaction-model-and-types.md
  - ../concepts/transaction-attachments-model.md
  - ./manage-attachments.md
  - ../decisions/transfer-cannot-be-deleted.md
  - ../components/transaction-screen-components.md
  - ../reference/api-and-contracts.md
---

# Criar, Editar e Transferir Lançamentos

Descreve o fluxo do `TransactionFormSheet` (`side={isMobile ? 'bottom' : 'right'}`) para criação e edição de receitas (`INCOME`), despesas (`EXPENSE`) e transferências (`TRANSFER`).

## Atores, Pré-condições e Pontos de Entrada

- **Ator:** usuário autenticado em `/transactions`.
- **Pré-condições:** apenas contas e categorias ativas (`!isArchived`) são selecionáveis; `TRANSFER` exige `activeAccounts.length >= 2`.
- **Pontos de entrada:** `TransactionCreateButton` (visões `EXPENSE`, `INCOME` e `TRANSFER`), empty state dessas visões, intenção `?create=INCOME|EXPENSE|TRANSFER` (criação), menu de ações da linha ou `TransactionDetailsSheet` (edição). A criação de `ADJUSTMENT` não usa este formulário: abre o `BalanceAdjustmentSheet` (ver [Reajuste de Saldo](./balance-adjustment.md)).

## Fluxo de Criação (`mode: 'create'`)

1. Quando o tipo selecionado é `EXPENSE` e `onImportFiscalNote` está presente, exibe um banner de atalho **"Importar via NFC-e"** que fecha o formulário e abre o `FiscalNoteReaderSheet` em modo `import`.
2. O formulário apresenta `CurrencyInput` (cent-first), switch de status (`EFFECTIVE` padrão vs. `PENDING`), presets de data (`Hoje`, `Ontem`, `Outro` → `DateOnlyPicker`), descrição (até 500 caracteres), conta de origem e:
   - para `INCOME` / `EXPENSE`: seletor de categoria do mesmo tipo + `TransactionStagedAttachmentsField`;
   - para `TRANSFER`: seletor de conta de destino (impede `destinationAccountId === accountId`; mudar origem limpa destino se igual), sem categoria e sem anexos.
3. Ao submeter, `createTransactionFormSchema` valida e envia `POST /transactions` (`useCreateTransaction`).
4. Se houver arquivos em staging (`stagedAttachments.length > 0`) e o lançamento criado for `INCOME` ou `EXPENSE`, envia imediatamente todos os arquivos em uma única requisição `POST /transactions/:id/attachments` (`uploadTransactionAttachments`):
   - em sucesso: invalida anexos e fecha o sheet;
   - em falha no upload pós-criação: exibe `showApiErrorToast(..., 'transactions.attachments.add')`, limpa o staging e **fecha o sheet** para evitar que o usuário reenvie e duplique a transação já criada.

## Fluxo de Edição (`mode: 'edit'`)

1. Exibe o tipo como informação fixa, com o rótulo **Tipo** e o nome do tipo (`Despesa`, `Receita`, `Transferência` ou `Ajuste`), sem controle operável: o tipo é imutável após a criação (ver [Tipo imutável](#tipo-imutável)). Oculta o switch de status (status não é editável por `PATCH`) e incorpora a galeria viva `TransactionAttachmentsGallery` quando o tipo for `INCOME` ou `EXPENSE`.
2. Constrói payload **diff-only** (`UpdateTransactionDto`) contendo apenas campos alterados, nunca `type`; se não houver diferença, fecha o sheet sem chamada HTTP.
3. Envia `PATCH /transactions/:id` (`useUpdateTransaction`), invalidando `['transactions']`, `['accounts']` e `['budgets']` (`exact: false`) em sucesso.
4. Para `ADJUSTMENT`, o formulário exibe o seletor **Direção** (`Acréscimo (+)` / `Redução (−)`) e o campo **Motivo** (obrigatório, até 500 caracteres); para `TRANSFER`, permite trocar origem e destino (sempre distintas).

### Tipo imutável

`PATCH /transactions/:id` e `PATCH /transactions/:id/confirm` não aceitam `type`: o campo não existe em `UpdateTransactionDto`/`ConfirmTransactionDto` e o backend responde `400 VALIDATION_ERROR` se ele chegar. Quem escolheu o tipo errado exclui o lançamento e cria outro. `TRANSFER` não pode ser excluída (`TRANSACTION_CANNOT_DELETE_TRANSFER`) e é corrigida com uma transferência no sentido contrário. Vale também para lançamentos com NFC-e vinculada e para `ADJUSTMENT`.

## Estados de Interface e Recuperação

| Cenário | Comportamento observado | Recuperação |
| --- | --- | --- |
| Pending / upload staged | Botão submit desabilitado preservando valores | Aguarda conclusão |
| `VALIDATION_ERROR` | `applyApiFieldErrors` mapeia `amountCents`/`amount`, `date`, `accountId`, `destinationAccountId`, `categoryId`, `description`, `status`, `direction` e foca o primeiro inválido | Corrigir campo e reenviar |
| Conflito / indisponibilidade (`TRANSACTION_ACCOUNT_UNAVAILABLE`, `TRANSACTION_CATEGORY_INCOMPATIBLE`, `TRANSACTION_CATEGORY_UNAVAILABLE`, `TRANSACTION_UPDATE_EMPTY`, etc.) | `ApiErrorAlert` inline preservando todos os dados digitados | Ajustar seleção ou tentar novamente |

## Consumo de Backend

| Operação | Autenticação | Contrato relevante | Efeito / Cache | Erros e recuperação | Fonte |
| --- | --- | --- | --- | --- | --- |
| `POST /transactions` | Cookie HttpOnly | `CreateTransactionDto` (`0 < amountCents <= 100_000_000_000`, `date` `DateOnly`, `destinationAccountId` para `TRANSFER`) | Invalida `['transactions']`, `['accounts']` e `['budgets']` + toast | Field errors + `ApiErrorAlert` (`transactions.create`), incluindo `422 ACCOUNT_AMOUNT_LIMIT_EXCEEDED` | `../api/docs/integrations/transactions/create-transaction.md` |
| `PATCH /transactions/:id` | Cookie HttpOnly | `UpdateTransactionDto` diff-only (nunca envia `status` nem `type`) | Invalida `['transactions']`, `['accounts']` e `['budgets']` + toast | Field errors + `ApiErrorAlert` (`transactions.update`), incluindo `422 ACCOUNT_AMOUNT_LIMIT_EXCEEDED` | `../api/docs/integrations/transactions/update-transaction.md` |
| `POST /transactions/:id/attachments` | Cookie HttpOnly | `multipart/form-data` (`files`) após `POST /transactions` | Invalida `['transaction-attachments', id]` e `['transactions']` | Toast destrutivo + fecha sheet para não duplicar lançamento | `../api/docs/integrations/transactions/add-transaction-attachments.md` |
