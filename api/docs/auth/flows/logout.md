---
area: auth
type: flow
status: current
endpoint: POST /auth/logout
related:
  - ../concepts/access-token.md
  - ../concepts/session-state.md
  - ../../integrations/auth/logout.md
---

# Logout

Encerra a sessão atual.

## Fluxo

1. Requer access token válido (autenticação global) e os dois cookies HttpOnly. Sem `refreshToken` a resposta é `401`, com os cookies de sessão limpos.
2. Decodifica access token para obter `jti` e TTL restante (no mínimo 1 segundo).
3. Verifica refresh token (assinatura, emissor e tipo), mesmo expirado, para extrair `jti`. Token inválido, sem `jti` ou de outro usuário responde `401 INVALID_REFRESH_TOKEN`.
4. Adiciona `jti` do access token na blacklist com TTL restante.
5. Revoga sessão do refresh token no Redis e remove a família (`auth:rt-family:{userId}:{fid}`) se ela ainda apontar para esse `jti`. Os passos 4 e 5 correm em paralelo.
6. Limpa cookies de sessão e responde `200`.

## Resultado

O access token deixa de ser aceito imediatamente por blacklist, e o refresh token perde a sessão stateful.

Repetir o logout com o mesmo access token falha na autenticação (`401`): o `jti` já está na blacklist.
