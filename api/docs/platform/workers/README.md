---
area: platform
type: index
status: current
last_reviewed: 2026-12-31
related:
  - ./queue-infrastructure.md
  - ./worker-operations.md
  - ./dependency-monitor-and-poller-backoff.md
  - ../../events/README.md
---

# Workers e Processamento Assíncrono

Este contexto documenta a infraestrutura de filas, a execução desacoplada do processo Worker e os procedimentos operacionais de monitoramento e recuperação de jobs em segundo plano.

## Mapa do Contexto

- [Queue Infrastructure](./queue-infrastructure.md) — Infraestrutura BullMQ, filas existentes (`notifications.email` e `transaction-attachments-optimization`), conexão com Redis dedicado, variáveis, papéis de processo (`PROCESS_ROLE`) e retry.
- [Worker Operations](./worker-operations.md) — Comandos, healthcheck, heartbeat, consultas de backlog, alertas mínimos, shutdown, rollback e escala.
- [Monitor de Dependências e Backoff dos Pollers](./dependency-monitor-and-poller-backoff.md) — `DependencyHealthMonitor` (somente worker), histerese 3/2, alertas `worker:dependency:*`, gate do PostgreSQL e backoff exponencial dos pollers com log apenas na transição.

## Responsabilidade da Pasta

Consulte esta pasta quando a tarefa envolver:
- Criação, configuração ou consumo de filas BullMQ (`@nestjs/bullmq`).
- Processadores de jobs em segundo plano (`WorkerHost`).
- Concorrência de workers, consumo de CPU/memória em tarefas assíncronas.
- Monitoramento de instâncias, healthcheck de worker e recuperação operacional.
- Indisponibilidade de PostgreSQL/Redis após o boot, alerta de dependência e backoff de pollers.
