---
area: auth
type: component
status: current
last_reviewed: 2026-12-31
related:
  - ../README.md
  - ../flows/link-providers.md
  - ../decisions/provider-derived-capability.md
  - ../decisions/sign-in-notice-and-security-session-end.md
  - ../decisions/profile-and-google-start-guards.md
---

# Controles de providers

- `SecuritySettings` (organism) consulta usuário, apresenta estado de cada
  provider e compõe a próxima ação. Para `PENDING_EMAIL_VERIFICATION`
  não renderiza vincular Google, vincular e-mail/senha nem alterar senha (nem
  monta `ChangePasswordDialog`, único consumidor de
  `GET /auth/password/change/status`) e mostra `Alert` "Confirmação de e-mail
  pendente" com a ação **Verificar e-mail** (`Button asChild` + `Link` para
  `AUTH_ROUTES.emailVerificationPending`); sessões ativas permanecem. O botão
  "Vincular Google" fica `disabled` após o clique e reabilita em `pageshow` com
  `persisted === true` (bfcache), pois o backend amarra o `state` do OAuth ao
  navegador e uma segunda largada invalidaria a primeira
  ([DEC-AUTH-016](../decisions/profile-and-google-start-guards.md)). O clique
  navega a própria janela para `GET /auth/providers/link/google`
  (`window.location.assign`); o componente não abre popup, mas continua ouvindo
  `message` de mesma origem (`AUTH_WINDOW_MESSAGES`) para invalidar
  `AUTH_QUERY_KEYS.user` ou mostrar o erro. Também compõe a lista de sessões
  ativas (ver [session-controls](./session-controls.md)).
- `LinkEmailProviderForm` (organism) possui RHF/Zod e `useLinkEmail`.
- `LinkProviderCallbackPage` (template de rota) interpreta o callback
  (`?success=google` ou `?error=`). Com janela de origem (`window.opener`),
  comunica o resultado por `postMessage` e fecha a janela. Sem janela de origem
  (o caso do vínculo iniciado por `SecuritySettings`), mostra toast de sucesso ou
  de erro e navega com `replace` para `AUTH_ROUTES.settingsSecurity`; sem
  parâmetros, apenas navega. `google_oauth_failed` entra em
  `GOOGLE_LINK_ERROR_MESSAGES` e em `LinkProviderCallbackParams`.
- `GoogleLogo`, `FormField`, `Button`, `ApiErrorAlert` e cards são reutilizados.
- `AUTH_WINDOW_MESSAGES` e `GOOGLE_LINK_ERROR_MESSAGES` evitam strings mágicas.

O componente de provider não implementa change-password; ele apenas decide se
compõe o organismo dessa feature. Senha de vínculo nunca sai do formulário/DTO.
