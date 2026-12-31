---
area: auth
type: integration
status: current
endpoint: POST /auth/refresh
related:
  - ./README.md
  - ./sessions.md
  - ../errors.md
  - ../../auth/flows/refresh-token-rotation.md
  - ../../auth/decisions/refresh-token-replay-detection.md
---

# 🔄 POST /auth/refresh

Renova a sessão usando `refreshToken` cookie (HttpOnly) e rotaciona tokens.

## Request

```http
POST /auth/refresh
```

Sem body. O cookie é enviado automaticamente. A rota não exige o cookie `accessToken`, então
funciona com o access token expirado ou ausente. Limite: 5 requisições por minuto por IP (veja os
[limites](./README.md#limites-de-requisições)).

## Success (`200`)

- `Set-Cookie: accessToken=...` (novo)
- `Set-Cookie: refreshToken=...` (novo; `Path=/auth`)
- Body:

```json
{
  "message": "Tokens refreshed successfully"
}
```

## Erros

| Status | `code`                        | Quando                                               |
| -----: | ----------------------------- | ---------------------------------------------------- |
|  `401` | `UNAUTHORIZED`                | Refresh token ausente, inválido, expirado ou emitido antes de uma troca de credenciais |
|  `401` | `INVALID_REFRESH_TOKEN`       | Sessão encerrada por logout, revogada ou expirada    |
|  `401` | `POTENTIAL_SESSION_HIJACKING` | Refresh token já rotacionado reapresentado           |
|  `403` | `FORBIDDEN`                   | `Origin`/`Referer` fora de `CSRF_ALLOWED_ORIGINS`    |
|  `429` | `TOO_MANY_REQUESTS`           | Mais de 5 chamadas no minuto                         |

Nenhuma resposta de erro desta rota limpa os cookies. Em `UNAUTHORIZED` e `INVALID_REFRESH_TOKEN`,
redirecione para login.

`POTENTIAL_SESSION_HIJACKING`: o refresh token já havia sido rotacionado (qualquer token anterior da cadeia, mesmo depois de várias rotações). O backend revoga **todas** as sessões do usuário e invalida os access tokens vivos; é necessário novo login.

Cada refresh token vale para uma única rotação e não há janela de tolerância: **serialize as chamadas de `POST /auth/refresh`** (por exemplo, com lock entre abas) e reutilize o resultado para as requisições que aguardam. Duas chamadas concorrentes com o mesmo cookie derrubam a sessão. O contrato HTTP não muda com a família do token (claim interno `fid`): o cookie continua opaco para o cliente.

## Frontend

Em erro `401` de rota protegida, chame refresh e repita a request original:

```ts
await axios.post('/auth/refresh', {}, { withCredentials: true });
```

Sem ler token do response, sem `localStorage`, sem header Bearer.
