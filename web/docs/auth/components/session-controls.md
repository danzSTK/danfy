---
area: auth
type: component
status: current
last_reviewed: 2026-12-31
related:
  - ../README.md
  - ../flows/session-lifecycle.md
  - ../decisions/cookie-lifecycle-and-local-sync.md
---

# Componentes e estado de sessão

- `api` (Axios compartilhado em auth) possui `withCredentials`, o interceptor de
  `401` e o reenvio das requisições; o refresh em si é delegado a
  `createSessionRefreshCoordinator` (`api/sessionRefreshCoordinator.ts`), que
  serializa `POST /auth/refresh` entre abas por Web Locks e avisa as demais pelo
  `BroadcastChannel` (`authTabChannel`, `utils/authTabSync.ts`).
- `useAuthStore` possui usuário, estado autenticado (persistido em
  `sessionStorage`, chave `auth-storage`) e o evento cross-tab: `logout()`
  publica `session-ended` quando a aba estava autenticada e o receptor recarrega
  em `/sign-in`.
- `useLogout` (`POST /auth/logout`, com limpeza local, `queryClient.clear()` e
  navegação em `onSettled`), `useSessions` (`GET /auth/sessions`) e
  `useRevokeSession` (`DELETE /auth/sessions/:jti`, invalida
  `AUTH_QUERY_KEYS.sessions`) concentram side effects/cache.
- `SecuritySettings` compõe listagem e recuperação; `SessionCard` representa uma
  sessão e sua ação: no mobile é um botão que abre um `Sheet` inferior com os
  detalhes, e a partir de `lg` mostra o cartão completo (IP mascarado, ação de
  encerrar apenas em sessões que não são a atual).
- `ApiErrorAlert` atende falha bloqueante da lista; toast atende revogação curta.

O `jti` é identificador de ação da sessão, nunca credencial. Estado de sidebar
em localStorage é UI do shell e não faz parte do estado autenticado.
