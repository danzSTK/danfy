---
area: users
type: flow
status: current
related:
  - ../../assets/README.md
  - ../../storage/README.md
---

# Update User Avatar

Trocar avatar é uma regra do módulo `users`: o usuário decide qual asset representa sua imagem atual. Assets controla o ciclo de vida; Object Storage movimenta os bytes.

## Implementação Atual

- `User.avatarAssetId` representa a referência atual sem levar detalhes de storage para o domínio de users;
- `User.changeAvatarAsset()` troca a referência e registra `UserAvatarUpdatedEvent` somente quando o asset muda;
- `GET /users/me` resolve `avatarAssetId` para `avatarUrl` somente quando o asset está `READY`;
- `UserRepository.findByIdForUpdate()` bloqueia a linha com `pessimistic_write` durante a transação;
- `UserAvatarUpdatedEventHydrator` valida e reconstitui o evento lido da outbox;
- `AssetMapper` e `IAssetRepository` permitem persistir o novo asset usando o mesmo `EntityManager` do usuário e da outbox;
- o ciclo de vida do avatar anterior pertence a `assets`, que o trata ao consumir o evento.

## Entrada

- usuário autenticado;
- uma imagem de no máximo 5 MB, enviada no campo multipart `file`;
- tipo real aceito pela plataforma (JPEG, PNG ou WebP);
- no máximo 25 milhões de pixels decodificados.

## Throttling

`PUT /users/me/avatar` aceita 3 tentativas por minuto e bloqueia novas tentativas por 1 hora após exceder o limite.

## Fluxo

1. A borda HTTP limita o arquivo a 5 MB e exige o campo `file`.
2. `file-type` identifica o formato pelos bytes, sem confiar no nome ou MIME enviado.
3. Sharp aplica a orientação EXIF, recorta e redimensiona para 512x512 (`fit: cover`), remove metadata e produz WebP (qualidade 82).
4. Assets reserva um registro `PENDING_UPLOAD` com purpose `USER_AVATAR`, no bucket público.
5. Object Storage envia o WebP ao R2, fora de qualquer transação do banco.
6. Em uma transação PostgreSQL, a linha do usuário é bloqueada (`pessimistic_write`), o novo asset muda para `READY`, `users.avatar_asset_id` aponta para ele e `user.avatar.updated` entra na outbox. O avatar anterior é lido sob esse lock.
7. Depois do commit, o cache do usuário é invalidado. Falha nessa invalidação é registrada em log e não derruba a request.
8. Um consumidor idempotente de `assets` marca o avatar anterior como `DELETE_PENDING`, remove o objeto e marca o asset como `DELETED`.

Se o novo asset for o mesmo já associado, não há evento. Cada `PUT` com arquivo válido cria um asset novo; não há deduplicação por conteúdo.

Evento relacionado: [user.avatar.updated](../../events/user-avatar-updated.md).

## Falhas

- arquivo acima de 5 MB: `413`, nada é gravado;
- formato real fora de JPEG, PNG e WebP: `415`, nada é gravado;
- imagem que não decodifica ou excede o limite de pixels: `422`, nada é gravado;
- falha no upload: o novo asset vai para `FAILED`, a resposta é `503 AVATAR_UPLOAD_FAILED` e o avatar atual não muda;
- falha na transação depois do upload: o objeto enviado é apagado e o asset vai para `FAILED` com `DATABASE_FINALIZATION_FAILED`; o avatar atual não muda;
- se essa compensação também falhar, o asset fica `PENDING_UPLOAD` e o reconciliador o expira para `FAILED` (`UPLOAD_TIMEOUT`) depois de `ASSET_RECONCILER_STALE_PENDING_MS` (padrão 2 horas), apagando o objeto;
- falha ao excluir o avatar anterior mantém `DELETE_PENDING`: a outbox repete o evento e o reconciliador de assets também retoma o asset, com quarentena após 5 tentativas.

Endpoint e contrato HTTP: [Update user avatar integration](../../integrations/users/update-user-avatar.md).

Leitura do perfil: [GET /users/me](../../integrations/auth/get-me.md).
