---
area: auth
type: integration
status: current
endpoint: POST /auth/logout
related:
  - ./README.md
  - ./sessions.md
  - ../errors.md
  - ../../auth/flows/logout.md
---

# 🚪 POST /auth/logout

Encerra a sessão atual e limpa cookies de autenticação.

## Autenticação

Cookie HttpOnly (`accessToken` + `refreshToken`). Os dois são obrigatórios.  
Não use Bearer header.

Disponível também para conta com `status = PENDING_EMAIL_VERIFICATION`.

## Request

```http
POST /auth/logout
```

Sem body.

## Success (`200`)

```json
{
  "message": "Logged out successfully"
}
```

`Set-Cookie` limpa os cookies de sessão. O access token usado na chamada é invalidado
imediatamente e a sessão do refresh token deixa de renovar.

## Erros

| Status | `code`                  | Quando                                                                          |
| -----: | ----------------------- | ------------------------------------------------------------------------------- |
|  `401` | `UNAUTHORIZED`          | Access token ausente, inválido ou expirado, ou cookie `refreshToken` ausente    |
|  `401` | `INVALID_REFRESH_TOKEN` | Refresh token inválido ou de outro usuário                                      |
|  `403` | `FORBIDDEN`             | `Origin`/`Referer` fora de `CSRF_ALLOWED_ORIGINS`                               |

Com o access token expirado a chamada recebe `401` e os cookies não são limpos: renove com
[`POST /auth/refresh`](./refresh-tokens.md) e repita o logout. Com o access token válido e sem o
cookie `refreshToken`, a resposta `401 UNAUTHORIZED` também limpa os cookies. Veja o
[contrato de erros](../errors.md).

## Frontend

```ts
await fetch('http://localhost:3000/auth/logout', {
  method: 'POST',
  credentials: 'include',
});
```
