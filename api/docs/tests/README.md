---
area: tests
type: reference
status: current
related:
  - ../../../docs/ci-cd/continuous-integration.md
  - ../specs/tests/e2e-integration-governance/specs/requirements.md
  - ./e2e/README.md
  - ./integration/README.md
  - ./reference/suite-documentation-template.md
---

# Testes do backend

Este módulo documenta as suítes executadas fora dos testes unitários próximos ao
código. A fonte executável permanece em `api/test/`; estas páginas explicam
responsabilidade, limites e dependências operacionais.

## Categorias

| Categoria  | Padrão                             | Comando                    | Infraestrutura real |
| ---------- | ---------------------------------- | -------------------------- | ------------------- |
| Unitário   | `api/src/**/*.spec.ts`             | `npm test`                 | não                 |
| E2E        | `api/test/*.e2e-spec.ts`           | `npm run test:e2e`         | não atualmente      |
| Integração | `api/test/*.integration-spec.ts`   | `npm run test:integration` | conforme a suíte    |

Os comandos são executados a partir de `api/`. O comando agregado da categoria é
obrigatório antes de concluir uma mudança; filtros por arquivo servem apenas para
diagnóstico local.

## Execução na CI

O workflow `Backend CI` (`.github/workflows/backend-ci.yml`) roda estes testes
quando a categoria `api` muda:

| Job                   | Docker | Comandos                                                                  |
| --------------------- | :----: | ------------------------------------------------------------------------- |
| `Unit and E2E tests`  |  não   | `npm run test:cov -- --runInBand` e `npm run test:e2e -- --runInBand`     |
| `Integration tests`   |  sim   | `npm run test:integration` (build, depois Jest `--runInBand`; limite de 20 minutos no job) |

O job `Unit and E2E tests` define variáveis fictícias de ambiente e não tem
PostgreSQL nem Redis. As suítes de integração configuram os próprios serviços
descartáveis por Testcontainers. Detalhes do fluxo em
[CI](../../../docs/ci-cd/continuous-integration.md).

## Catálogos

- [E2E](./e2e/README.md): bordas HTTP e contratos NestJS (inclui [budgets](./e2e/budgets.md)).
- [Integração](./integration/README.md): PostgreSQL, Redis, BullMQ, Toxiproxy,
  processos e componentes reais (inclui [budgets-postgres](./integration/budgets-postgres.md) e [transactions-account-amount-limits-postgres](./integration/transactions-account-amount-limits-postgres.md) e [transactions-list-search-postgres](./integration/transactions-list-search-postgres.md)).

## Regra de manutenção

Ao criar, alterar, renomear ou remover uma suíte E2E ou de integração:

1. usar a skill `test-suite-governance`;
2. avaliar dependências locais e da CI antes de implementar;
3. comunicar antes de qualquer mudança necessária na pipeline;
4. atualizar a página da suíte e os índices na mesma entrega;
5. documentar dependência nova, disponibilidade, cleanup, timeout e segurança;
6. executar a suíte direcionada e depois o comando agregado.

Use [o template](./reference/suite-documentation-template.md) para novas páginas.

