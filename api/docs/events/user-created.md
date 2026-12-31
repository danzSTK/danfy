---
area: events
type: event
status: current
eventName: user.created
eventVersion: 1
aggregateType: User
related:
  - ./README.md
  - ./events-map.canvas
  - ./add-event.md
  - ../accounts/flows/onboarding-cash-account.md
---

# UserCreatedEvent

`user.created` representa o fato de que um usuário novo foi criado e persistido com sucesso.

Ele é o evento de entrada para preparar recursos iniciais do usuário sem acoplar `auth/users` diretamente aos módulos que criam esses recursos.

## Status Atual

| Item | Valor |
|---|---|
| Evento | `user.created` |
| Classe | `UserCreatedEvent` |
| Produtor | `users` |
| Aggregate | `User` |
| Versão | `1` |
| Persistência | `outbox_messages` |
| Publicação | worker: `OutboxProcessorService` via `AppEventPublisher` |

## Produtor

O evento nasce no módulo `users`.

Arquivos principais:

- [user-created.event.ts](../../src/modules/users/domain/events/user-created.event.ts)
- [user.entity.ts](../../src/modules/users/domain/entities/user.entity.ts)
- [create-user.use-case.ts](../../src/modules/users/application/use-cases/create-user/create-user.use-case.ts)

Fluxo de escrita:

1. `User.create()` registra `UserCreatedEvent` no aggregate.
2. `CreateUserUseCase` salva o usuário.
3. `CreateUserUseCase` drena os eventos do aggregate original.
4. `OutboxWriteService` grava o evento na outbox usando o mesmo `EntityManager` da transação.

O evento não deve ser publicado diretamente dentro do fluxo de criação do usuário. Ele deve ser gravado na outbox para só ficar disponível depois do commit.

## Contrato Do Evento

Payload persistido:

| Campo | Tipo | Descrição |
|---|---|---|
| `userId` | `string` | Identificador do usuário criado |
| `status` | `UserStatus` | Status inicial do usuário |
| `email` | `string` | Email principal do usuário |

Metadados relevantes:

| Campo | Valor |
|---|---|
| `eventName` | `user.created` |
| `eventVersion` | `1` |
| `aggregateType` | `User` |
| `aggregateId` | `userId` |
| `deduplicationKey` | `user.created:<userId>` |

`deduplicationKey` evita duplicação lógica da mensagem na outbox para o mesmo usuário. Ela não substitui idempotência dos handlers.

## Hydrator

O hydrator atual é `UserCreatedEventHydrator`.

Arquivo:

- [user-created-event.rehydrator.ts](../../src/modules/users/infrastructure/events/user-created-event.rehydrator.ts)

Responsabilidades:

- reconhecer `eventName=user.created`;
- reconhecer `eventVersion=1`;
- validar payload com Zod;
- reconstruir `UserCreatedEvent` usando `UserCreatedEvent.rehydrate()`.

Ele fica em infraestrutura de `users`, não no domínio, porque validação runtime de payload persistido é preocupação de borda.

## Registro No Boot

O registro acontece por composição.

Arquivos principais:

- [users-events.module.ts](../../src/modules/users/users-events.module.ts)
- [outbox-rehydrators.module.ts](../../src/app/worker/composition/outbox-rehydrators.module.ts)

Fluxo:

1. `UsersEventsModule` exporta `UserCreatedEventHydrator`.
2. `OutboxRehydratorsModule` importa `UsersEventsModule`.
3. `OutboxRehydratorsModule.onModuleInit()` registra o hydrator no `EventRegistry`.
4. O processor usa o registry para reidratar mensagens de `user.created`.

`shared/outbox` não importa `users`. Quem junta contrato compartilhado e implementação de negócio é a camada de composição.

## Consumidores

