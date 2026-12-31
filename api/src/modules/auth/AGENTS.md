# Módulo Auth — Instruções Locais

Este módulo é responsável pelos fluxos de autenticação, emissão e rotação de tokens JWT, sessões stateful no Redis, estratégias Passport (Local, JWT, JWT refresh, Google OAuth de login e de vínculo), vínculo de providers, alteração de senha e verificação de e-mail.

## Documentação Obrigatória

Antes de planejar ou alterar código neste módulo, leia:

- `api/docs/auth/README.md` — Índice e mapa de fluxos de autenticação.
- `api/docs/auth/flows/sign-in.md`, `sign-up.md`, `change-password.md` — Ciclos de vida de credenciais e sessões.
- `api/docs/auth/concepts/local-password-policy.md` — Políticas de senha e limite UTF-8.
- `api/docs/auth/reference/redis-keys.md` — Padrões de chaves Redis para sessões e blacklists.
- `api/docs/auth/flows/refresh-token-rotation.md` — Rotação de refresh token, famílias e detecção de replay.
- `api/docs/auth/flows/google-login.md` e `link-google-provider.md` — Login e vínculo Google, sem vínculo automático por e-mail.
- `api/docs/auth/change-password/index.md` — Alteração de senha (Redis, Lua, outbox).
- `api/docs/auth/email-verification/index.md` — Verificação e reenvio de e-mail.

## Regras de Fronteira e Invariantes

- **Tokens e Cookies:** JWTs são emitidos e retornados em cookies HTTP-only seguros; nunca exponha tokens no corpo da resposta para endpoints de login normal.
- **OAuth Google (state/PKCE):** login e vínculo usam `GoogleOAuthStateStore` (`state` aleatório de uso único no Redis, PKCE S256 e cookie `HttpOnly` de navegador com `Path` do callback); o callback só troca o `code` após consumir o `state`, e o vínculo também exige a sessão do usuário que iniciou o fluxo. Nunca passe `state` como string nas opções do Passport (ignora o store). Ver `api/docs/auth/decisions/google-link-state-in-redis.md`.
- **Isolamento de Credenciais:** `passwordHash` nunca deve ser retornado para presentation DTOs e possui `{ select: false }` no ORM. O refresh token não é persistido no banco: a sessão vive no Redis (`auth:rt:*`).
- **Comunicação com Usuários:** Criação e alteração de senha usam use cases ou eventos; respeite as invariantes do agregado `User`.
