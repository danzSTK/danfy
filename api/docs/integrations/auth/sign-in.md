---
area: auth
type: integration
status: current
endpoint: POST /auth/sign-in
related:
  - ./README.md
  - ./passwords.md
  - ../errors.md
  - ../../auth/flows/sign-in.md
---

# 🔑 POST /auth/sign-in

Autentica usuário com email/senha e inicia sessão por cookies HttpOnly.

## Request

```http
POST /auth/sign-in
Content-Type: application/json
```

```json
{
  "email": "joao.silva@email.com",
  "password": "<strong-password>"
}
```

## Validação do corpo

`email` e `password` são obrigatórios e devem ser strings; `email` deve ter
formato válido (o backend remove espaços externos e converte o e-mail para minúsculas).
Qualquer outra propriedade é rejeitada. Corpo inválido retorna
`400` com `code: "VALIDATION_ERROR"` e `details.fields`, sem consultar a conta,
portanto a resposta não depende de o e-mail existir:

```json
{
  "statusCode": 400,
  "code": "VALIDATION_ERROR",
  "message": "Request validation failed.",
  "details": { "fields": [{ "field": "email", "messages": ["Email must be a string"] }] }
}
```

Credenciais bem formadas mas incorretas retornam `401`, inclusive quando o e-mail não existe, a
conta não tem senha local (somente Google) ou está bloqueada (`status = BLOCKED`). E-mail com mais
de 255 caracteres retorna `400 BAD_REQUEST`.

O backend não envia senhas acima de 72 bytes UTF-8 ao bcrypt. Para não revelar
detalhes da política durante autenticação, excesso de bytes recebe o mesmo
`401 Invalid credentials` das outras credenciais inválidas. Veja o
[contrato de senhas locais](./passwords.md).

## Success (`200`)

- `Set-Cookie: accessToken=...; HttpOnly; Path=/; ...`
- `Set-Cookie: refreshToken=...; HttpOnly; Path=/auth; ...`
- Body: perfil do usuário autenticado (`UserProfileResponseDto`, mesmo shape de [`GET /users/me`](./get-me.md))

`avatarUrl` vem sempre `null` nesta resposta. Para exibir o avatar, leia `GET /users/me` depois do
login. Contas `PENDING_EMAIL_VERIFICATION` e `PENDING_PROFILE` também autenticam; leia `status`.

## Erros

| Status | `code`              | Quando                                                       |
| -----: | ------------------- | ------------------------------------------------------------ |
|  `400` | `VALIDATION_ERROR`  | Corpo inválido (campos ausentes, tipo errado, e-mail inválido, propriedade extra) |
|  `401` | `UNAUTHORIZED`      | Credenciais inválidas                                        |
|  `403` | `FORBIDDEN`         | `Origin`/`Referer` fora de `CSRF_ALLOWED_ORIGINS`            |
|  `429` | `TOO_MANY_REQUESTS` | Mais de 5 tentativas por minuto no mesmo IP; bloqueio de 10 min (`Retry-After`) |

Os limites vêm de `THROTTLE_AUTH_SIGNIN_*` (veja [limites](./README.md#limites-de-requisições)).
Veja o [contrato de erros](../errors.md).

## Frontend

```ts
await fetch('http://localhost:3000/auth/sign-in', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  credentials: 'include',
  body: JSON.stringify({ email, password }),
});
```

Não armazene token manualmente em `localStorage`.
