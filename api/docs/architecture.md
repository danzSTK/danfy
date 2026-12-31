---
area: platform
type: architecture
status: current
last_reviewed: 2026-12-31
related:
  - ./architecture/module-boundaries.md
  - ./specs/platform/api-worker-separation/specs/design.md
  - ./specs/platform/api-worker-separation/specs/decisions.md
  - ./events/README.md
  - ./platform/workers/README.md
  - ./database/schema.md
---

# Arquitetura e organização do código

Este documento apresenta a arquitetura atual do backend da Danfy, explica como as partes dependem umas das outras e define o padrão para evoluir o código sem romper os limites do projeto.

Ele funciona como mapa de entrada. Regras específicas continuam pertencendo às documentações de domínio, às integrações HTTP e às specs de cada feature.

## Princípios arquiteturais

O backend é um monólito modular NestJS orientado por Domain-Driven Design e Clean Architecture.

Os princípios centrais são:

- um único repositório, package, build e schema PostgreSQL;
- módulos organizados por domínio e capacidade;
- regras de negócio independentes de NestJS, TypeORM e serviços externos;
- dependências apontando das bordas para contratos internos;
- PostgreSQL como fonte da verdade para dados de negócio, outbox e intenções de e-mail;
- API HTTP e worker assíncrono executados como processos separados;
- processamento assíncrono com semântica at-least-once e consumidores idempotentes;
- infraestrutura externa acessada por portas e adapters;
- isolamento multi-tenant sempre baseado no usuário autenticado;
- evolução de features guiada por specs vivas.

Separar API e worker não transforma o sistema em microserviços. Os dois processos compartilham domínio, código, banco, contratos e versão da imagem.

## Visão geral

```mermaid
flowchart TD
  Client["Aplicação web"] --> Proxy["Cloudflare / NGINX"]
  Proxy --> API["Danfy API<br/>main.ts + ApiModule"]

  API --> PG[("PostgreSQL<br/>dados + outbox + intenções")]
  API --> Redis[("Redis<br/>cache, sessões e rate limit")]
  API --> Queue[("Redis dedicado<br/>BullMQ")]
  API --> R2["Cloudflare R2<br/>objetos binários"]
  API --> Relay["SEFAZ BR Relay<br/>consulta de NFC-e"]

  Worker["Danfy Worker<br/>worker.ts + WorkerModule"] --> PG
  Worker --> Redis
  Worker --> Queue
  Worker --> R2
  Worker --> Mail["Brevo<br/>e-mail transacional"]

  PG --> Dispatcher["Outbox dispatcher"]
  Dispatcher --> Events["EventEmitter2<br/>local ao worker"]
  Events --> Handlers["Handlers idempotentes"]
  Handlers --> Queue
  Queue --> Processors["Processors BullMQ"]
  Processors --> Mail
```

## Processos da aplicação

### API

O processo API começa em `api/src/main.ts` e usa `ApiModule` como composition root.

Responsabilidades:

- abrir o servidor HTTP;
- configurar cookies, CORS, Helmet, validação e Swagger;
- executar guards e o filtro global de exceções;
- autenticar usuários e executar casos de uso síncronos;
- persistir dados de negócio;
- gravar eventos na outbox dentro da transação de negócio;
- produzir jobs BullMQ: e-mails a partir de uma intenção persistida e a otimização de anexos de transações;
- consultar NFC-e nas SEFAZs (em produção, por meio do SEFAZ BR Relay);
- expor liveness e readiness.

A API não registra:

- polling ou processamento da outbox;
- handlers `@OnEvent`;
- processors BullMQ;
- reconciliadores periódicos;
- provider responsável por enviar e-mails.

Escalar a API aumenta a capacidade HTTP, mas não cria novos consumidores assíncronos.

### Worker

O processo worker começa em `api/src/worker.ts` e usa `WorkerModule` como composition root.

Ele é iniciado com `NestFactory.createApplicationContext()` e não abre servidor HTTP de negócio. O polling da outbox só começa depois que o bootstrap termina.

Responsabilidades:

- reivindicar e processar mensagens da outbox;
- reidratar eventos persistidos;
- publicar eventos no EventEmitter2 local;
- executar handlers assíncronos;
- consumir jobs BullMQ (e-mails e otimização de anexos de transações);
- reconciliar intenções de e-mail que ainda não chegaram à fila;
- reconciliar assets: remover objetos `DELETE_PENDING` e dar baixa em uploads `PENDING_UPLOAD` abandonados;
- enviar e-mails por meio do provider configurado;
- monitorar PostgreSQL, Redis de cache e Redis BullMQ e pausar os pollers com backoff enquanto o PostgreSQL estiver fora;
- manter heartbeat e encerrar o processamento de forma graciosa.

