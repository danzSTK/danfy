# Módulo Health — Instruções Locais

Este módulo expõe probes de liveness e readiness para o Docker Compose, o NGINX, o CD e o monitoramento operacional da API.

## Documentação Obrigatória
Antes de planejar ou alterar código neste módulo, leia:
- `api/docs/deploy.md` — Seção "Health Checks" (probes HTTP de liveness e readiness).
- `docs/ci-cd/continuous-delivery.md` (raiz do repositório) — Validação da readiness no CD.
- `api/docs/specs/platform/database-availability/specs/requirements.md` — Requisitos RR-01 a RR-05 (readiness) e RM-01 a RM-05 (monitor de dependências no worker).

## Regras de Fronteira e Invariantes
- **Endpoints Públicos:** `GET /health/liveness` e `GET /health/readiness` são públicos (`@IsPublic()` no controller) e ficam fora do rate limiting (`@SkipThrottle`). O custo da readiness é limitado pelo cache.
- **Readiness:** A verificação valida a conectividade real com PostgreSQL (`SELECT 1`) e Redis (`PING`), com limite de 1 s por sonda, sem abrir transações demoradas, e o uso de heap da API (limite de 300 MB).
- **Isolamento:** Não acople regras de negócio ou use cases de domínio aos controllers de saúde.
- **Readiness (corpo e cache):** `GET /health/readiness` responde `{ object: 'health.readiness', status: 'ok' | 'error', checks: { postgres, redis, memory_heap } }` com `up`/`down` e `503` quando algum check está `down`. Nunca inclua mensagens de erro, endereços, portas ou credenciais no corpo (RR-01). A verificação vive em `ReadinessService`: cache em memória por `HEALTH_READINESS_CACHE_TTL_MS` (padrão 5000 ms) e uma única verificação em voo compartilhada (RR-02). A resposta HTTP leva `Cache-Control: no-cache, no-store, must-revalidate`: o cache é interno ao serviço, não de proxies e clientes.
- **Sem alerta e sem `UNHANDLED_HTTP_EXCEPTION`:** dependência fora é resposta normal `503` do controller, não exceção; o alerta de dependência é do monitor do worker (RM-04).
- **Liveness:** continua sem checar dependências (RR-05).
- **Consumidores:** O CD e o heartbeat externo dependem apenas do status HTTP da readiness.
