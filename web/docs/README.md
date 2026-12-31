---
area: documentation
type: index
status: current
last_reviewed: 2026-12-31
related:
  - ./architecture/module-boundaries.md
  - ./architecture/api-error-handling.md
  - ./design-system/danfy-finance-design-system.md
  - ./design-system/material-3-reference.md
  - ./accounts/README.md
  - ./auth/README.md
  - ./budgets/README.md
  - ./categories/README.md
  - ./fiscal-notes/README.md
  - ./notifications/README.md
  - ./transactions/README.md
---

# Documentação — Danfy Finance Frontend

Este índice organiza toda a documentação viva, arquitetural, de design system e de especificações do frontend (`web/`). Os caminhos desta pasta são relativos a `web/`; a documentação do backend fica em `../api/docs/` (contratos HTTP em `../api/docs/integrations/`) e a pasta `../docs/` da raiz traz só padrões, CI/CD, serviços externos e specs do repositório.

## Mapa de Leitura Rápida

### Arquitetura e Plataforma Frontend
- [Limites entre Módulos (`module-boundaries.md`)](./architecture/module-boundaries.md) — Fronteiras entre `app`, `shared` e `features`, API pública via `index.ts` e dívidas técnicas registradas.
- [Tratamento de Erros da API (`api-error-handling.md`)](./architecture/api-error-handling.md) — Contrato estável por `code`, parser tipado em `src/shared/errors`, validação de campos e superfícies UX.

### Design System e UX
- [Danfy Finance Design System](./design-system/danfy-finance-design-system.md) — Tokens Danfy Dark, semântica financeira, tipografia Inter, Apple HIG e WCAG 2.2.
- [Material 3 Reference](./design-system/material-3-reference.md) — Famílias de componentes Material 3, variantes, estados, espaçamento e mapeamento para tokens Danfy.

### Módulos de Domínio (Documentação Viva)
Cada módulo segue a estrutura modular A1 (`README.md`, `concepts/`, `flows/`, `decisions/`, `components/`, `reference/`) e possui instruções locais em `src/features/<modulo>/AGENTS.md`:

- [Módulo `accounts`](./accounts/README.md) — Contas financeiras, templates institucionais/personalizados, saldo derivado, filtro de período e resumo detalhado.
- [Módulo `auth`](./auth/README.md) — Autenticação por cookies HttpOnly, OAuth Google, verificação de e-mail, sessões, providers, alteração de senha, perfil/avatar, configurações (incluindo privacidade monetária local em `/settings/preferences`) e shell autenticado.
- [Módulo `budgets`](./budgets/README.md) — Orçamentos mensais de despesas (`/budgets`), painel adaptativo `Safe-to-Spend` (`CURRENT` / `PAST` / `FUTURE`), Pacing em 4 estados com ordenação por urgência, barra em 2 camadas + marcador do dia, hierarquia Pai → Subcategorias, trava suave retroativa, cópia mensal idempotente e `DashboardBudgetsWidget` na `/dashboard`.
- [Módulo `categories`](./categories/README.md) — Categorias e subcategorias em 2 níveis de receitas e despesas (sistema e personalizadas), herança visual, reorganização sem DnD, arquivamento sem cascata, exclusão e merge pesquisável (incluindo proteção de orçamentos vinculados).
- [Módulo `fiscal-notes`](./fiscal-notes/README.md) — Leitor de NFC-e (SEFAZ multi-UF) via câmera, foto ou chave/URL, página dedicada `/fiscal-notes` com busca/filtros/KPIs, lista de compras vinculada 1:1 a despesas (`EXPENSE`), importação atômica e desvínculo.
- [Módulo `notifications`](./notifications/README.md) — Central de Notificações (`/notifications`), catálogo estático de novidades/releases (mídia em carrossel de ilustrações nativas), Popover desktop na sidebar, entrada no menu Mais mobile e popup automático de release sincronizado com `POST /users/me/changelog-seen`.
- [Módulo `transactions`](./transactions/README.md) — Lançamentos (`INCOME`, `EXPENSE`, `TRANSFER`, `ADJUSTMENT`), filtros em URL (incluindo `includeSubcategories` e seletores hierárquicos), exibição `Pai › Subcategoria`, totais diários nos divisores por data, KPIs, confirmação de pendências, integração NFC-e e galeria de anexos.