Escalar o worker aumenta a capacidade assíncrona sem expor novas rotas públicas.

### Dependências por processo

| Capacidade               | API                                              | Worker                                          |
| ------------------------ | ------------------------------------------------ | ----------------------------------------------- |
| PostgreSQL               | leitura e escrita                                | leitura, escrita e claim da outbox              |
| Redis de cache e sessões | cache, sessões, rate limiting e Fiscal Notes     | cache exigido por repositories ativos           |
| Redis BullMQ             | producer                                         | producer e consumer                             |
| Object Storage           | upload e leitura de assets                       | limpeza de assets e otimização de anexos        |
| JWT, OAuth e CSRF        | sim                                              | não                                             |
| SEFAZ e SEFAZ BR Relay   | sim (Fiscal Notes)                               | não                                             |
| Provider de e-mail       | não                                              | sim                                             |
| Controllers e Swagger    | sim                                              | não                                             |
| EventEmitter2 e handlers | não                                              | sim                                             |
| Monitor de dependências  | não                                              | sim                                             |

API e worker usam a mesma imagem Docker, mas recebem commands, roles e conjuntos de secrets distintos.

## Composition roots

Composition root é o ponto que decide quais capacidades existem em determinado processo.

```text
api/src/
├── main.ts
├── worker.ts
├── worker-health.ts
└── app/
    ├── api/
    │   ├── api.controller.ts
    │   ├── api.module.ts
    │   └── swagger.setup.ts
    ├── shared/
    │   ├── assert-process-role.ts
    │   └── bootstrap-failure.ts
    └── worker/
        ├── composition/
        │   ├── outbox-rehydrators.module.ts
        │   └── worker-event-consumers.module.ts
        ├── health/
        ├── operations/
        └── worker.module.ts
```

`PROCESS_ROLE` (`api` ou `worker`, com `api` como padrão) valida que o entrypoint e o papel configurado correspondem; se divergirem, o processo não sobe. Ele não funciona como feature flag dentro dos providers: o próprio grafo de módulos determina as capacidades ativas. Falhas de boot são registradas como `BOOTSTRAP_FAILED` e encerram o processo com código `1`.

### Grafo da API

```text
ApiModule
├── ConfigModule
├── ObservabilityModule.forApi()
├── PostgresModule
├── ThrottlerModule (storage no Redis de cache)
├── RedisModule
├── JobsModule
├── OutboxModule (somente o writer)
├── CommonModule e SessionModule
├── módulos HTTP e de negócio: Users, Auth, Health, Accounts, Assets, Budgets,
│   Categories, Transactions e FiscalNotes
├── NotificationsModule (somente o producer)
└── providers globais: 4 guards e o AppExceptionFilter
```

### Grafo do worker

```text
WorkerModule
├── ConfigModule
├── ObservabilityModule.forWorker()
├── PostgresModule
├── RedisModule
├── JobsModule
├── AppEventsModule
├── OutboxDispatcherModule
├── OutboxRehydratorsModule
├── WorkerEventConsumersModule
├── AssetsWorkerModule
├── NotificationsWorkerModule
├── TransactionsWorkerModule
├── WorkerOperationsModule
└── DependencyMonitorModule
```

Testes de composição protegem esses grafos contra imports indiretos que poderiam reintroduzir processors na API ou controllers no worker.

## Organização do código

```text
api/src/
├── app/             composition roots e lifecycle dos processos
├── commands/        scripts de linha de comando (templates de e-mail e de contas)
├── common/          contratos e mecanismos transversais da API
├── config/          leitura e validação de configuração
├── database/        conexões compartilhadas e migrations
├── modules/         bounded contexts e features de negócio
├── shared/          capacidades técnicas reutilizáveis
├── types/           extensões e declarações TypeScript
├── main.ts          entrypoint HTTP
├── worker.ts        entrypoint assíncrono
└── worker-health.ts health check one-shot do worker
```

### `app/`

Contém wiring e lifecycle. Não contém regra de negócio.

Use essa área para:

- composition roots;
- agregação explícita de handlers e hydrators;
- bootstrap e shutdown;
- health e heartbeat específicos do processo;
- validação do role executado.

### `common/`

Contém elementos transversais usados principalmente pela aplicação HTTP:

- decorators;
- DTOs de plataforma;
- filtros;
- constantes e enums compartilhados;
- interfaces transversais;
- validação;
- utilitários sem ownership de um domínio específico.

Uma regra pertencente a Accounts, Auth ou outro bounded context não deve ser movida para `common/` apenas para facilitar imports.

### `config/`

Centraliza configuração tipada e validação de ambiente.

