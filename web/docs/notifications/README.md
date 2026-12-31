---
area: notifications
type: index
status: current
last_reviewed: 2026-12-31
related:
  - ../README.md
  - ../architecture/module-boundaries.md
  - ../architecture/api-error-handling.md
  - ../auth/README.md
  - ./concepts/changelog-and-read-state.md
  - ./flows/notifications-and-release-popup.md
  - ./components/notifications-ui.md
  - ./reference/catalog-and-media.md
  - ./decisions/notifications-module-and-hybrid-read-model.md
---

# Módulo `notifications` — Documentação Viva

O módulo `notifications` (`src/features/notifications/`) implementa a **Central de Notificações e Novidades** do Danfy Finance:

- catálogo estático tipado de releases (`CHANGELOG_RELEASES`, de `v0.1.0` a `v0.4.0`): as releases `v0.4.0` (Orçamentos, Subcategorias, Modo privacidade e Melhorias do dia a dia) e `v0.3.0` (Leitor de NFC-e, Central de Notificações e Contas padronizadas) têm destaques ricos com carrosséis ilustrados; `v0.2.0` e `v0.1.0` são histórico em lista compacta;
- página dedicada `/notifications` com filtros/busca na URL e deep link por release;
- Popover de resumo rápido na sidebar desktop (`NotificationsBellPopover`) e entrada com indicador no menu mobile `Mais`;
- popup automático responsivo (`WhatsNewModal`) disparado seletivamente para a release relevante mais recente ainda não lida (`announcementMode: 'modal'`).

## Mapa de Leitura

- [Conceitos — Changelog e Estado de Leitura](./concepts/changelog-and-read-state.md) — Fórmula de corte `max(lastChangelogSeenAt, createdAt)`, `announcementMode` e integridade do catálogo.
- [Fluxos — Notificações e Popup de Release](./flows/notifications-and-release-popup.md) — Jornada ponta a ponta, gatilhos híbridos de `POST /users/me/changelog-seen` e recuperação de erros.
- [Componentes — Arquitetura UI (Atomic Design)](./components/notifications-ui.md) — Hierarquia de componentes, donos de estado, carrossel de ilustrações e acessibilidade.
- [Referência — Catálogo, URL e Mídia](./reference/catalog-and-media.md) — Contratos públicos (`index.ts`), query params, erros tratados, tipos de mídia e arquitetura das ilustrações.
- [Decisão — Módulo Acíclico e Leitura Híbrida](./decisions/notifications-module-and-hybrid-read-model.md) — ADR de fronteira, navegação, leitura e mídia.

## Contratos Backend Relacionados

- `../api/docs/integrations/auth/get-me.md` (`lastChangelogSeenAt`, `createdAt`, `status`)
- `../api/docs/integrations/users/mark-changelog-seen.md` (`POST /users/me/changelog-seen`)
- `../api/docs/specs/users/changelog-seen/specs/decisions.md`

## Gaps Conhecidos

- O módulo cobre apenas novidades de release: não há alertas dinâmicos da conta (vencimentos, transações pendentes, eventos de segurança), porque não existem endpoints backend para eles. `/settings/notifications` é outra tela, reservada às preferências de envio.
- Nenhum slide do catálogo usa `src` (imagem estática) nem `media.type` `video`/`gif`: todos os destaques ricos usam carrosséis com as cenas nativas Danfy Dark renderizadas por `ChangelogIllustrationFallback`. `public/changelog/` contém apenas o `README.md`.
- A release mais recente do catálogo é a `0.4.0`.
