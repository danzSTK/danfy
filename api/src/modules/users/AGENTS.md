# Módulo Users — Instruções Locais

Este módulo é responsável pelo perfil do usuário, preferências cadastrais e pelo vínculo lógico do avatar do usuário com o módulo de assets.

## Documentação Obrigatória
Antes de planejar ou alterar código neste módulo, leia:
- `api/docs/specs/users/` (`change-username`, `changelog-seen`) e, quando a mudança tocar autenticação ou cadastro, as specs de `api/docs/specs/auth/`.
- `api/docs/assets/README.md` e `api/docs/assets/flows/delete-asset.md` — Regras de vínculo com `avatar_asset_id`.
- `api/docs/architecture/module-boundaries.md` — Limites e dívida técnica documentada.

## Regras de Domínio e Invariantes
- **Vínculo com Avatar:** O agregado `User` guarda apenas a referência lógica `avatar_asset_id`. Ao atualizar ou remover o avatar, emite eventos de domínio (`UserAvatarUpdatedEvent` / `UserAvatarRemovedEvent`) gravados na Transactional Outbox na mesma transação PostgreSQL.
- **Isolamento de Storage:** O módulo de usuários não deve acoplar lógica de exclusão física do avatar anterior no Cloudflare R2; isso é delegado aos handlers de outbox e ao reconciliador de assets. O único acesso direto ao storage em `users` é o upload do novo avatar em `UpdateUserAvatarUseCase` (fora da transação do banco) e a compensação que apaga esse objeto quando a finalização no PostgreSQL falha.
- **Cache de Usuário:** `CachedUserRepository` invalida as chaves (`users:v2:id`, índices de e-mail e username) a cada `save()`. Fluxos de avatar invalidam também depois do commit via `IUserCacheInvalidator`, e `markChangelogSeen` apaga só `users:v2:id:<id>`. Operações com `options.manager` não leem do cache.
- **Versão de Credenciais:** `users.credential_version` só é incrementada pela troca de senha e pela detecção de replay de refresh token, e é lida direto do banco (`findCredentialVersionById`) pelas estratégias JWT, nunca do cache.
- **Changelog Visto:** `last_changelog_seen_at` é gravado por `UPDATE` atômico e monotônico com o relógio do servidor (`markChangelogSeen`), sem tocar nas demais colunas. Ver `api/docs/users/flows/mark-changelog-seen.md`.
- **Verificação de E-mail:** todas as rotas de `users` exigem e-mail confirmado (`403 EMAIL_VERIFICATION_REQUIRED`), exceto `GET /users/me` (`@AllowPendingEmailVerification()`) e a consulta pública de disponibilidade de username.
- **Hash de Senha:** `auth_providers.password_hash` usa `{ select: false }`; leituras comuns e o cache `CachedUserRepository` (chave `users:v2:id:<id>`) nunca carregam nem serializam o hash. Fluxos que precisam dele usam `findCredentialsByEmail` / `findByIdWithCredentialsForUpdate` (sem cache). Provider carregado sem hash tem `passwordHash === undefined` e `AuthProviderMapper.toOrm` omite a coluna para que `save()` preserve o valor persistido. Ver `api/docs/users/reference/credentials-and-cache.md`.
- **Validação de Perfil:** Dados cadastrais (nome, preferências) seguem as regras encapsuladas no domínio de `User` com normalização de strings e validação de limites de tamanho. `firstName` é exibido em e-mails transacionais e segue a allowlist de `USER_FIRST_NAME_REGEX` (letras Unicode, espaço, hífen, apóstrofo; 2–50) em `User.create`/`changerFirstName` e nos DTOs; `reconstitute` não valida (dados legados). Ver `api/docs/users/reference/invariants.md`.
