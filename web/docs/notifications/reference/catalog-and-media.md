---
area: notifications
type: reference
status: current
last_reviewed: 2026-12-31
related:
  - ../README.md
  - ../concepts/changelog-and-read-state.md
  - ../../architecture/api-error-handling.md
---

# Referência — Catálogo, URL, Erros e Mídia (`notifications`)

## Rota e Query Params

- **Rota:** `/notifications` (`AUTH_ROUTES.notifications` e `NOTIFICATIONS_ROUTE`)
- **Título do documento:** `Danfy | Notificações` (`DOCUMENT_TITLE_ROUTES` em `src/app/routes/index.tsx`)
- **Parâmetros de URL** (`src/features/notifications/utils/notificationsUrl.utils.ts`):
  - `tag`: `'new' | 'improvement' | 'fix' | 'security'` (omitido quando `'all'`)
  - `q`: texto de busca normalizado (omitido quando vazio)
  - `release`: `id` da release para foco e scroll suave (ex.: `/notifications?release=v0-4-0`)
- **Filtro (`filterChangelogReleases`):** `tag` mantém só os destaques com aquela tag e descarta releases sem destaque restante; `q` casa (sem diferenciar maiúsculas) com `version`, `headline` ou `summary` da release (que mantém os destaques da tag) ou com `title`, `description` e `bullets` de cada destaque.
- **Constantes (`notifications.constants.ts`):** o Popover resume as `4` releases mais recentes (`NOTIFICATIONS_POPOVER_SUMMARY_LIMIT`) e o contador de não lidas aparece como `9+` acima de `9` (`NOTIFICATIONS_MAX_BADGE_COUNT`, `formatUnreadBadgeCount`).

## API Pública (`src/features/notifications/index.ts`)

- Componentes: `NotificationsPage`, `NotificationsBellPopover`, `WhatsNewModal`, `UnreadIndicator`
- Hook: `useWhatsNewModalController`
- Dados e constantes: `CHANGELOG_RELEASES`, `NOTIFICATIONS_ROUTE`
- Utilitários: `getChangelogNotificationState`, `formatUnreadBadgeCount`
- Tipos: `ChangelogRelease`, `ChangelogHighlight`, `ChangelogMedia`, `ChangelogMediaSlide`, `ChangelogTag`, `ChangelogCategoryFilter`, `ChangelogAnnouncementMode`, `ChangelogUserSnapshot`, `ChangelogNotificationState`

## Erros Tratados (`src/shared/errors/`)

Contexto registrado em `ApiErrorContext` / `resolveApiError.ts`: `'user.changelog.seen'`.

| HTTP | `code` | Comportamento |
| ---: | --- | --- |
| `401` | `UNAUTHORIZED` | Fila de refresh / encerramento de sessão via interceptor `auth.api.ts`; quando a sessão não se recupera, a cópia exibida é `"Sua sessão terminou"` (`recovery: 'sign-in'`). |
| `403` | `EMAIL_VERIFICATION_REQUIRED` | Guard preventivo (`status === 'ACTIVE'` antes de qualquer `POST`); se o `403` ocorrer, o interceptor emite `AUTH_WINDOW_MESSAGES.emailVerificationRequired` e `AppRoutes` refaz `GET /users/me` e redireciona para `/email-verification-pending` se o usuário estiver pendente. |
| `404` | `USER_NOT_FOUND` | Sem cópia própria: cai no fallback de status `404` (`"Conteúdo não encontrado"`, `recovery: 'retry'`). |
| `503` | — | `"Serviço temporariamente indisponível"` (`recovery: 'retry'`). |
| Demais `5xx` | — | `"Serviço indisponível no momento"` (`recovery: 'retry'`). |
| Rede | — | `"Sem conexão com o serviço"` (`recovery: 'retry'`). |
| Outros (inclui resposta `200` fora do formato esperado) | — | Fallback do contexto: `"Não foi possível sincronizar suas notificações"` (`recovery: 'retry'`). |

A cópia resolvida aparece em `ApiErrorAlert` (página e Popover) ou em `showApiErrorToast`, chamado por `AuthAppShell` no fechamento do popup.

## Mídia e Carrossel de Fluxos (`ChangelogMediaPreview`)

Os destaques das releases ricas usam `media.type: 'carousel'`; cada slide declara um `illustration` (`ChangelogMediaPreviewKind`) renderizado nativamente no tema Danfy Dark.

