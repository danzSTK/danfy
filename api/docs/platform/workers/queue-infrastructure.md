---
area: platform
type: guide
status: current
related:
  - ../../specs/platform/queue-infrastructure/specs/requirements.md
  - ../../specs/platform/queue-infrastructure/specs/design.md
  - ../../events/README.md
---

# Queue Infrastructure

O backend usa BullMQ como infraestrutura base para filas e workers assíncronos.

`JobsModule` registra apenas a configuração compartilhada. Cada fila concreta, com seu producer e seu processor, pertence ao módulo de domínio que a usa (veja [Filas existentes](#filas-existentes)).

## Código

Arquivos principais:

```text
api/src/config/queue.config.ts
api/src/shared/jobs/jobs.module.ts
api/src/shared/jobs/constants/queue.constants.ts
```

`JobsModule` configura `BullModule.forRootAsync` com:

- conexão Redis;
- prefixo das chaves BullMQ;
- attempts padrão;
- backoff padrão;
- retenção padrão de jobs concluídos e falhos.

## Filas Existentes

| Fila | Job | Payload | Producer (API) | Processor (worker) | Concorrência |
| --- | --- | --- | --- | --- | --- |
| `notifications.email` | `send-email-message` | `{ emailMessageId }` | `BullmqEmailJobQueueProducer`, com `jobId` determinístico `email-message-<id>` | `EmailMessageProcessor` | `BULLMQ_DEFAULT_CONCURRENCY` |
| `transaction-attachments-optimization` | `optimize-transaction-attachment` | `{ assetId, userId }` | `BullmqTransactionAttachmentJobQueueProducer`, sem `jobId` | `TransactionAttachmentOptimizationProcessor` | `1` (fixa) |

Ambas usam os attempts, o backoff e a retenção padrão de `QueueDefaults`.

- **E-mail:** a intenção `email_messages` é gravada antes do enqueue. Quando o prazo de entrega (`deliver_before`) da mensagem já venceu, o processor lança `UnrecoverableError` e o BullMQ não repete o job.
- **Otimização de anexo:** o job é criado quando anexos são adicionados a uma transação. Falha ao enfileirar é registrada em log (`warn`) e não interrompe a requisição. O processor ignora assets que não estejam `READY`.

## Variáveis

| Variável | Padrão | Uso |
| --- | --- | --- |
| `BULLMQ_REDIS_HOST` | obrigatória | host do Redis dedicado |
| `BULLMQ_REDIS_PORT` | `6379` | porta |
| `BULLMQ_REDIS_PASSWORD` | obrigatória em produção | senha |
| `BULLMQ_REDIS_DB` | `1` | database lógico |
| `BULLMQ_PREFIX` | `personal-finance` | prefixo das chaves BullMQ e do heartbeat |
| `BULLMQ_DEFAULT_ATTEMPTS` | `5` | tentativas por job |
| `BULLMQ_BACKOFF_TYPE` | `exponential` | `fixed` ou `exponential` |
| `BULLMQ_BACKOFF_DELAY_MS` | `5000` | atraso base do backoff |
| `BULLMQ_REMOVE_ON_COMPLETE` | `1000` | jobs concluídos retidos |
| `BULLMQ_REMOVE_ON_FAIL` | `5000` | jobs falhos retidos |
| `BULLMQ_DEFAULT_CONCURRENCY` | `5` | concorrência do processor de e-mail |

`BULLMQ_REDIS_HOST` é obrigatório. `BULLMQ_REDIS_PASSWORD` é obrigatória e não vazia com `NODE_ENV=production` (falha na validação de configuração); fora de produção, vazio ou ausente significa conexão sem autenticação, o que não é aceito pelo `docker-compose.yml` do repositório. Nenhuma variável BullMQ usa o Redis de cache como fallback. A referência completa está em [Configuração](../../configuration.md).

## Redis

BullMQ usa Redis dedicado no Docker Compose local:

```text
service: bullmq-redis
container: personal-finance-bullmq-redis
porta interna: 6379
porta local: 6381 (somente em 127.0.0.1, publicada apenas pelo docker-compose.dev.yml)
senha: BULLMQ_REDIS_PASSWORD obrigatória (--requirepass); processo roda como usuário redis
volume: bullmqredisdata
maxmemory: 128mb
maxmemory-policy: noeviction
appendonly: yes
```

Suba a infraestrutura local com:

```bash
docker compose --env-file .env \
  -f docker-compose.yml \
  -f docker-compose.dev.yml \
  up -d postgres redis bullmq-redis
```

O fluxo completo, incluindo configuração do ambiente, migrations, API e worker, está no [guia de desenvolvimento local](../../getting-started.md).

Para a API rodando localmente fora do Docker, use:

```text
BULLMQ_REDIS_HOST=localhost
BULLMQ_REDIS_PORT=6381
BULLMQ_REDIS_DB=0
```

O `BULLMQ_REDIS_DB=0` vem do `.env.exemple`; sem a variável, o padrão é `1`.

Para a API rodando em container, o `docker-compose.yml` sobrescreve o host para `bullmq-redis` e a porta para `6379`.

Para ambientes não locais, mantenha Redis dedicado para BullMQ.

Configuração recomendada:

```text
maxmemory-policy noeviction
appendonly yes
```

BullMQ depende de chaves internas no Redis. Políticas de eviction voltadas para cache podem remover dados de jobs e reduzir a confiabilidade da fila.

O Redis de cache/sessões continua separado no serviço `redis`, com política adequada para cache. Não aponte BullMQ para esse Redis em nenhum ambiente.

## Como Criar Novas Filas

Cada feature que precisar de fila deve ter sua própria spec.

O módulo consumidor deve definir:

- nome da fila;
- nomes dos jobs;
- payload versionado e serializável em JSON;
- regra de idempotência e `jobId`, quando necessário;
- attempts/backoff próprios, se o default global não servir;
- concurrency própria, se o default global não servir (como a fila de otimização de anexos, fixa em `1`).

Domínio, entidades e value objects não importam BullMQ.

Quando enfileirar um job fizer parte de regra de aplicação, crie uma porta na camada de aplicação e implemente essa porta na infraestrutura com BullMQ.

## Processos

`PROCESS_ROLE` define o entrypoint e não funciona como feature flag:

- `PROCESS_ROLE=api` (padrão): API HTTP, producers e escrita da outbox;
- `PROCESS_ROLE=worker`: dispatcher da outbox, EventEmitter2, handlers, reconciliadores (e-mails e assets), monitor de dependências, heartbeat e processors BullMQ.

Cada entrypoint confere o papel ao subir e falha com `Process role mismatch` se `PROCESS_ROLE` não for o esperado.

O processor de e-mail aplica `BULLMQ_DEFAULT_CONCURRENCY`; o de otimização de anexos roda com concorrência `1`. API e worker devem usar o mesmo `BULLMQ_PREFIX`, database e Redis dedicado.

## Outbox

BullMQ não substitui o outbox.

Use o outbox para garantir que eventos de domínio sejam persistidos junto da transação. Use BullMQ para executar trabalhos assíncronos retentáveis disparados por casos de uso ou handlers desses eventos.

A intenção `email_messages` é persistida antes do enqueue. Um reconciliador exclusivo do worker (`EmailMessageEnqueueReconciler`) reenfileira intenções `PENDING` ou `FAILED_RETRYABLE` antigas usando `jobId` determinístico. Ele roda a cada `EMAIL_ENQUEUE_RECONCILE_INTERVAL_MS` (30000), considera antigas as mensagens criadas há mais de `EMAIL_ENQUEUE_STALE_AFTER_MS` (30000) e reenfileira até `EMAIL_ENQUEUE_RECONCILE_BATCH_SIZE` (100) por ciclo.
