---
area: auth
type: component
status: current
last_reviewed: 2026-12-31
related:
  - ../README.md
  - ../flows/sign-in.md
  - ../decisions/session-by-http-only-cookie.md
  - ../decisions/sign-in-notice-and-security-session-end.md
  - ../decisions/profile-and-google-start-guards.md
---

# Componentes do sign-in

## Próprios

- `SignInForm` (organism): dono do RHF, field errors (`400 VALIDATION_ERROR` em `email`/`password`), mutation e do consumo único do `SignInNotice` pendente (`useSignInNoticeStore.consumeNotice`); envia só `{ email, password }`. Não navega: ao entrar o usuário no store, o `PublicRoute` (`src/app/routes/index.tsx`) desmonta o formulário e conclui o login.
- `LoginPage` (template): escolhe o modo sign-in/sign-up (`/sign-in`, `/sign-up`) e compõe o card.

## Reutilizados

- `FormField` (molecule): label, erro, prefixo e toggle acessível de senha.
- `SocialButton` e `Divider`: alternativa Google e separação visual. `SocialButton` ("Continuar com Google") fica `disabled` após o clique e reabilita em `pageshow` com `persisted === true` (bfcache), porque o `state` do OAuth é ligado ao navegador ([DEC-AUTH-016](../decisions/profile-and-google-start-guards.md)).
- `SignInNoticeAlert` (molecule): aviso inline (`ui/alert`, `state-warning`, botão "Fechar aviso") com título e descrição de `SIGN_IN_NOTICE_COPY`.
- `Button`, `ApiErrorAlert`, `Toaster` e `BrandLogo`: shared/UI.

## Dados e limites

`signInSchema` mantém política deliberadamente simples. `useSignIn` possui os
side effects de API/store (`POST /auth/sign-in`, `GET /users/me`, `setAuth` e
toast); apresentação não acessa Axios diretamente. O destino pós-login depende
de `resolvePostAuthRoute` (usada pelo `PublicRoute`) e do contrato de sessão
compartilhado com OAuth, verificação de email e authenticated shell.
