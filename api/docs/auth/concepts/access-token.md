---
area: auth
type: concept
status: current
related:
  - ./cookie-based-auth.md
  - ./session-state.md
  - ../reference/redis-keys.md
---

# Access Token

O access token é um JWT de curta duração usado para autenticar rotas protegidas. Vale 15 minutos por padrão (`JWT_ACCESS_EXPIRES_IN`), é assinado com HS256 e `JWT_ACCESS_SECRET`, e tem como `iss` o valor de `APP_URL`.

## Payload

Inclui:

- `typ`: `access`.
- `jti`: identificador único do token.
- `sub`: id do usuário.
- `email`: e-mail do usuário.
- `status`: status do usuário na emissão.
- `credentialVersion`: versão de credencial do usuário na emissão.

## Validação

O `JwtAuthGuard` global exige o token em todas as rotas não públicas (`@IsPublic()`), lido do cookie `accessToken`. O `JwtStrategy` valida assinatura, emissor, expiração e `typ`, e rejeita o token quando:

- o `jti` está na blacklist do Redis;
- `credentialVersion` difere de `users.credential_version` (token emitido antes de troca de senha ou de replay de refresh token; token sem o claim vale versão `1`);
- o usuário não existe ou está `BLOCKED`.

Toda rejeição responde `401 UNAUTHORIZED`, sem revelar o motivo. Para token malformado, com assinatura ou tipo inválido, sem claim obrigatório, revogado, de versão antiga ou de usuário inexistente/bloqueado, a resposta também limpa os cookies de sessão; token ausente ou expirado não limpa.

Mesmo sendo JWT, ele pode ser invalidado antes da expiração natural por blacklist no Redis. Isso acontece, por exemplo, no [logout](../flows/logout.md).
