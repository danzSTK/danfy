---
area: events
type: event-group
status: current
related:
  - ./README.md
  - ../auth/change-password/notifications.md
  - ../specs/auth/change-password/specs/design.md
---

# Eventos de alteração de senha

O fluxo de alteração de senha grava quatro contratos na transactional outbox.
Eles só ficam visíveis ao worker depois do commit do hash, da versão da
credencial e dos fatos em `password_change_events`.

| Evento                                         | Finalidade                                                            |
| ---------------------------------------------- | --------------------------------------------------------------------- |
| `auth.password-change.state-refresh-requested` | reconstruir a projeção Redis a partir do PostgreSQL                   |
| `auth.password-change.changed`                 | fato de segurança consumido pela notificação de senha alterada        |
| `auth.password-change.block-started`           | fato consumido pela notificação de bloqueio                           |
| `auth.sessions.revoke-all-requested`           | repetir a limpeza física das refresh sessions                         |

Todos usam `aggregateType=User`, `aggregateId=userId`, versão `1` e
deduplicação `<eventName>:<sourceEventId>`, em que `sourceEventId` é o ID do
fato em `password_change_events`.

Quais eventos cada tentativa grava, na mesma transação do fato:

| Tentativa                                     | Eventos gravados                                                       |
| --------------------------------------------- | ---------------------------------------------------------------------- |
| senha alterada                                | `state-refresh-requested`, `changed` e `revoke-all-requested`          |
| senha atual incorreta, sem bloqueio           | `state-refresh-requested`                                              |
| senha atual incorreta que inicia o bloqueio   | `state-refresh-requested` e `block-started`                            |

## Payloads

O evento de refresh contém `userId`, `sourceEventId` e `mutationToken`, o token
(UUID, ou `null`) da mutação em andamento na barreira Redis. O evento de
revogação contém apenas `userId` e `sourceEventId`.

Os eventos de alteração e bloqueio também carregam `securityContext`, um
contexto sanitizado:

- `ipAddress`, quando resolvido por proxy confiável;
- `location`, localização aproximada;
- `browser`;
- `operatingSystem`;
- `device`.

O evento de bloqueio também carrega `blockedUntil` (ISO 8601) e `sourceEventId`.

Eles não carregam senha, hash, JWT, JTI, cookie ou headers completos. Os
rehydrators usam schemas estritos e rejeitam campos inesperados.

## Consumo atual

- Em `auth`: `RefreshPasswordChangeStateOnRequestedHandler` reconstrói a
  projeção Redis e `RevokeAllUserSessionsOnRequestedHandler` remove as refresh
  sessions do usuário.
- Em `notifications`: `EnqueuePasswordChangedEmailHandler` e
  `EnqueuePasswordChangeBlockedEmailHandler` criam a intenção idempotente em
  `email_messages` (`PASSWORD_CHANGED` e `PASSWORD_CHANGE_BLOCKED`) e enfileiram
  o envio. Detalhes em
  [Notificações da alteração de senha](../auth/change-password/notifications.md).
- Handlers usam `suppressErrors: false`; falhas retornam ao processor da outbox
  e seguem a política persistida de retry.