Novas variáveis devem:

- ser lidas em uma configuração com responsabilidade clara;
- ser validadas no bootstrap;
- respeitar o conjunto de secrets necessário para cada processo;
- ser adicionadas ao `.env.exemple`, na raiz do repositório;
- nunca possuir fallback que misture Redis de cache com Redis BullMQ.

### `database/`

Contém:

- `PostgresModule`;
- `RedisModule`;
- data source do TypeORM;
- migrations incrementais.

`synchronize` permanece desabilitado. Toda mudança de schema exige migration e atualização de `api/docs/database/schema.md`.

### `modules/`

Cada diretório representa um domínio ou capacidade de produto:

```text
api/src/modules/<domain>/
├── domain/
├── application/
├── infrastructure/
├── presentation/
└── *.module.ts
```

Os módulos atuais são:

- `accounts`;
- `assets`;
- `auth`;
- `budgets`;
- `categories`;
- `fiscal-notes`;
- `health`;
- `notifications`;
- `transactions`;
- `users`.

As fronteiras e a dívida técnica registrada entre eles estão em [Limites entre módulos](./architecture/module-boundaries.md).

### `shared/`

Contém capacidades técnicas reutilizáveis que não pertencem a um único domínio:

- eventos em memória;
- filas e configuração BullMQ;
- envio de e-mail;
- Object Storage;
- detecção de tipo de arquivo pelos bytes;
- transactional outbox;
- tracking de sessão;
- guards globais;
- logs, métricas e alertas operacionais;
- circuit breaker distribuído;
- backoff dos pollers e porta de disponibilidade de dependências.

`shared/` define contratos técnicos e adapters. Ele não deve importar módulos de negócio para descobrir quais eventos ou handlers existem. Essa ligação é responsabilidade das composition roots.

## Camadas de um módulo

```mermaid
flowchart LR
  Presentation["Presentation<br/>controllers + DTOs"] --> Application["Application<br/>use cases + ports"]
  Application --> Domain["Domain<br/>entities + VOs + repositories"]
  Infrastructure["Infrastructure<br/>ORM + adapters + mappers"] --> Domain
  Infrastructure --> Application
  Composition["NestJS modules"] --> Presentation
  Composition --> Application
  Composition --> Infrastructure
```

### Domain

Responsável por regras e invariantes de negócio.

Contém:

- entities e aggregate roots;
- value objects;
- domain events;
- factories;
- repository interfaces;
- domain errors.

Regras:

- não importar NestJS, TypeORM, Redis, BullMQ, SDK S3 ou DTO HTTP;
- não conhecer ORM entities;
- expor estado por getters;
- usar `create()` para validar dados novos;
- usar `reconstitute()` para hidratação confiável;
- manter value objects imutáveis;
- usar interfaces de repository pertencentes ao domínio.

### Application

Responsável por orquestrar uma ação do sistema.

Contém:

- um diretório por use case;
- DTOs TypeScript do use case;
- application services;
- portas para dependências externas;
- application errors;
- handlers que delegam para use cases.

Regras:

- use cases usam `execute(dto, options?)`;
- repositories são injetados por interface;
- regra que pertence à entidade não deve ficar no use case;
- contratos de aplicação não usam `class-validator`;
- BullMQ, S3 ou TypeORM concretos ficam atrás de portas;
- handlers não concentram regra de negócio.

### Infrastructure

Responsável por implementar contratos internos usando tecnologia externa.

Contém:

- ORM entities e repositories TypeORM;
- cached repositories;
- mappers;
- strategies e guards específicos de autenticação;
- adapters de filas, storage, e-mail ou processamento;
- hydrators de eventos persistidos.

Regras:

- ORM entities não saem da infraestrutura;
- mappers convertem domínio e persistência;
- `toDomain()` usa `reconstitute()`;
- campos sensíveis usam `select: false`;
- caches usam o Decorator pattern e são invalidados após escritas;
- erros de SDK são traduzidos antes de atravessar o adapter.

### Presentation

Responsável pela borda HTTP.

Contém:

- controllers;
- DTOs de request;
- DTOs de response;
- decorators Swagger ligados aos endpoints.

Regras:

- controllers apenas desserializam, chamam use cases e serializam;
- `userId` vem da sessão autenticada;
- DTOs de entrada usam `class-validator` e `class-transformer`;
- respostas nunca expõem entidades de domínio ou ORM;
- cada shape público declara seu identificador `object`;
- tokens e campos sensíveis nunca aparecem na resposta.

## Módulos por capacidade

Nem todo módulo NestJS representa um domínio. Alguns representam uma capacidade específica daquele domínio.