**`v0.4.0`:**
- **Orçamentos:** `budgets-safe-to-spend` → `budgets-pacing` → `budgets-subcategory-limits` → `budgets-planning`
- **Subcategorias:** `categories-subcategories-tree` → `categories-hierarchy-search` → `categories-transactions-filter`
- **Modo privacidade:** `money-privacy-toggle` → `money-privacy-levels`
- **Melhorias do dia a dia:** `everyday-daily-total` → `everyday-mobile-navigation`

**`v0.3.0`:**
- **Leitor de NFC-e:** `fiscal-notes-capture` → `fiscal-notes-review` → `fiscal-notes-shopping-list`
- **Central de Notificações:** `notifications-bell-popover` → `notifications-timeline` → `notifications-sync`
- **Contas padronizadas:** `account-templates-catalog` → `account-templates-overview` → `account-templates-tables`

As releases `v0.2.0` e `v0.1.0` não têm mídia.

Cada slide também aceita `src` opcional para imagens estáticas (`.webp`/`.png`) colocadas em `public/changelog/<versao>/` e servidas em `/changelog/<versao>/<arquivo>`, caindo automaticamente para a ilustração Danfy Dark em caso de ausência ou erro de carregamento. Nenhum slide do catálogo usa `src` hoje.

### Mídia avulsa (`media.type` `video`, `gif`, `image`)

Suportada por `ChangelogMediaPreview`, mas sem uso no catálogo atual:

- `video`: `media.src` (e `fallbackSrc`, por exemplo `.webm` e `.mp4`), `poster` opcional, loop mudo com `playsInline`. Só toca quando visível (`IntersectionObserver`, limiar `0.25`) e, com `prefers-reduced-motion: reduce`, não inicia sozinho; o botão Play/Pause permite controle manual.
- `gif` e `image`: renderizados como `<img>` com `loading="lazy"`.
- Proporção `16/9` (padrão) ou `4/3` (`aspectRatio`). Sem `src`, ou se o arquivo falhar, o componente mostra `ChangelogIllustrationFallback` com `fallbackIllustration`.

## Arquitetura das Ilustrações

- **Tipos (`types/notifications.types.ts`):** um union por grupo (`FiscalNotesIllustrationKind`, `NotificationsIllustrationKind`, `AccountsIllustrationKind`, `BudgetsIllustrationKind`, `CategoriesIllustrationKind`, `MoneyPrivacyIllustrationKind`, `EverydayIllustrationKind`); `ChangelogMediaPreviewKind` é a união deles.
- **Palco (`atoms/ChangelogStageCanvas.tsx`):** moldura com brilhos, altura mínima e `role="img"` + `aria-label` (o `alt` do slide); o conteúdo interno fica `aria-hidden` e é um `@container`. No popup é renderizado em versão compacta.
- **Responsividade por contêiner:** as cenas reagem à largura do palco, não do viewport — layout compacto abaixo de 512 px (celular e grade de 2 colunas de `/notifications`, ~388 px) e layout rico com a variante `@lg:` (≥ 512 px, popup desktop). Nunca use `sm:`/`md:` dentro das cenas.
- **Cenas (`atoms/<Grupo>ChangelogScene.tsx`):** um átomo por grupo, recebendo `kind: <Grupo>IllustrationKind` e devolvendo apenas a cena interna (sem palco). Reproduzem em miniatura rótulos, hierarquia, ícones e cores semânticas das telas reais, usando só tokens semânticos.
- **Despachante (`molecules/ChangelogIllustrationFallback.tsx`):** `switch` sobre o `kind`, que escolhe a cena do grupo e a envolve no `ChangelogStageCanvas`. Com `kind` indefinido, mostra um ícone genérico com o `alt`.
- **Valores fictícios:** os números das cenas são demonstrações estáticas (persona fictícia, ex.: `R$ 2.420,00`) e intencionalmente **não** passam por `MoneyValue` nem pelo modo privacidade.

### Como adicionar um novo grupo

1. Declare `<Grupo>IllustrationKind` em `notifications.types.ts` e inclua-o em `ChangelogMediaPreviewKind`.
2. Crie `atoms/<Grupo>ChangelogScene.tsx` com um ramo por `kind` (export nomeado, sem palco, ícones com `aria-hidden`, layout rico só via `@lg:`, sem overflow entre 300 px e 512 px de contêiner).
3. Adicione os `case` correspondentes em `molecules/ChangelogIllustrationFallback.tsx`.
4. Referencie os `kind` nos slides do catálogo, com `alt` descritivo por etapa.