| Status | Módulo | Handler | Efeito |
|---|---|---|---|
| current | `accounts` | `ProvisionDefaultAccountOnUserHandler` | Cria a account `CASH` default do usuário |
| current | `categories` | `ProvisionDefaultCategoriesOnUserHandler` | Cria categorias iniciais e técnicas |
| current | `auth` | `EnqueueEmailVerificationOnUserCreatedHandler` | Para usuário em `PENDING_EMAIL_VERIFICATION`, cria o challenge e a intenção de e-mail de verificação e enfileira o envio |
| current | `notifications` | `EnqueueWelcomeEmailOnUserCreatedHandler` | Para usuário fora de `PENDING_EMAIL_VERIFICATION`, persiste e enfileira o e-mail de boas-vindas. Quem está em verificação recebe as boas-vindas depois, por [user.email.verified](./user-email-verified.md) |

Handlers de contas e categorias:

- [provision-default-account-on-user.handler.ts](../../src/modules/accounts/application/handlers/provision-default-account-on-user.handler.ts)
- [create-default-account.use-case.ts](../../src/modules/accounts/application/use-cases/create-default-account/create-default-account.use-case.ts)
- [provision-default-categories-on-user.handler.ts](../../src/modules/categories/application/handlers/provision-default-categories-on-user.handler.ts)
- [provision-default-categories.use-case.ts](../../src/modules/categories/application/use-cases/provision-default-categories/provision-default-categories.use-case.ts)

## Idempotência Dos Consumidores

Todos os consumidores precisam suportar repetição do mesmo evento.

Garantias atuais:

- `accounts`: `CreateDefaultAccountUseCase` consulta se já existe uma account `CASH` para o usuário; o banco tem unique index para impedir mais de uma `CASH` por usuário; corrida com unique violation esperada é tratada como sucesso idempotente;
- `categories`: `ProvisionDefaultCategoriesUseCase` pula a categoria que já existe ativa com o mesmo nome e tipo, e trata a unique violation `UQ_categories_user_type_name_not_archived` como "já existe";
- `notifications`: o e-mail de boas-vindas tem `idempotencyKey` único `email:welcome:user:<userId>` em `email_messages`; conflito de corrida reaproveita a mensagem existente.

Isso é necessário porque outbox pode tentar novamente depois de falha, lock expirado, deploy, reinício do processo ou disputa entre workers.

## Impacto Para Onboarding

`user.created` é o gatilho do onboarding técnico do usuário.

O efeito é criar a account `CASH` default e as categorias iniciais, além de disparar o e-mail de verificação ou de boas-vindas. O frontend deve considerar que esse preparo pode ser assíncrono por um curto intervalo após sign-up ou OAuth.

Fluxo de produto relacionado:

- [Onboarding CASH Account](../accounts/flows/onboarding-cash-account.md)

## Consumidores De Onboarding

### Default Categories

`user.created` dispara a criação das categorias iniciais do usuário.

O handler é idempotente por usuário e por categoria seedada.

O desenho implementado (templates em `default-category.templates.ts`):

- criar categorias default visíveis para o usuário;
- criar categorias técnicas `TRANSFER` ("Transferência") e `ADJUSTMENT` ("Ajuste de saldo");
- marcar categorias técnicas como `isSystem=true`;
- manter categorias default visíveis como `isSystem=false`, mesmo quando criadas pelo backend.

### Welcome Email

O envio de boas-vindas é um efeito externo deduplicável: `CreateWelcomeEmailMessageUseCase` grava a intenção em `email_messages` com `idempotencyKey` `email:welcome:user:<userId>` e o job é enfileirado em seguida.

O handler não envia o mesmo template duas vezes para o mesmo usuário por retry do evento, nem quando o mesmo usuário também dispara `user.email.verified`, porque as duas rotas usam a mesma chave.

## Falhas Esperadas

| Situação | Comportamento esperado |
|---|---|
| Hydrator não registrado | Processor falha a mensagem e agenda retry |
| Payload inválido | Processor registra falha; precisa correção operacional ou nova versão |
| Handler de account falha | Mensagem volta para retry até esgotar tentativas |
| Evento duplicado | Deduplication key e idempotência do handler preservam consistência |
| Usuário rollbackado | Evento não aparece para processamento porque outbox está na mesma transação |