| Sufixo ou módulo              | Responsabilidade                               | Processo esperado |
| ----------------------------- | ---------------------------------------------- | ----------------- |
| `<Domain>Module`              | facade HTTP com controller e core              | API               |
| `<Domain>CoreModule`          | repositories e use cases compartilháveis       | API ou worker     |
| `<Domain>PersistenceModule`   | bindings mínimos de persistência               | API ou worker     |
| `<Domain>EventsModule`        | hydrators exportados pelo produtor             | worker            |
| `<Domain>EventHandlersModule` | handlers `@OnEvent` consumidores               | worker            |
| `<Domain>ProducerModule`      | criação de intenção e enqueue                  | API ou worker     |
| `<Domain>WorkerModule`        | processors, reconciliação e providers externos | worker            |

Exemplos atuais:

- Accounts e Categories separam core, HTTP e handlers de onboarding;
- Users separa persistência, core HTTP/avatar e hydrators;
- Auth separa os cores de sessão, verificação de e-mail e troca de senha dos controllers e strategies, e mantém hydrators e handlers em módulos próprios;
- Notifications separa persistência, producer, handlers e worker;
- Assets separa core de lifecycle, handlers de limpeza e o worker do reconciliador;
- Transactions mantém a facade HTTP com o producer da fila de anexos e separa o processor dessa fila em `TransactionsWorkerModule`;
- Budgets e Fiscal Notes separam o core da facade HTTP.

Crie um módulo por capacidade quando importar a facade completa ativaria controllers, processors, secrets ou bindings desnecessários.

## Dependências permitidas e proibidas

### Direção esperada

```text
presentation -> application -> domain
infrastructure -> application/domain
composition -> presentation/application/infrastructure
```

Dependências entre domínios devem passar por contratos e exports mínimos. Prefira importar um `CoreModule` ou `PersistenceModule` específico em vez da facade HTTP de outro domínio.

### Dependências proibidas

```text
domain -> @nestjs/*
domain -> TypeORM/ORM entities
domain -> infrastructure/presentation
application -> repository TypeORM concreto
application -> Queue BullMQ concreta
presentation -> repository
ApiModule -> OutboxDispatcherModule
ApiModule -> *EventHandlersModule
ApiModule -> NotificationsWorkerModule
WorkerModule -> *Controller ou módulo HTTP
shared/outbox -> módulos de negócio
Redis BullMQ -> configuração do Redis de cache
```

Imports de código do projeto usam o alias `@/`. Não use imports `src/*`.

## Fluxo HTTP síncrono

```text
Request
-> middleware e guards globais (OriginGuard, JwtAuthGuard, EmailVerificationStatusGuard, AuthThrottlerGuard)
-> DTO + ValidationPipe
-> controller
-> use case
-> entity/value object
-> repository interface
-> repository/adapter de infraestrutura
-> PostgreSQL ou serviço técnico
-> response DTO
```

Os quatro guards são globais e rodam nessa ordem. Rotas são protegidas por padrão; `@IsPublic()`, `@SkipOriginCheck()`, `@AllowPendingEmailVerification()` e `@SkipThrottle()` são exceções explícitas.

O controller não conhece detalhes de persistência. O use case não conhece o protocolo HTTP. O domínio não conhece o framework.

## Eventos e Transactional Outbox

Eventos comunicam fatos importantes entre módulos sem acoplar o produtor aos consumidores.

### Escrita

```text
use case
-> altera aggregate
-> salva aggregate com EntityManager
-> extrai domain events
-> grava outbox_messages com o mesmo EntityManager
-> commit PostgreSQL
```

Salvar dado de negócio e evento na mesma transação evita o estado em que a alteração é confirmada, mas o evento é perdido antes de ser publicado.

### Processamento

```text
worker faz polling
-> claim com FOR UPDATE SKIP LOCKED
-> status PROCESSING + lockedBy + lockedUntil
-> hydrator valida payload persistido
-> EventEmitter2 publica dentro do worker
-> handlers idempotentes executam use cases
-> worker marca PUBLISHED se ainda possui o lease
-> falha gera retry ou DEAD
```

O EventEmitter2 não atravessa processos. A fronteira durável entre API e worker é o PostgreSQL.

### Concorrência e recuperação

- múltiplos workers podem operar simultaneamente;
- `SKIP LOCKED` evita claim concorrente da mesma tentativa;
- `lockedBy` protege as transições finais;
- leases ativos são renovados durante processamentos longos;
- um worker antigo não pode sobrescrever o resultado do novo dono;
- shutdown interrompe novos claims e aguarda tarefas ativas;
- mensagens não concluídas voltam a ser elegíveis após a expiração do lease.

