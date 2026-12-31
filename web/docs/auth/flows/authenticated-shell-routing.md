---
area: auth
type: flow
status: current
last_reviewed: 2026-12-31
related:
  - ../README.md
  - ../decisions/bootstrap-and-status-guards.md
  - ../components/shell-and-settings.md
---

# Bootstrap, guards e navegação

1. Ao montar, a aplicação tenta `GET /users/me` com cookies.
2. Sucesso preenche store/cache. Sem resposta, `429` ou `5xx`
   (`isPlatformServiceUnavailableError`) renderiza `ServiceUnavailableScreen` no
   lugar das rotas, sem tocar na sessão, com tentativa manual (respeita
   `Retry-After`). Qualquer outra falha limpa a autenticação (`clearAuth()`).
   Enquanto o boot não termina, os guards não renderizam nada.
3. Rotas públicas: `/sign-in` e `/sign-up` (`PublicRoute`, que leva quem já tem
   sessão ao destino pós-login), `/login` (redireciona a `/sign-in`),
   `/verification-email`, `/auth/callback` e `/auth/link` (sem guard).
4. `PrivateRoute` envia sessão ausente a `/sign-in`, guardando a página pedida em
   `location.state.from`, e usuário `PENDING_EMAIL_VERIFICATION` a
   `/email-verification-pending` (única rota privada que o aceita). `/` e rotas
   desconhecidas passam por `IndexRoute`: `/dashboard`, verificação pendente ou
   `/sign-in`.
5. Rotas privadas: `/dashboard`, `/budgets`, `/accounts`, `/categories`,
   `/transactions`, `/fiscal-notes`, `/notifications` e `/settings`, todas dentro
   de `AuthAppShell`. `/settings` compõe `SettingsLayout`: o índice
   (`SettingsOverviewPage`) é o menu mobile e, a partir de 1024 px, redireciona
   para `/settings/account`; as seções são `account` (`SettingsAccountPage`),
   `security` (`SettingsSecurityPage`), `preferences` (`SettingsPreferencesPage`)
   e `notifications` (`SettingsNotificationsPage`, apenas
   `SettingsPlaceholder`, sem funcionalidade).
6. Em `/settings/preferences`, o usuário configura a privacidade de valores
   monetários deste dispositivo (`isHidden` e `privacyLevel`: `'all'` ou
   `'balances'`) via `useMoneyPrivacy`, persistida exclusivamente em
   `localStorage` (`danfy:money-privacy`) e sincronizada entre abas sem chamadas
   ao backend; `SettingsOverviewPage` resume esse estado dinamicamente no mobile
   (`'Padrão'`, `'Saldos ocultos'` ou `'Valores ocultos'`).

Desktop usa sidebar colapsável (estado em `localStorage`, chave
`auth:sidebar-collapsed`; recolhida ao entrar em `/settings`) com navegação
(`Painel`, `Orçamentos`, `Contas`, `Categorias`, `Transações`, `Notas fiscais`),
popover de notificações e menu de perfil
contendo alternância rápida de privacidade monetária (`"Ocultar valores"` /
`"Mostrar valores"`), configurações e logout; mobile usa navegação inferior
(`Principal`, `Transações`, `MobileQuickActions`, `Orçamentos`, `Mais`) com
alternância rápida de privacidade no sheet `"Mais"`. `DashboardPage` também
expõe `MoneyPrivacyToggle` no cabeçalho desktop e ao lado esquerdo do saldo no
`MobileSummaryCard`. Logout permanece acessível no menu de perfil (desktop) e no
sheet `"Mais"` (mobile). Loading de perfil não inventa nome/provider e usa
fallback seguro.

## Backend consumido

| Operação | Autenticação | Contrato relevante | Efeito/cache | Erros e recuperação | Fonte |
| --- | --- | --- | --- | --- | --- |
| `GET /users/me` | cookie | perfil, status, providers | bootstrap e identidade do shell | 401: sign-in; pending: verificação | `../api/docs/integrations/auth/get-me.md` |
| `POST /auth/logout` | cookies | encerra sessão atual | limpa store/cache e abas; navega a `/sign-in` | limpeza local mesmo em falha | `../api/docs/integrations/auth/logout.md` |
| `POST /users/me/changelog-seen` | cookie | sem body; `lastChangelogSeenAt` | atualiza `['user']` e store, só para conta `ACTIVE` | toast de erro ao dispensar o modal de novidades | `../api/docs/integrations/users/mark-changelog-seen.md` |

> **Nota sobre `/settings/preferences`:** a preferência de privacidade de valores monetários é estritamente local ao dispositivo (`localStorage` via `src/shared/stores/moneyPrivacy.store.ts`) e não dispara requisições HTTP ao backend.
