---
area: accounts
type: flow
status: current
endpoint: PATCH /accounts/:id
related:
  - ../concepts/cash-account.md
  - ../concepts/account-balance.md
  - ../concepts/account-template.md
  - ../../integrations/accounts/update-account.md
---

# Update Account

Atualiza campos editáveis de uma account.

## Fluxo Atual

1. Controller recebe `UpdateAccountDto` (campos legados `color` e `icon` não existem no DTO e são rejeitados com `400 VALIDATION_ERROR`; `null` também é rejeitado).
2. `userId` vem de `@CurrentUser()`.
3. Se o patch não tiver nenhum campo definido, retorna `409 ACCOUNT_UPDATE_EMPTY` antes de abrir a transação.
4. Em uma transação da aplicação, busca account por `accountId + userId`. Se não existir, retorna `404 ACCOUNT_NOT_FOUND`.
5. Se estiver arquivada, retorna `409 ACCOUNT_ARCHIVED`.
6. Aplica `name`, `type` e `includeInTotal` apenas quando definidos. Nome inválido retorna `400 INVALID_ACCOUNT_NAME`.
7. Resolve o template:
   - `institutional`: confirma que o ID é de um template institucional ativo (senão `404 ACCOUNT_TEMPLATE_NOT_FOUND`) e troca o `templateId`;
   - `custom`: atualiza o template customizado atual do usuário, preservando `colorToken`/`iconKey` omitidos, ou cria um novo quando o atual é institucional;
   - sem `template`: mantém o atual; se ele for `CUSTOM` do usuário e o nome da account mudou, o nome do template é sincronizado.
8. Salva account e template na mesma transação, invalida o cache (`accounts:v2:*`) e retorna a account atualizada. Falha na invalidação é registrada em log e não desfaz a atualização.

## Campos Editáveis

- `name`
- `type`
- `template`
- `includeInTotal`

`initialBalanceCents` não é editável por este fluxo; correções de saldo usam `ADJUSTMENT` (veja [Account balance](../concepts/account-balance.md)).

## CASH

O backend não restringe os campos editáveis da `CASH`: `type` também pode ser alterado. Veja [CASH account](../concepts/cash-account.md).