Outbox e handlers têm semântica at-least-once. Toda reação deve ser idempotente e protegida também por invariantes no banco quando houver concorrência.

Para criar um novo evento, siga [Add Event](./events/add-event.md).

## Filas e jobs

BullMQ executa tarefas assíncronas com retry. Ele não substitui a outbox.

### Divisão de responsabilidades

- `JobsModule` configura conexão, prefixo e defaults globais;
- o módulo de aplicação define uma porta para produção do job;
- o adapter de infraestrutura usa BullMQ;
- o producer pode existir na API e no worker;
- processors são registrados somente no worker;
- cada fila define nomes de job e payloads versionáveis;
- payloads carregam somente identificadores mínimos, nunca secrets.

Filas atuais:

| Fila                                   | Job                               | Payload              | Producer           | Processor                                    |
| -------------------------------------- | --------------------------------- | -------------------- | ------------------ | -------------------------------------------- |
| `notifications.email`                  | `send-email-message`              | `emailMessageId`     | API e worker       | `EmailMessageProcessor` (Notifications)      |
| `transaction-attachments-optimization` | `optimize-transaction-attachment` | `assetId` e `userId` | API (Transactions) | `TransactionAttachmentOptimizationProcessor` |

### Redis dedicado

BullMQ usa uma instância Redis separada do cache e das sessões.

Motivos:

- jobs dependem de chaves que não podem sofrer eviction;
- a configuração usa `noeviction`;
- AOF preserva dados operacionais;
- carga de filas não compete com sessões e cache;
- credenciais e falhas ficam isoladas.

O Redis de cache e sessões também roda com AOF e `noeviction` no Docker Compose; a separação existe para isolar carga, credenciais e falhas, e porque nenhuma variável `BULLMQ_*` usa o Redis de cache como fallback.

### Intenção persistida e reconciliação

No fluxo de e-mail:

```text
caso de uso ou handler
-> persiste email_messages
-> tenta adicionar job com jobId determinístico
-> processor carrega a intenção pelo id
-> envia pelo MailService
-> persiste SENT ou falha conhecida
```

Se o commit no PostgreSQL ocorrer e o enqueue falhar, o reconciliador do worker encontra intenções `PENDING` ou `FAILED_RETRYABLE` antigas e usa o mesmo `jobId` para tentar novamente.

Isso garante recuperação da intenção, mas não promete exactly-once no provider externo. Se o provider aceitar o e-mail e o processo morrer antes de persistir `SENT`, um retry pode repetir o envio.

A otimização de anexos não usa intenção persistida: o job é enfileirado depois do commit e, se o enqueue falhar, o erro é apenas registrado em log e o anexo permanece com o arquivo original, sem reconciliação.

Detalhes operacionais estão em [Workers e Filas](./platform/workers/README.md).

## Assets e Cloudflare R2

O backend separa identidade e lifecycle do arquivo dos bytes armazenados.

| Parte                         | Responsabilidade                                            |
| ----------------------------- | ----------------------------------------------------------- |
| Módulo consumidor, como Users | decide o significado e quando trocar a referência           |
| Assets                        | registra ownership, purpose, storage key, metadata e status |
| Object Storage                | envia, consulta e remove bytes por bucket e key             |
| Cloudflare R2                 | armazena os objetos pela API compatível com S3              |

O PostgreSQL não armazena a imagem. Ele armazena o registro do asset. O R2 não decide ownership, purpose ou regra de negócio.

Há dois buckets: o público guarda avatares (`USER_AVATAR`) e o privado guarda anexos de transações (`TRANSACTION_ATTACHMENT`), lidos por URL assinada de curta duração.

### Fluxo atual de avatar

```mermaid
sequenceDiagram
  participant Client
  participant Users
  participant Assets
  participant R2
  participant PostgreSQL
  participant Worker

  Client->>Users: PUT /users/me/avatar
  Users->>Users: detectar tipo real e gerar WebP
  Users->>Assets: reservar PENDING_UPLOAD
  Users->>R2: enviar bytes
  Users->>PostgreSQL: READY + avatarAssetId + outbox
  PostgreSQL-->>Worker: user.avatar.updated
  Worker->>R2: remover objeto anterior
  Worker->>Assets: marcar DELETED
```

Remover o avatar (`DELETE /users/me/avatar`) segue o mesmo caminho: o evento `user.avatar.removed` leva o worker a remover o objeto.

Regras:

- `file-type` identifica o formato pelos bytes;
- Sharp normaliza dimensões, remove metadata e converte para WebP;
- a storage key é gerada fora do adapter;
- a URL pública é derivada de `publicBaseUrl + storageKey`;
- endpoint, bucket e URL não são persistidos como regra do domínio;
- exclusão externa é idempotente;
- falha temporária mantém o asset recuperável em `DELETE_PENDING`, e o reconciliador do worker repete a remoção;
- SDK S3 fica restrito ao adapter `S3ObjectStorageAdapter`.

