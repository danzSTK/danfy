---
area: auth
type: index
status: current
related:
  - ../README.md
  - ../errors.md
  - ../../auth/README.md
---

# 🔐 Auth - Overview

Este módulo usa autenticação baseada em **cookies HttpOnly**.

Para regras internas, decisões arquiteturais e fluxos de domínio, veja [Auth architecture](../../auth/README.md).

## Fluxo padrão

1. `POST /auth/sign-in` ou `POST /auth/sign-up` cria sessão e define cookies.
2. Endpoints protegidos (`/users/me`, `/auth/sessions`, etc.) leem `accessToken` do cookie.
3. Em `401`, cliente chama `POST /auth/refresh` com cookies.
4. `POST /auth/logout` invalida sessão e limpa cookies.

## Cookies

| Cookie         | `Path`  | Duração                                |
| -------------- | ------- | -------------------------------------- |
| `accessToken`  | `/`     | `JWT_ACCESS_EXPIRES_IN` (padrão `15m`) |
| `refreshToken` | `/auth` | `JWT_REFRESH_EXPIRES_IN` (padrão `7d`) |

Ambos são `HttpOnly` e `SameSite=Lax`; `Secure` apenas em produção. Como o `refreshToken` só
é enviado para `/auth/*`, as demais rotas nunca o recebem. O JWT dos dois é opaco para o cliente.

## Regras importantes

- Não enviar `Authorization: Bearer`.
- Não salvar access token em storage do browser.
- Sempre usar `credentials: 'include'` / `withCredentials: true`.
- Senhas locais usam simultaneamente 6 a 50 caracteres e no máximo 72 bytes
  UTF-8. Veja o [contrato de senhas](./passwords.md).
- Métodos mutáveis (`POST`, `PUT`, `PATCH`, `DELETE`) com `Origin` ou `Referer` fora de
  `CSRF_ALLOWED_ORIGINS` recebem `403 FORBIDDEN`. Chamadas sem `Origin` e sem `Referer` passam.
- O `401` de rota protegida também **limpa os cookies** (`Set-Cookie` expirando
  `accessToken` e `refreshToken`) quando o access token é malformado, tem assinatura ou tipo
  inválido, foi revogado (logout), perdeu validade por troca de credenciais, ou o usuário não
  existe mais ou está bloqueado. Access token expirado ou ausente não limpa: nesse caso chame
  `POST /auth/refresh`.
- Conta com `status = PENDING_EMAIL_VERIFICATION` recebe `403 EMAIL_VERIFICATION_REQUIRED` em
  qualquer rota protegida, exceto `GET /users/me`, `GET`/`DELETE /auth/sessions`,
  `POST /auth/logout` e o reenvio e status da verificação. Veja
  [email verification](./email-verification.md).

## Limites de requisições

Excedido o limite, a resposta é `429 TOO_MANY_REQUESTS` com `Retry-After` em segundos. O contador é
por IP e por rota. Valores padrão:

| Rota                                    | Limite | Janela | Bloqueio após exceder |
| --------------------------------------- | -----: | -----: | --------------------: |
| `POST /auth/sign-up`                    |     10 |  10min |                 30min |
| `POST /auth/sign-in`                    |      5 |   1min |                 10min |
| `GET /auth/google`                      |      5 |   1min |                 10min |
| `POST /auth/refresh`                    |      5 |   1min |                     - |
| `POST /auth/email-verification/confirm` |     10 |   1min |                     - |
| `POST /auth/email-verification/resend`  |      5 |   1min |                     - |

As demais rotas de auth usam o limite global (padrão 20 requisições por minuto, `THROTTLE_DEFAULT_*`). Sign-up, sign-in e
`GET /auth/google` são configuráveis por `THROTTLE_AUTH_SIGNUP_*` e `THROTTLE_AUTH_SIGNIN_*`; veja
[Throttling Auth](../../auth/reference/throttling.md). Erros: [contrato de erros](../errors.md).

## Endpoints

- [POST /auth/sign-up](./sign-up.md)
- [POST /auth/sign-in](./sign-in.md)
- [Contrato de senhas locais](./passwords.md)
- [GET /auth/google e callback](./oauth-google.md)
- [POST /auth/refresh](./refresh-tokens.md)
- [POST /auth/logout](./logout.md)
- [GET status e POST /auth/password/change](./change-password.md)
- [Email verification](./email-verification.md)
- [GET /users/me](./get-me.md)
- [GET/DELETE /auth/sessions](./sessions.md)
- [Link providers](./link-providers.md)
