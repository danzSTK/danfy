---
area: specifications
type: index
status: current
last_reviewed: 2026-12-31
---

# Especificações técnicas

As specs registram requisitos, desenho, tarefas e decisões de mudanças relevantes antes e durante sua implementação.

## Estrutura

```text
<contexto>/<feature>/specs/
├── requirements.md
├── design.md
├── tasks.md
└── decisions.md
```

- `requirements.md`: comportamento esperado, casos limite e critérios de aceite;
- `design.md`: arquitetura, componentes, dependências e fluxo de dados;
- `tasks.md`: decomposição e estado da implementação;
- `decisions.md`: escolhas técnicas, alternativas e impactos.

## Accounts

- [Account summary](./accounts/account-summary/specs/requirements.md)
- [Account templates (#91)](./accounts/account-templates/specs/requirements.md)
- [Balance summary](./accounts/balance-summary/specs/requirements.md)

## Assets

- [Asset reconciler (#127)](./assets/asset-reconciler/specs/requirements.md)

## Auth

- [Email verification](./auth/email-verification/specs/requirements.md)
- [Alteração de senha autenticada](./auth/change-password/specs/requirements.md)
- [Limite UTF-8 de senhas locais (#80)](./auth/password-byte-limit/specs/requirements.md)
- [Login Google sem vínculo automático por e-mail (#90)](./auth/google-login-account-linking/specs/requirements.md)
- [Vínculo do provider EMAIL ao e-mail principal (#79)](./auth/link-email-provider/specs/requirements.md)
- [Limites de autenticação configuráveis e documentação de proxy (#183)](./auth/auth-throttle-config/specs/requirements.md)
- [Limite de sessões ativas por usuário (#172)](./auth/session-limit/specs/requirements.md)
- [Validação de segredos no boot e claim `typ` nos JWTs (#175)](./auth/jwt-secrets-and-token-type/specs/requirements.md)
- [Invalidação de cookies e observabilidade na borda JWT (#67, #68)](./auth/jwt-edge-hardening-and-observability/specs/requirements.md)

## Budgets

- [Orçamentos mensais, pacing e Saldo Livre (Safe-to-Spend)](./budgets/monthly-budgets/specs/requirements.md)

## Categories

- [Subcategorias em 2 níveis (N1)](./categories/subcategories/specs/requirements.md)

## Fiscal Notes

- [Leitura e importação de NFC-e (SEFAZ-CE) (#144)](./fiscal-notes/nfce-ce-reader/specs/requirements.md)
- [SEFAZ-PI, SEFAZ BR Relay e matriz multi-UF (#147)](./fiscal-notes/sefaz-pi-br-relay/specs/requirements.md)

## Notifications

- [Welcome email](./notifications/welcome-email/specs/requirements.md)
- [Registro de templates de e-mail](./notifications/email-template-registry/specs/requirements.md)
- [Parâmetros sensíveis de e-mail cifrados e descartados (#182)](./notifications/email-params-encryption/specs/requirements.md)

## Platform

Specs de CI, releases, dependências e estrutura do repositório ficam em [`docs/specs/`](../../../docs/specs/README.md).

- [Separação entre API e worker](./platform/api-worker-separation/specs/requirements.md)
- [Publicação de containers](./platform/container-publication/specs/requirements.md)
- [Hardening da imagem de runtime e remoção do `.trivyignore` (#179)](./platform/runtime-image-hardening/specs/requirements.md)
- [Indisponibilidade de dependências detectada, rápida e silenciosa](./platform/database-availability/specs/requirements.md)
- [Erros de cliente antes do roteamento sem 500 nem alerta](./platform/http-client-error-handling/specs/requirements.md)
- [Email provider](./platform/email-provider/specs/requirements.md)
- [Deploy de produção](./platform/production-deploy/specs/requirements.md)
- [Infraestrutura de filas](./platform/queue-infrastructure/specs/requirements.md)
- [Observabilidade da plataforma](./platform/observability/specs/requirements.md)
- [Objetos de resposta](./platform/response-objects/specs/requirements.md)
- [PostgreSQL auto-hospedado](./platform/self-hosted-postgres/specs/requirements.md)
- [Montagem condicional do Swagger (#189)](./platform/swagger-toggle/specs/requirements.md)
- [Contracts de compatibilidade da v0.3.0](./platform/v0-3-compatibility-contracts/specs/requirements.md)

## Tests

- [Governança de testes E2E e integração](./tests/e2e-integration-governance/specs/requirements.md)

## Transactions

- [Core de transações](./transactions/core/specs/requirements.md)
- [Filtros, paginação e resumo](./transactions/list-filters-summary/specs/requirements.md)
- [Reajuste automático de saldo](./transactions/balance-adjustment/specs/requirements.md)
- [Limites de valor e volume por conta (#188)](./transactions/amount-limits/specs/requirements.md)
- [Anexos de transações (#131)](./transactions/transaction-attachments/specs/requirements.md)

## Users

- [Alteração de username](./users/change-username/specs/requirements.md)
- [Estado de leitura do changelog](./users/changelog-seen/specs/requirements.md)

## Processo de manutenção

1. altere requisitos quando uma regra de negócio mudar;
2. altere design quando a solução técnica mudar;
3. altere tasks quando o escopo ou a ordem do trabalho mudar;
4. registre em decisions escolhas e trade-offs relevantes;
5. mantenha a documentação operacional alinhada ao comportamento já implementado.