### Anexos de transações

O upload de anexos passa pela API, que registra os assets no bucket privado e enfileira a otimização. O worker baixa o original, gira por EXIF, reduz para caber em 2560x2560 sem ampliar, converte para WebP e sobrescreve o objeto na mesma key, sob lock do asset e com compensação se ele deixar de estar `READY` durante o processamento. A otimização é best-effort: sem ela, o arquivo original continua válido.

Leia [Assets](./assets/README.md), [Object Storage](./storage/README.md), [Update User Avatar](./users/flows/update-user-avatar.md) e [Add Transaction Attachment](./transactions/flows/add-transaction-attachment.md).

## Autenticação orientada a sessões

Tokens são transportados em cookies HTTP-only:

- `accessToken` com `Path=/`;
- `refreshToken` com `Path=/auth`.

O Redis mantém estado de sessão por `jti` do refresh token:

- metadata da sessão;
- índice de sessões ativas do usuário, limitado a 10 sessões (as mais antigas são descartadas primeiro);
- família do refresh token, que aponta para o único `jti` vivo da cadeia;
- blacklist de access tokens revogados.

Esse desenho permite:

- listar dispositivos e sessões conectadas;
- identificar a sessão atual;
- revogar uma sessão específica;
- encerrar todas as sessões diante de replay;
- invalidar access tokens antes do vencimento;
- rotacionar refresh tokens a cada renovação.

Todo refresh token carrega o `fid` da família criada no login. Na rotação, um script Lua atômico remove a sessão anterior, registra a nova e aponta a família para o novo `jti`. Se o token apresentado for válido, mas seu `jti` não for o vivo da família, o sistema interpreta o cenário como replay: revoga todas as sessões do usuário, incrementa `users.credential_version` e responde `401` com `POTENTIAL_SESSION_HIJACKING`. Token de uma sessão já encerrada (família inexistente) recebe `401` simples, sem revogar as demais sessões.

Cookies reduzem exposição do token ao JavaScript. O `OriginGuard` valida `Origin` ou `Referer` contra `CSRF_ALLOWED_ORIGINS` em toda requisição de método não seguro (fora `GET`, `HEAD` e `OPTIONS`) para mitigar CSRF; requisições sem nenhum dos dois cabeçalhos, como as de clientes de linha de comando, passam.

Leia [Auth](./auth/README.md) e [Sessão Stateful](./auth/concepts/session-state.md).

## Persistência, dinheiro e tempo

### PostgreSQL

PostgreSQL é fonte da verdade para:

- dados de negócio;
- relacionamentos e invariantes;
- outbox;
- intenção e status de e-mails;
- lifecycle de assets.

Repository interfaces pertencem ao domínio. Implementações TypeORM pertencem à infraestrutura. Alterações de schema são feitas somente por migrations incrementais.

### Redis

Existem duas instâncias, ambas com AOF e `noeviction` no Docker Compose:

- Redis de cache e sessões: cache de leitura (descartável), sessões, rate limiting, estado de troca de senha e dados de Fiscal Notes;
- Redis BullMQ, dedicado a filas.

Nenhum fluxo deve assumir que uma entrada de cache é a fonte da verdade. Como o Redis de cache e sessões não evicta chaves, ao atingir `maxmemory` as escritas passam a falhar em vez de descartar entradas.

### Valores monetários

Dinheiro não usa `number` fracionário. Valores são armazenados e trafegados como centavos inteiros seguros (`amountCents`, coluna `bigint`).

### Dados temporais

- `DateOnly` representa data civil `YYYY-MM-DD`, sem hora ou timezone;
- `Instant` representa um ponto no tempo e é persistido como `timestamptz`.

Nunca converta `DateOnly` para `Date` nem use `toISOString().slice(0, 10)`.

Leia [Datas e Instantes](./platform/dates-and-times/README.md).

## Tratamento de erros

```text
Request
-> controller
-> use case
-> domain
-> DomainError ou ApplicationError
-> AppExceptionFilter
-> contrato HTTP padronizado
```

- `DomainError` representa violação de regra da entidade, value object ou factory;
- `ApplicationError` representa falha descoberta durante a orquestração;
- validação de DTO permanece na borda HTTP;
- o filtro global converte códigos internos em status HTTP;
- erros de worker não são convertidos em `HttpException`;
- stack traces, SQL bruto, secrets e payloads sensíveis não chegam ao cliente.

Leia [Platform Error Handling](./errors/README.md).

## Estratégia de testes

