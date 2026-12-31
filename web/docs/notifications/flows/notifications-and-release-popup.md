---
area: notifications
type: flow
status: current
last_reviewed: 2026-12-31
related:
  - ../README.md
  - ../concepts/changelog-and-read-state.md
  - ../components/notifications-ui.md
  - ../../architecture/api-error-handling.md
---

# Fluxos — Central de Notificações e Popup de Release

## 1. Popup Automático ("O que há de novo")

1. Ao renderizar `AuthAppShell`, `getChangelogNotificationState` calcula `unreadCount`, `cutoffMs` e `pendingModalRelease`.
2. `useWhatsNewModalController` libera a abertura de `WhatsNewModal` somente quando:
   - `user.status === 'ACTIVE'`;
   - existe `pendingModalRelease` (`announcementMode === 'modal'` e `publishedAt > cutoffMs`);
   - a rota atual não inicia com `/notifications`;
   - não há registro de dispensa em `sessionStorage` (`notifications:modal-dismissed:<userId>:<releaseId>`).
3. No fechamento (botão *"Entendi"*, `X`, `Escape`, CTA do destaque ou *"Ver todas as notificações"*):
   - a dispensa é gravada em sessão imediatamente (`dismissCurrentRelease`) para evitar loops; o CTA do destaque e *"Ver todas"* também navegam (`goTo`) depois de dispensar;
   - se o usuário é `ACTIVE` e `unreadCount > 0`, `useMarkChangelogSeen()` dispara `POST /users/me/changelog-seen` sem body;
   - em erro, `showApiErrorToast(error, 'user.changelog.seen')` exibe feedback breve sem reabrir o modal.
4. No popup, a navegação entre destaques usa *"Próximo"* / `<`; no último destaque o botão primário vira *"Entendi"* e fecha o popup. Em viewport mobile (`useIsMobile`) o conteúdo é um `Drawer`; no desktop, um `Dialog`.

## 2. Popover de Resumo na Sidebar Desktop

1. O botão **Notificações** em `AuthAppShell` exibe contador de não lidas (ou dot quando recolhida) e abre `NotificationsBellPopover`.
2. Abrir o Popover **não** marca automaticamente como lido.
3. O Popover lista as 4 releases mais recentes do catálogo (`NOTIFICATIONS_POPOVER_SUMMARY_LIMIT`), lidas ou não, com selo `Novo` nas não lidas.
4. O usuário pode:
   - clicar em **"Marcar tudo como lido"** (visível só com não lidas e usuário `ACTIVE`; dispara `POST /users/me/changelog-seen` e exibe `ApiErrorAlert` inline com retry em caso de falha). Sem não lidas, o cabeçalho mostra *"Tudo em dia"*;
   - clicar em um item do resumo para navegar até `/notifications?release=<id>`;
   - clicar em **"Ver todas as notificações"** para abrir `/notifications`.

## 3. Página `/notifications` e Navegação Mobile

1. No mobile, `MobileBottomNavigation` exibe um ponto indicador no botão **Mais** quando `unreadCount > 0` e lista **Notificações** (com contador) no `Sheet` **Mais**, logo abaixo de **Contas**. Não há Popover no mobile: o item navega direto para `/notifications`.
2. Ao acessar `/notifications` (`NotificationsRoutePage` → `NotificationsPage`):
   - `initialCutoffMs` é congelado em estado local para manter o selo visual `"Novo"` nos cards recém-chegados durante toda a visita;
   - se `user.status === 'ACTIVE'` e `unreadCount > 0`, `POST /users/me/changelog-seen` é disparado automaticamente uma vez por visita (`hasAutoMarkedRef`; uma falha não repete a chamada sozinha);
   - o botão manual **"Marcar tudo como lido"** permanece visível enquanto houver não lidas ou erro de sincronização (funcionando também como retry ao lado do `ApiErrorAlert`);
   - filtros por categoria (`tag`) e busca (`q`) sincronizam na query string (com `replace`), e `?release=<id>` destaca e rola até o card correspondente; trocar filtro ou busca remove `release` da URL;
   - sem resultado para os filtros, a página exibe o estado vazio *"Nenhuma notificação encontrada"* com *"Limpar filtros"*.

## Consumo de API Backend

| Operação | Endpoint | Origem | Efeito em Cache / Estado |
| --- | --- | --- | --- |
| Leitura do perfil | `GET /users/me` | `useUser` (`auth`) | Hidrata `lastChangelogSeenAt`, `createdAt` e `status`. |
| Confirmação de leitura | `POST /users/me/changelog-seen` (sem body) | `useMarkChangelogSeen` (`auth`) | Valida `{ object: "user.changelog_seen", lastChangelogSeenAt }` (resposta fora desse formato vira erro) e atualiza monotonicamente `AUTH_QUERY_KEYS.user` e `useAuthStore`. Sem retry automático (`retry: false`); o retry é manual pelo `ApiErrorAlert`/botão. |
