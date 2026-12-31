---
area: events
type: event
status: current
eventName: user.email.verified
eventVersion: 1
aggregateType: User
related:
  - ./README.md
  - ./events-map.canvas
---

# UserEmailVerifiedEvent

`user.email.verified` representa o fato de que um usuário confirmou o e-mail principal e foi ativado.

## Produção

`ConfirmEmailVerificationUseCase` bloqueia o usuário, consome o challenge e, se o usuário estava em `PENDING_EMAIL_VERIFICATION`, chama `User.markEmailVerified()`, salva o usuário e grava o evento na outbox dentro da mesma transação.

Usuário que já está `ACTIVE` não muda e não produz um segundo evento; por isso o evento acontece no máximo uma vez por usuário.

## Contrato

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `userId` | `string` | Identificador do usuário |
| `email` | `string` | E-mail confirmado |

Metadados:

| Campo | Valor |
| --- | --- |
| `eventName` | `user.email.verified` |
| `eventVersion` | `1` |
| `aggregateType` | `User` |
| `aggregateId` | `userId` |
| `deduplicationKey` | `user.email.verified:<userId>` |

`deduplicationKey` impede uma segunda mensagem na outbox para o mesmo usuário.

O hydrator é `UserEmailVerifiedEventHydrator` (`users`), registrado em `OutboxRehydratorsModule`.

## Consumidores

| Status | Módulo | Handler | Efeito |
| --- | --- | --- | --- |
| current | `notifications/email` | `EnqueueWelcomeEmailOnUserEmailVerifiedHandler` | Enfileira welcome email idempotente |

O handler chama `CreateWelcomeEmailMessageUseCase`, que usa a `idempotencyKey` `email:welcome:user:<userId>`. A mesma chave vale para o caminho de [user.created](./user-created.md) (usuário que não precisou verificar o e-mail), então o usuário recebe no máximo um e-mail de boas-vindas. O handler usa `suppressErrors: false`: falhas voltam ao processor e a mensagem entra em retry.