As suítes têm responsabilidades diferentes.

| Nível           | Onde roda                                   | Dependências                               | O que valida                                                        |
| --------------- | ------------------------------------------- | ------------------------------------------ | ------------------------------------------------------------------- |
| Unitário        | próximo ao código em `api/src/**/*.spec.ts` | mocks e objetos em memória                 | entidades, VOs, use cases, adapters isolados e configuração         |
| Composição      | `api/src/app/process-composition.spec.ts`   | container DI do Nest                       | capacidades presentes e ausentes em API e worker                    |
| E2E             | `api/test/*.e2e-spec.ts`                    | aplicação Nest inicializada                | contrato HTTP, guards, pipes, filters e serialização                |
| Integração      | `api/test/*.integration-spec.ts`            | Testcontainers e Toxiproxy                 | PostgreSQL, Redis, BullMQ, leases, concorrência e recuperação       |
| Smoke da imagem | GitHub Actions + Docker Compose             | imagem final e serviços reais descartáveis | varredura da imagem, migrations, API, worker, readiness e health do artefato implantável |

### Testes unitários

- domínio usa testes Node.js puros;
- casos de uso usam mocks de interfaces;
- cached repositories usam `REDIS_CLIENT` mockado;
- nenhuma suíte depende de ordem de execução ou `setTimeout`;
- chamadas a repository verificam entidades de domínio, não objetos primitivos.

### Testes E2E

Usam Supertest contra a aplicação Nest inicializada e verificam o comportamento observado pelo cliente HTTP.

### Testes de integração

Exigem Docker e executam em série. A suíte:

- compila os entrypoints;
- inicia PostgreSQL e Redis descartáveis;
- aplica migrations;
- valida `FOR UPDATE SKIP LOCKED`;
- executa múltiplos workers;
- valida TTL, heartbeat e deduplicação BullMQ;
- usa Toxiproxy para simular indisponibilidade e recuperação.

Mocks não substituem essa suíte porque não reproduzem a semântica de concorrência e falhas das dependências reais.

### Smoke da imagem

A pipeline constrói a imagem que será publicada e executa:

1. PostgreSQL, Redis de cache e Redis BullMQ;
2. migrations por meio da imagem;
3. containers separados de API e worker;
4. readiness da API;
5. health one-shot do worker.

Esse teste protege Dockerfile, entrypoints compilados, commands, variáveis e wiring de produção.

Comandos, executados em `api/`:

```bash
npm run test
npm run test:e2e
npm run test:integration
npm run test:cov
```

O catálogo das suítes E2E e de integração está em [Testes do backend](./tests/README.md).

## Como evoluir a arquitetura

### Nova feature

1. Leia a documentação do domínio e as specs relacionadas.
2. Crie ou atualize `requirements.md`, `design.md`, `tasks.md` e `decisions.md`.
3. Defina o bounded context responsável.
4. Modele regras e invariantes no domínio.
5. Defina repository interfaces e portas internas.
6. Implemente o use case na aplicação.
7. Implemente adapters e persistência na infraestrutura.
8. Adicione a borda HTTP ou assíncrona adequada.
9. Componha providers no módulo de capacidade correto.
10. Adicione testes no nível capaz de provar o comportamento.
11. Atualize docs de domínio, integração e operação.

### Novo endpoint

- controller em `presentation/http`;
- request e response DTOs em `presentation/dto`;
- regra executada por um use case;
- usuário autenticado obtido por `@CurrentUser()`;
- response DTO explícito;
- erros documentados no Swagger;
- E2E quando o contrato HTTP for relevante.

### Novo evento

- evento no domínio produtor;
- registro no aggregate;
- persistência com a mesma transação;
- hydrator na infraestrutura do produtor;
- export no `<Domain>EventsModule`;
- registro no `OutboxRehydratorsModule`;
- handler idempotente no módulo consumidor;
- registro no `<Domain>EventHandlersModule` e `WorkerEventConsumersModule`;
- atualização do catálogo e mapa de eventos.

### Nova fila ou job

- crie uma spec própria;
- defina nome da fila, job e payload mínimo;
- crie uma porta na aplicação;
- implemente o producer com BullMQ na infraestrutura;
- registre o processor somente no worker;
- defina idempotência, `jobId`, attempts, backoff e concurrency;
- teste retry, deduplicação, shutdown e recuperação;
- nunca importe `Queue` concreta no domínio.

### Novo tipo de asset

- o módulo consumidor define significado e limites;
- Assets controla ownership e lifecycle;
- uma factory gera a storage key;
- Object Storage recebe bucket, key, bytes e metadata técnica;
- falhas após upload precisam de compensação ou reconciliação;
- substituição e remoção devem ser idempotentes.

