---
area: users
type: index
status: current
---

# Users

O módulo `users` mantém a identidade e os dados simples de perfil do usuário.

## Perfil Editável

O fluxo atual permite alterar:

- `firstName`;
- `lastName`.

Fluxo: [Update user profile](./flows/update-user-profile.md).

Regras de `firstName` (allowlist usada em e-mails): [Invariantes](./reference/invariants.md).

## Username

O `username` tem fluxo próprio porque exige normalização, consulta de disponibilidade, unicidade global e tratamento de concorrência.

Fluxo: [Change username](./flows/change-username.md).

## Avatar

A troca de avatar é um fluxo próprio porque coordena processamento de imagem, assets, Object Storage e outbox.

A implementação mantém `avatarAssetId` no domínio, registra eventos de atualização/remoção e usa lock pessimista para serializar alterações concorrentes.

Na leitura do perfil, `GET /users/me` resolve o asset atual para `avatarUrl` pública somente quando ele está `READY`.

Fluxo: [Update user avatar](./flows/update-user-avatar.md).

Remoção: [Remove user avatar](./flows/remove-user-avatar.md).

Registro de como o fluxo foi construído: [Implement update user avatar](./guides/implement-update-user-avatar.md).

Pendências: [Avatar pending work](./reference/avatar-pending.md).

## Changelog Seen

O módulo mantém `lastChangelogSeenAt` (`timestamptz`, nullable) no usuário para sincronizar entre dispositivos a última visualização confirmada das notas de atualização ("Novidades"), mantendo o conteúdo estático no frontend.

Fluxo: [Mark changelog seen](./flows/mark-changelog-seen.md).

## Hash de senha, versão de credenciais e cache

Leituras comuns de usuário não carregam `auth_providers.password_hash` e o cache Redis nunca o
grava; sign-in e troca de senha usam caminhos dedicados sem cache. A versão de credenciais
(`users.credential_version`), que invalida tokens emitidos, é lida direto do banco a cada request
autenticada.

Referência: [Hash de senha, versão de credenciais e cache de usuário](./reference/credentials-and-cache.md).

## Fora Do Módulo

O `email` do usuário não é alterado por nenhuma rota de `users`: não existe fluxo de troca de e-mail. O vínculo de provider de e-mail e a confirmação de endereço pertencem a `auth`. A redefinição de senha por e-mail ("esqueci minha senha") não está disponível.

## Mapa

- Fluxos: [Update user profile](./flows/update-user-profile.md), [Change username](./flows/change-username.md), [Update user avatar](./flows/update-user-avatar.md), [Remove user avatar](./flows/remove-user-avatar.md), [Mark changelog seen](./flows/mark-changelog-seen.md).
- Referência: [Invariantes](./reference/invariants.md), [Hash de senha, versão de credenciais e cache](./reference/credentials-and-cache.md), [Avatar pending work](./reference/avatar-pending.md).
- Guia: [Implement update user avatar](./guides/implement-update-user-avatar.md).

Integração HTTP: [Users integration](../integrations/users/README.md).
