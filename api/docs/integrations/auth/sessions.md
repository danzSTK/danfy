---
area: auth
type: integration
status: current
related:
  - ./README.md
  - ./refresh-tokens.md
  - ./logout.md
  - ../errors.md
  - ../../auth/flows/sessions.md
---

# 📱 Sessões

Cada login (`sign-in`, `sign-up` ou Google) abre uma sessão, identificada pelo `jti` do refresh
token. A renovação (`POST /auth/refresh`) troca o `jti` da sessão: o valor lido em
`GET /auth/sessions` só vale até a próxima renovação.

## GET /auth/sessions

Lista sessões ativas do usuário autenticado (no máximo `10` sessões simultâneas por conta; novos logins acima do limite revogam automaticamente a sessão mais antiga, em ordem FIFO pela data do login original, que a renovação não altera).

- Auth: cookies `accessToken` e `refreshToken` (HttpOnly). O `refreshToken` válido é necessário
  para marcar a sessão atual em `isCurrent`.
- Status: `200`
- Body: array de sessões, sem `object`

| Campo       | Tipo      | Descrição                                                                        |
| ----------- | --------- | -------------------------------------------------------------------------------- |
| `jti`       | `string`  | Identificador da sessão, usado em `DELETE /auth/sessions/:jti`                   |
| `isCurrent` | `boolean` | `true` para a sessão do `refreshToken` enviado                                   |
| `browser`   | `string`  | Navegador e versão, ou `Unknown`                                                 |
| `os`        | `string`  | Sistema operacional e versão, ou `Unknown`                                       |
| `device`    | `string`  | Modelo do dispositivo, ou `Unknown`                                              |
| `ip`        | `string`  | IP do cliente, ou `Unknown`                                                      |
| `location`  | `string`  | Cidade, região e país separados por vírgula, ou `Unknown`                        |
| `loginAt`   | `string`  | Instante UTC (ISO 8601) do login ou da última renovação desta sessão             |

```bash
curl -X GET http://localhost:3000/auth/sessions -b cookies.txt
```

### Erros

| Status | `code`                  | Quando                                                                        |
| -----: | ----------------------- | ----------------------------------------------------------------------------- |
|  `401` | `UNAUTHORIZED`          | Access token ausente, inválido ou expirado                                    |
|  `401` | `INVALID_REFRESH_TOKEN` | Cookie `refreshToken` ausente, inválido ou expirado (mesmo com access válido) |

## DELETE /auth/sessions/:jti

Revoga uma sessão específica. Só enxerga sessões do próprio usuário: um `jti` inexistente ou de
outro usuário retorna `404`.

- Auth: cookie `accessToken` (HttpOnly)
- Status: `204`
- Body: vazio

A rota revoga o refresh token da sessão (ela não renova mais) e não limpa cookies. O access
token já emitido continua válido até expirar (`JWT_ACCESS_EXPIRES_IN`, padrão `15m`). Para
encerrar a sessão atual use [`POST /auth/logout`](./logout.md), que também invalida o access
token na hora.

```bash
curl -X DELETE http://localhost:3000/auth/sessions/<jti> -b cookies.txt
```

### Erros

| Status | `code`              | Quando                                              |
| -----: | ------------------- | --------------------------------------------------- |
|  `401` | `UNAUTHORIZED`      | Access token ausente, inválido ou expirado          |
|  `403` | `FORBIDDEN`         | `Origin`/`Referer` fora de `CSRF_ALLOWED_ORIGINS`   |
|  `404` | `SESSION_NOT_FOUND` | Sessão não existe para o usuário                    |

Veja o [contrato de erros](../errors.md).
