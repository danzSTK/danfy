---
area: notifications
type: decision
status: current
decision-status: accepted
last_reviewed: 2026-12-31
related:
  - ../README.md
  - ../concepts/changelog-and-read-state.md
  - ../flows/notifications-and-release-popup.md
  - ../../architecture/module-boundaries.md
---

# Decisão — Módulo Acíclico `notifications`, Leitura Híbrida e Mídia Nativa

## Problema

Precisávamos lançar a experiência de novidades conectada ao novo cursor `users.last_changelog_seen_at` (PR #153 do backend) com:
1. uma aba/página `/notifications` preparada para crescer além de changelog sem colidir com `/settings/notifications`;
2. acesso rápido no desktop sem abandonar a tela atual e integração limpa na bottom bar mobile de 5 slots;
3. popup automático seletivo apenas para versões relevantes;
4. demonstrações leves e acessíveis no Danfy Dark, sem depender de gravações de tela nem aumentar o bundle com vídeos.

## Decisão

1. **Módulo isolado `src/features/notifications/`** sem dependências em outras features (`app -> auth -> notifications -> shared`), conectado via `NotificationsRoutePage` (`/notifications`) e `AuthAppShell`.
2. **Acesso híbrido:** `NotificationsBellPopover` na sidebar desktop (resumo + *"Marcar tudo como lido"* + *"Ver todas as notificações"*) e dot indicador no botão **Mais** + item **Notificações** no `Sheet` **Mais** mobile.
3. **Leitura híbrida:** abrir o Popover não zera automaticamente; abrir `/notifications` preserva `initialCutoffMs` para destacar `"Novo"` durante a visita, dispara marcação automática e mantém botão manual *"Marcar tudo como lido"* (inclusive para retry); fechar `WhatsNewModal` marca como lido e grava dispensa em `sessionStorage`.
4. **Controle seletivo de popup:** `announcementMode: 'modal' | 'feed'` em cada release do catálogo estático (releases relevantes como `'modal'`, hoje `v0.4.0` e `v0.3.0`; `v0.2.0` e `v0.1.0` como `'feed'`).
5. **Mídia nativa com fallback:** `ChangelogMediaPreview` renderiza carrosséis de ilustrações nativas Danfy Dark (`ChangelogIllustrationFallback`), que é também o fallback de qualquer imagem (`slides[].src`) ou vídeo que não exista ou falhe. Vídeo curto em loop (`.webm` + `.mp4` + `poster`) continua suportado, com `IntersectionObserver` e respeito a `prefers-reduced-motion: reduce`, mas o catálogo atual não o usa.

## Consequência

- Fronteira arquitetural limpa e testável: o módulo só recebe snapshot de usuário e callbacks, sem conhecer `auth` nem `app`.
- UX equilibrada entre leitura passiva no Popover, leitura confirmada na página/popup e tolerância a falhas de rede.
- Sem layout shift nas ilustrações (altura mínima fixa no palco) e, quando houver arquivos de mídia, eles ficam em `public/changelog/`, fora do bundle JS principal.