### Mudança de banco

1. Leia `api/docs/database/schema.md` e migrations relacionadas.
2. Altere a ORM entity.
3. Gere ou crie uma migration incremental.
4. Revise o SQL gerado.
5. Atualize `api/docs/database/schema.md`.
6. Execute testes de integração.
7. Nunca altere uma migration já aplicada.

## Requisitos não funcionais

### Segurança

- isolamento multi-tenant por `userId` da sessão;
- cookies HTTP-only e proteção de origem;
- worker sem porta pública;
- secrets mínimos por processo;
- payloads assíncronos sem tokens ou secrets;
- logs sem PII desnecessária;
- containers executados como usuário não root.

### Confiabilidade

- transações PostgreSQL para dados e outbox;
- at-least-once explicitamente assumido;
- handlers idempotentes;
- leases com ownership;
- jobs com retry e backoff;
- reconciliação entre intenção persistida e fila;
- shutdown gracioso.

### Escalabilidade

- API e worker escalam independentemente;
- múltiplos workers coordenam claims com PostgreSQL;
- concurrency e batch são configuráveis;
- filas podem ser separadas em workers próprios quando houver evidência operacional;
- o sistema permanece monólito modular enquanto a autonomia de dados e equipes não justificar microserviços.

### Operabilidade

- liveness e readiness da API;
- heartbeat e health one-shot do worker;
- logs distinguíveis por process role e worker instance;
- consultas para backlog, mensagens `DEAD` e intenções antigas;
- deploy por digest imutável;
- rollback preservando PostgreSQL, outbox e Redis BullMQ.

## Modos de falha

| Falha                                 | Efeito esperado                       | Recuperação                                         |
| ------------------------------------- | ------------------------------------- | --------------------------------------------------- |
| Worker indisponível                   | API continua e outbox acumula backlog | worker processa mensagens ao retornar               |
| Redis BullMQ indisponível após commit | intenção permanece no PostgreSQL      | reconciliador reenfileira com o mesmo `jobId`       |
| Worker morre durante uma mensagem     | lease fica ativo até expirar          | outra instância recupera a mensagem                 |
| Worker antigo perde o lease           | update final é rejeitado              | novo owner conclui a tentativa                      |
| Handler parcial falha                 | evento entra em retry                 | handlers toleram repetição                          |
| Provider aceita e-mail antes da queda | pode haver duplicidade externa        | observabilidade e semântica at-least-once explícita |
| R2 falha na limpeza                   | asset permanece `DELETE_PENDING`      | retry da outbox repete remoção idempotente          |
| Redis de cache perde dado             | cache miss                            | repository consulta a fonte persistente             |
| Redis de sessões indisponível         | autenticação stateful fica degradada  | health e operação precisam sinalizar a dependência  |
| PostgreSQL indisponível               | API responde `503 DATABASE_UNAVAILABLE`; pollers do worker pausam com backoff | readiness e deploy impedem tráfego saudável; o monitor do worker alerta |
| Enqueue da otimização de anexo falha  | anexo permanece com o arquivo original | nenhuma; a otimização é best-effort                 |
| Deploy sobrepõe workers               | possível repetição de tentativa       | `SKIP LOCKED`, ownership e idempotência             |

## Decisões e trade-offs

As decisões detalhadas da separação entre API e worker estão registradas em [Decisions — API and Worker Process Separation](./specs/platform/api-worker-separation/specs/decisions.md).

As escolhas principais são:

- monólito modular em vez de microserviços;
- duas composition roots em vez de providers condicionais;
- mesma imagem Docker com commands diferentes;
- PostgreSQL outbox em vez de EventEmitter entre processos;
- Redis BullMQ dedicado em vez de compartilhar o cache;
- worker combinado inicialmente, com módulos internos separáveis;
- semântica at-least-once em vez de uma promessa incorreta de exactly-once.

Essas decisões reduzem a complexidade operacional e preservam caminhos claros de evolução.

## Documentos relacionados

- [Limites entre módulos](./architecture/module-boundaries.md)
- [Compatibilidade de rollout e contratos ativos](./architecture/compatibility.md)
- [Database Schema](./database/schema.md)
- [Events](./events/README.md)
- [Workers e Filas](./platform/workers/README.md)
- [Assets](./assets/README.md)
- [Object Storage](./storage/README.md)
- [Auth](./auth/README.md)
- [Platform Error Handling](./errors/README.md)
- [Observabilidade](./platform/observability/README.md)
- [Fiscal Notes](./fiscal-notes/README.md)
- [Testes do backend](./tests/README.md)
- [Deploy](./deploy.md)
- [Specs](./specs/)
