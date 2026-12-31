---
area: accounts
type: flow
status: current
related:
  - ../decisions/transfers-are-neutral.md
  - ../concepts/account-balance.md
  - ../../transactions/concepts/transaction-type.md
  - ../../transactions/flows/create-transaction.md
---

# Transfer Between Accounts

Transferência entre accounts do mesmo usuário é uma transaction do type `TRANSFER`, criada por `POST /transactions` com `accountId` (origem) e `destinationAccountId`. O fluxo completo está em [Create transaction](../../transactions/flows/create-transaction.md); aqui ficam as regras que dependem de accounts.

## Regras Atuais

- Origem e destino precisam pertencer ao usuário autenticado e estar ativas (não arquivadas).
- Origem e destino precisam ser diferentes.
- É uma única transaction com origem e destino, gravada em uma só escrita: não existe estado em que só uma das pontas foi registrada.
- Antes de validar, as duas accounts são bloqueadas para mutação de saldo, em ordem determinística.
- Efetivada, subtrai o valor da origem e soma no destino; `PENDING` só entra em projeções. Veja [Account balance](../concepts/account-balance.md).
- Não é receita nem despesa. Usa a category técnica `TRANSFER`, resolvida pelo backend.
- O volume de ambas as accounts continua limitado por `Number.MAX_SAFE_INTEGER`.
- `TRANSFER` não pode ser deletada; a correção é uma transferência no sentido contrário.

## Segurança

As duas accounts envolvidas precisam pertencer ao usuário autenticado.
