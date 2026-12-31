---
area: auth
type: component
status: current
last_reviewed: 2026-12-31
related:
  - ../README.md
  - ../flows/sign-up.md
  - ../decisions/local-password-confirmation.md
  - ../decisions/profile-and-google-start-guards.md
---

# Componentes do sign-up

## Próprios

- `SignUpForm` (organism): RHF, validação, mutation e field errors; não navega, pois o `PublicRoute` conclui o fluxo quando a sessão entra no store.
- `PasswordStrength` (molecule): mostra somente o requisito real de 6–50.
- `signUpSchema` (`utils/validation.ts`): `userName` 3–50 com `[a-zA-Z0-9_-]`, `lastName` opcional (2–255) e `firstName` opcional pelo schema compartilhado (`trim`, 2–50 e regex do backend) também usado por `updateProfileSchema`.

## Reutilizados dentro de `auth` e shared

- `FormField` (molecule de `auth`): toggle independente e acessível para senha/confirmação.
- `passwordSchema`: também usado por vínculo EMAIL e change-password.
- `buildSignUpDto`: fronteira explícita entre form values e API.
- `LoginPage`, `SocialButton`, atoms e `Toaster` são reutilizados pelo conjunto
  authentication; `ApiErrorAlert` é shared. `SocialButton` ("Continuar com Google")
  desabilita após o clique e reabilita em `pageshow` com `persisted` (bfcache),
  porque o backend amarra o `state` do OAuth ao navegador
  ([DEC-AUTH-016](../decisions/profile-and-google-start-guards.md)).

`SignUpForm` não conhece cookies nem token. `useSignUp` concentra API/store
(`POST /auth/sign-up`, `GET /users/me`, `setAuth`); o `PublicRoute` usa
`resolvePostAuthRoute` para levar a conta nova, em `PENDING_EMAIL_VERIFICATION`,
à verificação de email.
