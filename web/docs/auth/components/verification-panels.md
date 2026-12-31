---
area: auth
type: component
status: current
last_reviewed: 2026-12-31
related:
  - ../README.md
  - ../flows/email-verification.md
  - ../decisions/pending-session-capability.md
  - ../decisions/resend-status-polling.md
---

# Componentes de verificação

- `EmailVerificationPage` (page, rota pública `/verification-email`): token da URL, mutation de confirmação (`POST /auth/email-verification/confirm`, que invalida `AUTH_QUERY_KEYS.user`), sincronização de perfil e continuação. Com sessão ativa, relê `GET /users/me` e continua por `resolvePostAuthRoute`; sem sessão (ou se a releitura falhar), continua em `/sign-in`.
- `PendingEmailVerificationPage` (page, rota `/email-verification-pending`, a única `PrivateRoute` que admite `PENDING_EMAIL_VERIFICATION`): gate por status (usuário que não está pendente vai a `/dashboard`), polling a cada 5 s de `GET /auth/email-verification/resend/status`, contagem regressiva por `Retry-After`, mutation de reenvio (`POST /auth/email-verification/resend`) e logout. `ALREADY_VERIFIED` (no status ou na resposta do reenvio) relê o usuário e segue por `resolvePostAuthRoute`.
- `EmailVerificationConfirmPanel` e `PendingEmailVerificationPanel` (organisms): apresentação dos estados e ações.
- `PendingEmailVerificationPanel`: cabeçalho com logo e selo "Verificação pendente", título, card informativo único para `"Reenvio protegido"`, aviso "Novo email enfileirado" após o reenvio, e ações "Reenviar email" (desabilitada durante a contagem regressiva) e "Sair da conta".
- `resolvePostAuthRoute` concentra a decisão de rota por status.
- `ApiErrorAlert`, `Toaster` e atoms shared apresentam recuperação acessível.

Tokens de confirmação pública permanecem somente na URL recebida e no request de confirmação; a página remove o parâmetro após sucesso. O estado de cooldown deriva do `Retry-After` fornecido pelo backend, garantindo fidelidade entre montagens e acessos.