### Especificações (Contratos de Mudança)
- `docs/specs/<modulo>/<feature>/specs/` — Contratos de Spec-Driven Development (`requirements.md`, `design.md`, `tasks.md`, `decisions.md`) governados pela skill `spec-driven-development`. Cada feature tem os quatro arquivos; os links abaixo apontam para o `requirements.md`. Specs com `status: historical` preservam o contexto de entregas antigas e não são normativas.
  - **`accounts`**
    - [Resumo do período no detalhe da conta (`accounts/account-detail-period-summary`)](./specs/accounts/account-detail-period-summary/specs/requirements.md)
    - [Metadata e centavos de conta (`accounts/account-sheet-metadata-cents`)](./specs/accounts/account-sheet-metadata-cents/specs/requirements.md) — histórica.
    - [Fluxo de contas por template (`accounts/account-templates-flow`)](./specs/accounts/account-templates-flow/specs/requirements.md)
    - [Saldos e filtro por período (`accounts/balance-period-filter`)](./specs/accounts/balance-period-filter/specs/requirements.md) — histórica.
  - **`auth`**
    - [Contrato de erros de auth v2 (`auth/auth-error-contract-v2`)](./specs/auth/auth-error-contract-v2/specs/requirements.md)
    - [Authenticated shell v2 (`auth/authenticated-shell-v2`)](./specs/auth/authenticated-shell-v2/specs/requirements.md) — histórica.
    - [Segurança e alteração de senha (`auth/change-password`)](./specs/auth/change-password/specs/requirements.md)
    - [Auth core (`auth/core`)](./specs/auth/core/specs/requirements.md) — histórica.
    - [Refresh de sessão coordenado entre abas (`auth/cross-tab-session-refresh`)](./specs/auth/cross-tab-session-refresh/specs/requirements.md)
    - [Verificação de e-mail e status de reenvio (`auth/email-verification`)](./specs/auth/email-verification/specs/requirements.md)
  - **`budgets`**
    - [Orçamentos Mensais, Pacing e Safe-to-Spend (`budgets/monthly-budgets`)](./specs/budgets/monthly-budgets/specs/requirements.md)
  - **`categories`**
    - [Lista responsiva de categorias (`categories/responsive-list`)](./specs/categories/responsive-list/specs/requirements.md) — histórica.
    - [Subcategorias em 2 níveis e consumo hierárquico (`categories/subcategories`)](./specs/categories/subcategories/specs/requirements.md)
  - **`design-system`**
    - [shadcn v4 Rhea, React 19 e AI tooling (`design-system/shadcn-v4-rhea-react19-ai-tooling`)](./specs/design-system/shadcn-v4-rhea-react19-ai-tooling/specs/requirements.md)
  - **`documentation`**
    - [Documentação modular, `AGENTS.md` por módulo e skills do frontend (`documentation/modular-documentation-and-agents`)](./specs/documentation/modular-documentation-and-agents/specs/requirements.md)
    - [Padrão documental de features da plataforma (`documentation/platform-feature-documentation`)](./specs/documentation/platform-feature-documentation/specs/requirements.md)
  - **`fiscal-notes`**
    - [Leitor de NFC-e (SEFAZ multi-UF) e lista de compras (`fiscal-notes/nfce-ce-reader`)](./specs/fiscal-notes/nfce-ce-reader/specs/requirements.md)
  - **`notifications`**
    - [Central de Notificações, novidades e popup de release (`notifications/changelog-and-notifications`)](./specs/notifications/changelog-and-notifications/specs/requirements.md)
  - **`shared`**
    - [Modo de privacidade de valores monetários (`shared/money-privacy-mode`)](./specs/shared/money-privacy-mode/specs/requirements.md)
    - [Tratamento de indisponibilidade 503 (`shared/service-unavailable-handling`)](./specs/shared/service-unavailable-handling/specs/requirements.md)
  - **`transactions`**
    - [Teto de R$ 1 bilhão e códigos 422 de limite de valores (`transactions/amount-limits`)](./specs/transactions/amount-limits/specs/requirements.md)
    - [Reajuste de saldo (`transactions/balance-adjustment`)](./specs/transactions/balance-adjustment/specs/requirements.md)
    - [Tela de transações (`transactions/screen`)](./specs/transactions/screen/specs/requirements.md) — histórica.
    - [Galeria de anexos de transações (`transactions/transaction-attachments`)](./specs/transactions/transaction-attachments/specs/requirements.md)
    - [Transferências entre contas (`transactions/transfer`)](./specs/transactions/transfer/specs/requirements.md)

## Convenções de Metadados (`status` e `type`)

Todos os documentos vivos em `docs/` iniciam com frontmatter YAML canônico conforme `.agents/skills/modular-documentation/references/frontmatter-spec.md`:

| `status` | Significado |
| --- | --- |
| `draft` | Proposta ou rascunho ainda não consolidado no código implementado |
| `current` | Fonte ativa e canônica confirmada pelo código e contratos backend vigentes |
| `historical` | Registro útil preservado como contexto; não normativo para novas entregas |
| `deprecated` | Conteúdo substituído; não deve orientar novas mudanças |

Em specs (`docs/specs/**`), `approved` também é válido para contratos revisados antes/durante a implementação.

| `type` | Finalidade |
| --- | --- |
| `index` | Índice global (`docs/README.md`) ou de módulo (`docs/<modulo>/README.md`) |
| `concept` | Conceito de domínio/UI, modelo mental, estados e ownership |
| `flow` | Fluxo ponta a ponta, rotas, estados de tela e tabela de consumo backend |
| `decision` | Decisão arquitetural/UX atômica (`Problema`, `Decisão`, `Consequência`) |
| `component` | Composição por Atomic Design, dono de estado e fronteiras de dependência |
| `reference` | Matriz consolidada de rotas, endpoints, query keys, erros e gaps |

## Como Manter Esta Documentação

- Atualize a documentação viva em `docs/<modulo>/` e o `AGENTS.md` local na mesma entrega sempre que mudar fluxos, contratos, decisões ou componentes-chave.
- Use links relativos apenas dentro de `web/`. Para referenciar contratos do backend, cite o caminho `../api/docs/<caminho>` (relativo a `web/`) em texto, sem link Markdown.
- Marque decisões substituídas com `decision-status: superseded` e link reverso `superseded-by`.
