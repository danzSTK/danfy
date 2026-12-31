---
area: accounts
type: flow
status: current
endpoint: POST /accounts
related:
  - ../concepts/account.md
  - ../concepts/account-type.md
  - ../concepts/cash-account.md
  - ../../integrations/accounts/create-account.md
---

# Create Account

Cria uma account para o usuário autenticado.

## Fluxo Atual

1. Controller recebe `CreateAccountDto`. Campos legados `color` e `icon` não existem no DTO e são rejeitados com `400 VALIDATION_ERROR`. `initialBalanceCents`, quando informado, deve ser inteiro entre `0` e `100_000_000_000`; fora disso o DTO responde `400 VALIDATION_ERROR` e o domínio, `400 INVALID_ACCOUNT`.
2. `userId` vem de `@CurrentUser()`.
3. Em uma transação da aplicação, verifica se o usuário já possui default ativa. A nova account vira default quando `isDefault=true` ou quando o usuário ainda não tem default; nesse caso, o default anterior é removido.
4. Para `template.type=institutional`, consulta o ID e confirma que o template persistido é institucional e ativo; caso contrário, retorna `404 ACCOUNT_TEMPLATE_NOT_FOUND`.
5. Para `template.type=custom` (ou quando `template` é omitido), cria um template `CUSTOM` privado, com o nome da account e pertencente ao usuário, sem confiar em classificação persistida enviada pelo cliente.
6. Persiste o template (quando customizado) e a account com `templateId` obrigatório na mesma transação.
7. Invalida o cache de contas do usuário (namespace `accounts:v2:*`). Falha na invalidação é registrada em log e não desfaz a criação.
8. Controller retorna `AccountResponseDto` com `templateId` (não nulo) e `template`, sem campos legados `color`/`icon`.

## Falhas

- Falha em qualquer passo da transação desfaz account e template criados.
- Não há idempotência por chave: repetir o `POST` cria outra account.

## CASH

`type=CASH` é aceito pelo DTO. A `CASH` do usuário nasce no [onboarding](./onboarding-cash-account.md), e o índice único `UQ_accounts_user_cash` impede uma segunda; esse conflito não é traduzido em erro de domínio da account. Veja [CASH account](../concepts/cash-account.md).
