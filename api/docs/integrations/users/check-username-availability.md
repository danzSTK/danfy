---
area: users
type: integration
status: current
endpoint: GET /users/usernames/:username/availability
---

# Check Username Availability

Informa se um username está livre. A rota é pública (`@IsPublic()`): não exige sessão e serve para dar feedback preventivo antes de [`PUT /users/me/username`](./update-username.md) e em formulários de cadastro.

```http
GET /users/usernames/:username/availability
```

## Parâmetro

| Parâmetro  | Tipo     | Regra                                                                 |
| ---------- | -------- | --------------------------------------------------------------------- |
| `username` | `string` | Segmento de path. Normalizado com `trim` e lowercase antes de validar |

## Resposta `200`

```json
{
  "username": "john_doe",
  "available": true,
  "reason": "AVAILABLE"
}
```

| Campo       | Tipo      | Descrição                                                                                                  |
| ----------- | --------- | ---------------------------------------------------------------------------------------------------------- |
| `username`  | `string`  | Username normalizado (lowercase, sem espaços externos). Quando o formato é inválido, devolve o valor recebido |
| `available` | `boolean` | `true` somente quando o formato é válido e nenhum usuário usa o username                                   |
| `reason`    | `string`  | `AVAILABLE`, `ALREADY_EXISTS` ou `INVALID_FORMAT`                                                          |

Formato inválido (menos de 3 ou mais de 50 caracteres, ou caracteres fora de letras, números, `_` e `-`) não é erro HTTP: a resposta é `200` com `available: false` e `reason: INVALID_FORMAT`.

O enum do Swagger também lista `INVALID`, mas nenhum caminho do código o devolve hoje.

## Throttling

A rota usa o limite padrão da API (`THROTTLE_DEFAULT_TTL` e `THROTTLE_DEFAULT_LIMIT`; `.env.exemple`: 20 requests por minuto). Acima disso, responde `429 TOO_MANY_REQUESTS`.

## Regras Para O Frontend

- Trate o resultado como dica: outra conta pode ocupar o username antes do `PUT`. O `PUT /users/me/username` continua respondendo `409 USERNAME_ALREADY_EXISTS`.
- Use `debounce` ao consultar enquanto o usuário digita.
- Resultado `ALREADY_EXISTS` pode vir de cache de curta duração (5 minutos) no backend.
