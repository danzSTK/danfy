---
area: auth
type: component
status: current
last_reviewed: 2026-12-31
related:
  - ../README.md
  - ../flows/change-password.md
  - ../decisions/email-provider-gate.md
  - ../decisions/operational-status-gate.md
  - ../decisions/absolute-retry-deadline.md
  - ../decisions/terminal-success.md
---

# Componentes de alteração de senha

## Próprios

- `ChangePasswordDialog` (organism): RHF, open state, mutation, erros de campo,
  disponibilidade antecipada, deadline, limpeza de segredos e conclusão
  terminal. O organismo mantém o trigger fail-closed e agenda a reconsulta do
  status sem habilitação otimista: o trigger só habilita com `status: true`
  confirmado, sem consulta em andamento, sem erro e sem prazo local ativo.
  Com `status: false` e prazo conhecido, mostra a data e a hora de retorno;
  sem prazo, oferece "Verificar disponibilidade".
- `parseChangePasswordResponse` (`utils/changePassword.ts`): valida a resposta
  discriminada (`auth.password_change` / `CHANGED`); resposta fora do contrato
  vira erro da mutation.
- `parsePasswordChangeStatusResponse` (`utils/passwordChangeStatus.ts`): valida
  objeto e status boolean do `GET`.
- `buildPasswordChangeAvailability` (`utils/passwordChangeStatus.ts`): valida
  `Retry-After` e calcula `retryAtMs`; header inválido mantém indisponibilidade
  sem prazo inventado.
- `buildChangePasswordDto` (`utils/formDtos.ts`): remove confirmação do
  contrato HTTP.

## Reutilizados

- `SecuritySettings` decide a capacidade a partir de providers.
- `FormField` (molecule de `auth`) oferece toggle acessível; `passwordSchema`
  centraliza 6–50.
- Dialog Radix/Shadcn, `Button` e `ApiErrorAlert` compõem a UI.
- `usePasswordChangeStatus`, `useChangePassword`, `useAuthStore`, QueryClient,
  Router e parser shared de erros/retry possuem os side effects externos.

O status e o deadline do `GET` pertencem ao TanStack Query
(`AUTH_QUERY_KEYS.passwordChangeStatus`, `staleTime: 0`, sem retry,
refetch ao montar e ao focar a janela) e ao organismo; o deadline recebido do
`POST` permanece local até nova verificação. `useChangePassword` não tem retry.
Erro de e-mail não verificado leva a `AUTH_ROUTES.emailVerificationPending`;
`PASSWORD_CHANGE_EMAIL_PROVIDER_REQUIRED` invalida `AUTH_QUERY_KEYS.user`; sucesso
e erros terminais de sessão (`401`, token inválido, usuário inexistente)
encerram a sessão local e levam a `/sign-in`. O estado de
cada toggle pertence ao `FormField`; senhas permanecem apenas na memória do
formulário. Lower Atomic Design levels não importam o dialog.
