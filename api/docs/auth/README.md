---
area: auth
type: index
status: current
---

# Auth

Este diretório documenta as regras de negócio, decisões arquiteturais e fluxos internos do módulo de autenticação.

Para documentação de consumo HTTP, use [Integração Auth](../integrations/auth/README.md).

## Mapa

### Canvas

- [Auth architecture canvas](./auth.canvas)
- [Google provider link canvas](./google-provider-link.canvas)

### Conceitos

- [Cookie-based auth](./concepts/cookie-based-auth.md)
- [Access token](./concepts/access-token.md)
- [Refresh token](./concepts/refresh-token.md)
- [Sessão stateful](./concepts/session-state.md)
- [Auth provider](./concepts/auth-provider.md)
- [Política de senhas locais](./concepts/local-password-policy.md)
- [CSRF e origin check](./concepts/csrf-origin-check.md)

### Fluxos

- [Sign-up](./flows/sign-up.md)
- [Sign-in](./flows/sign-in.md)
- [Google login](./flows/google-login.md)
- [Refresh token rotation](./flows/refresh-token-rotation.md)
- [Logout](./flows/logout.md)
- [Sessões ativas](./flows/sessions.md)
- [Link EMAIL provider](./flows/link-email-provider.md)
- [Link GOOGLE provider](./flows/link-google-provider.md)
- [Alteração de senha autenticada](./flows/change-password.md)

### Decisões

- [Usar cookies HttpOnly](./decisions/use-http-only-cookies.md)
- [Refresh token stateful no Redis](./decisions/stateful-refresh-token-in-redis.md)
- [Detecção de replay de refresh token](./decisions/refresh-token-replay-detection.md)
- [Não vincular providers automaticamente](./decisions/no-automatic-provider-link.md)
- [State e PKCE do OAuth Google ligados ao navegador](./decisions/google-link-state-in-redis.md)
- [Limite UTF-8 de senhas locais](./decisions/limit-local-passwords-by-utf8-bytes.md)

### Alteração de senha

- [Índice](./change-password/index.md)
- [Arquitetura](./change-password/architecture.md)
- [Chaves Redis](./change-password/redis-keys.md)
- [Scripts Lua](./change-password/lua-scripts.md)
- [Notificações](./change-password/notifications.md)
- [Fluxo detalhado](./change-password/flow/README.md)
  - [Caminho de sucesso](./change-password/flow/success.md)
  - [Senha atual incorreta e bloqueios](./change-password/flow/failed-attempts.md)
  - [Erros e restrições](./change-password/flow/errors.md)
- [Decisões](./change-password/decisions/README.md)
  - [PostgreSQL como autoridade e Redis como projeção](./change-password/decisions/postgres-authority-redis-projection.md)
  - [Persistir fatos antes da projeção](./change-password/decisions/persist-facts-before-projection.md)
  - [Fatos persistidos e restrições derivadas](./change-password/decisions/facts-versus-derived-restrictions.md)
  - [Policy pura e maior tempo de retry](./change-password/decisions/pure-policy-longest-retry.md)
  - [Quinta falha inicia o bloqueio](./change-password/decisions/fifth-failure-starts-block.md)
  - [Confirmar eventos de senha atual incorreta](./change-password/decisions/commit-invalid-password-events.md)
  - [Barreira Redis e lock SQL](./change-password/decisions/redis-barrier-and-sql-lock.md)
  - [`credentialVersion` e revogação de sessões](./change-password/decisions/credential-version-session-revocation.md)
  - [Scripts Lua para transições atômicas](./change-password/decisions/atomic-lua-scripts.md)
  - [Substituição integral da projeção Redis](./change-password/decisions/full-projection-replacement.md)
  - [`initialized` como marcador de completude](./change-password/decisions/initialized-completeness-marker.md)
  - [Reconciliação imediata e durável](./change-password/decisions/immediate-and-durable-reconciliation.md)
  - [Hash tags para compatibilidade com Redis Cluster](./change-password/decisions/redis-cluster-hash-tags.md)
  - [Redis com AOF e `noeviction`](./change-password/decisions/redis-noeviction-aof.md)
  - [Limitador técnico separado da policy](./change-password/decisions/technical-cost-limiter.md)
  - [Fingerprints HMAC no keyspace técnico](./change-password/decisions/hmac-key-fingerprints.md)
  - [IP derivado da cadeia de proxies confiáveis](./change-password/decisions/trusted-client-ip.md)
  - [Contexto de segurança sanitizado](./change-password/decisions/sanitized-security-context.md)
  - [Eventos de outbox separados por responsabilidade](./change-password/decisions/separated-outbox-events.md)
  - [Intenções lógicas e idempotentes de e-mail](./change-password/decisions/logical-versioned-email-intents.md)

### Verificação de e-mail

- [Índice](./email-verification/index.md)
- [Chaves Redis](./email-verification/redis-keys.md)
- [Scripts Lua](./email-verification/lua-scripts.md)

### Referência

- [Endpoints](./reference/endpoints.md)
- [Redis keys](./reference/redis-keys.md)
- [Cookies](./reference/cookies.md)
- [Throttling](./reference/throttling.md)
- [Erros e redirects](./reference/error-codes.md)

## Notas Legadas

Notas históricas, preservadas apenas para rastreabilidade. Não descrevem o comportamento atual.

- [auth.v1](./auth.v1.md)
- [auth.v1 (nota de redirecionamento)](./legacy/auth.v1.md)
- [auth.v2](./auth.v2.md)
