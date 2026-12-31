---
area: platform
type: index
status: current
last_reviewed: 2026-12-31
---

# Plataforma Danfy

Este diretório organiza as regras técnicas e convenções operacionais transversais da aplicação, estruturadas de forma modular por pastas de contexto.

## Contextos Modulares

Para evitar sobrecarga de contexto, consulte diretamente a pasta correspondente ao escopo da tarefa:

- [Observabilidade (`observability/`)](./observability/README.md) — Logging estruturado (Pino), correlação API/Worker, política Zero-PII, métricas leves e alertas operacionais no Telegram.
- [Workers e Filas (`workers/`)](./workers/README.md) — Infraestrutura BullMQ, concorrência, processadores em background e operações do Worker.
- [E-mail Transacional (`email/`)](./email/README.md) — Provedor Brevo, contratos de envio e adapters.
- [Datas e Instantes (`dates-and-times/`)](./dates-and-times/README.md) — Separação rigorosa entre `DateOnly` e `Instant` e regras de persistência.
- [Objetos de Resposta (`response-objects/`)](./response-objects/README.md) — Padronização de DTOs com o discriminador `object`.

Padrões, CI/CD e serviços externos valem para todos os projetos e ficam em [`docs/`](../../../docs/README.md).
