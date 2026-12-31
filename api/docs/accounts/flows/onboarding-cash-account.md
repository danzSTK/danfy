---
area: accounts
type: flow
status: current
related:
  - ../concepts/cash-account.md
  - ../decisions/cash-account-created-on-onboarding.md
  - ../decisions/one-cash-account-per-user.md
  - ../../events/README.md
  - ../../events/user-created.md
  - ../../integrations/accounts/default-cash-provisioning.md
---

# Onboarding CASH Account

A primeira account do usuário é criada automaticamente depois que um novo acesso/usuário é criado com sucesso.

O fluxo usa o padrão de eventos com outbox da plataforma. Para o desenho geral, veja [Events flow](../../Excalidraw/Events-flow.excalidraw.md). Para o padrão técnico, veja [Events architecture](../../events/README.md). O evento de entrada é [user.created](../../events/user-created.md).

## Fluxo Atual

1. O módulo `users` grava `user.created` na outbox, na mesma transação que cria o usuário (cadastro por e-mail/senha ou primeiro acesso OAuth).
2. O worker publica o evento e `ProvisionDefaultAccountOnUserHandler` executa `CreateDefaultAccountUseCase`.
3. O use case procura uma account `CASH` do usuário. Se já existir, devolve a existente e termina.
4. Em uma transação, cria o template `CUSTOM` privado `Carteira` (sem `colorToken` nem `iconKey`) e a account.
5. Invalida o cache de contas do usuário; falha nessa invalidação é registrada em log e não desfaz a criação.

A account criada:

- pertence ao usuário criado;
- tem tipo `CASH`, nome `Carteira`, `initialBalanceCents=0` e `includeInTotal=true`;
- é a primeira e default do usuário;
- é única, garantida pelo índice `UQ_accounts_user_cash`.

## Falhas E Idempotência

- Como a entrega da outbox pode repetir, o use case é idempotente: uma `CASH` existente é reaproveitada.
- Em corrida entre duas execuções, a violação do índice `UQ_accounts_user_cash` é tratada como sucesso e a `CASH` criada pela outra execução é devolvida. Qualquer outra falha propaga e a mensagem volta para retry da outbox.
- Como o provisionamento é assíncrono, o usuário pode ficar por um curto intervalo sem nenhuma account. O frontend deve tolerar a lista vazia (veja [Default CASH provisioning](../../integrations/accounts/default-cash-provisioning.md)).
