---
area: auth
type: integration
status: current
endpoint: POST /auth/sign-up
related:
  - ./README.md
  - ./passwords.md
  - ./email-verification.md
  - ../errors.md
  - ../../auth/flows/sign-up.md
---

# 📝 POST /auth/sign-up

Cria conta, inicia sessão por cookies HttpOnly e dispara e-mail de verificação (envio assíncrono, em segundo plano).

## Request

```http
POST /auth/sign-up
Content-Type: application/json
```

```json
{
  "userName": "john_doe",
  "email": "joao.silva@email.com",
  "password": "<strong-password>",
  "firstName": "João",
  "lastName": "Silva"
}
```

## Validação do corpo

| Campo       | Obrigatório | Regra                                                                                       |
| ----------- | ----------: | ------------------------------------------------------------------------------------------- |
| `userName`  |         sim | 3 a 50 caracteres; letras, números, `_` e `-`. Espaços externos são removidos e o valor é convertido para minúsculas |
| `email`     |         sim | E-mail válido, de até 255 caracteres; espaços externos são removidos e o valor é convertido para minúsculas |
| `password`  |         sim | Veja abaixo                                                                                 |
| `firstName` |         não | Veja abaixo                                                                                 |
| `lastName`  |         não | 2 a 255 caracteres                                                                          |

Qualquer outra propriedade é rejeitada com `400 VALIDATION_ERROR`. Um `userName` com tamanho
válido mas com caracteres fora do permitido retorna `400 INVALID_USERNAME_FORMAT`; e-mail com mais
de 255 caracteres retorna `400 BAD_REQUEST`.

`password` deve ter entre 6 e 50 caracteres e no máximo 72 bytes UTF-8. Uma
entrada acima do limite retorna `400 VALIDATION_ERROR` associada ao campo. Veja
o [contrato de senhas locais](./passwords.md).

`firstName` é opcional e aparece na saudação dos e-mails transacionais, por isso aceita
apenas nome plausível: após remover espaços externos, de 2 a 50 caracteres formados por
letras Unicode (com marcas combinantes) separadas por um único espaço, hífen ou
apóstrofo (`'` ou `’`). Exemplos válidos: `José`, `Ana-Maria`, `D'Ávila`, `Müller`,
`João Pedro`. Dígitos, `<`, `>`, `/`, `:`, quebras de linha, pontuação e as palavras
`http`, `https` e `www` retornam `400 VALIDATION_ERROR` associado ao campo.

## Success (`201`)

- `Set-Cookie: accessToken=...; HttpOnly; Path=/; ...`
- `Set-Cookie: refreshToken=...; HttpOnly; Path=/auth; ...`
- Body: perfil do usuário (`UserProfileResponseDto`, mesmo shape de [`GET /users/me`](./get-me.md)) com
  `status = PENDING_EMAIL_VERIFICATION`, `avatarUrl = null` e `providers` com o provider `EMAIL`

## Erros

| Status | `code`                    | Quando                                                                |
| -----: | ------------------------- | --------------------------------------------------------------------- |
|  `400` | `VALIDATION_ERROR`        | Campo ausente, com tipo, tamanho ou formato inválido, ou propriedade extra |
|  `400` | `INVALID_USERNAME_FORMAT` | `userName` com caracteres não permitidos                              |
|  `403` | `FORBIDDEN`               | `Origin`/`Referer` fora de `CSRF_ALLOWED_ORIGINS`                     |
|  `409` | `USER_EMAIL_ALREADY_EXISTS` | E-mail já cadastrado                                                |
|  `409` | `USERNAME_ALREADY_EXISTS` | `userName` já em uso                                                  |
|  `429` | `TOO_MANY_REQUESTS`       | Mais de 10 cadastros em 10 min no mesmo IP; bloqueio de 30 min (`Retry-After`) |

Os limites vêm de `THROTTLE_AUTH_SIGNUP_*` (veja [limites](./README.md#limites-de-requisições)).
Veja o [contrato de erros](../errors.md).

## Frontend

Use `credentials: 'include'` / `withCredentials: true`.  
Não envie/guarde token manualmente no cliente.

Após o sign-up, leia `status`. Enquanto estiver `PENDING_EMAIL_VERIFICATION`, direcione o usuário para a experiência de confirmação de e-mail.
