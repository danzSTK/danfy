---
area: users
type: guide
status: current
related:
  - ../flows/update-user-avatar.md
  - ../flows/remove-user-avatar.md
  - ../../assets/README.md
  - ../../events/user-avatar-updated.md
  - ../../storage/README.md
---

# Implementar Update User Avatar

Este guia registra o raciocínio por trás do fluxo `PUT /users/me/avatar`, que já está implementado. Ele explica a ordem das etapas e as decisões que não são óbvias no código. O comportamento observável está em [Update user avatar](../flows/update-user-avatar.md); o código é a fonte da implementação.

## Escopo Do Fluxo

- `PUT /users/me/avatar` com `multipart/form-data`;
- limite de entrada de 5 MB em memória;
- detecção do formato pelos bytes;
- normalização para WebP 512x512 com Sharp;
- registro `Asset` em `PENDING_UPLOAD`;
- upload no bucket público do R2;
- transação curta para marcar o asset `READY`, trocar `User.avatarAssetId` e gravar `UserAvatarUpdatedEvent` na outbox;
- resposta com `assetId` e URL pública.

Fora do use case, em outras peças:

- remoção do avatar anterior: handler de `assets` (`DeleteReplacedAvatarOnUserHandler`) que consome `user.avatar.updated`;
- remoção sem substituição: [Remove user avatar](../flows/remove-user-avatar.md);
- projeção da URL em `GET /users/me`: `GetUserProfileUseCase`;
- reconciliação de uploads abandonados e remoções presas: [Reconcile assets](../../assets/flows/reconcile-assets.md).

## Decisão De Ownership

O use case fica em `modules/users/application/use-cases/update-user-avatar/`.

`users` é o dono da referência `avatarAssetId` e da decisão de substituí-la. `assets` controla identidade e estado do objeto. `object-storage` abstrai R2/S3. O use case de `users` coordena essas três capacidades sem levar SDK S3 ou Sharp para o domínio.

## Ordem Do Fluxo

```text
HTTP multipart
  -> valida tamanho
  -> detecta bytes e gera WebP
  -> cria Asset(PENDING_UPLOAD)
  -> persiste Asset
  -> envia bytes ao R2
  -> transação PostgreSQL
       -> lock pessimista em User
       -> recarrega Asset PENDING_UPLOAD
       -> Asset.markReady()
       -> User.changeAvatarAsset()
       -> salva Asset e User
       -> grava eventos na outbox
  -> invalida cache do User depois do commit
  -> retorna assetId + publicUrl
```

O usuário nunca deve apontar para um asset `PENDING_UPLOAD`. A referência só muda na mesma transação que torna o asset `READY`.

O upload não acontece enquanto o lock do usuário está aberto. R2 é uma operação externa e lenta; manter uma transação PostgreSQL esperando rede aumenta contenção e tempo de lock.

## Onde Cada Peça Mora

| Peça | Arquivo |
| --- | --- |
| Constantes de limite e saída | `api/src/common/models/constants/user-avatar.constants.ts` (re-exportadas por `constants/index.ts`) e throttling em `user.constants.ts` |
| Porta de processamento | `users/application/ports/avatar-image-processor.interface.ts` |
| Adapter Sharp | `users/infrastructure/image-processing/sharp-avatar.image.processor.ts` |
| Detecção de assinatura | porta `IFileSignatureDetector` e adapter `FileTypeSignatureDetector` em `api/src/shared/file-detection/` |
| Erros de aplicação | `users/application/errors/` (`AvatarFileTooLargeError`, `UnsupportedAvatarFileError`, `InvalidAvatarImageError`, `AvatarUploadFailedError`) |
| Mapa de status HTTP dos erros | `api/src/common/filters/app-exception.filter.ts` |
| Invalidação de cache | porta `IUserCacheInvalidator` e `RedisUserCacheInvalidator` em `users/infrastructure/cache/` |
| Use case | `users/application/use-cases/update-user-avatar/` |
| Response DTO e rota | `users/presentation/dto/update-user-avatar.response.dto.ts` e `users/presentation/http/users.controller.ts` |
| Wiring | `users-core.module.ts` (use cases, processor, imports de `AssetsModule`, `FileDetectionModule`, `ObjectStorageModule` e `OutboxModule`) e `users-persistence.module.ts` (repositório e invalidador) |

## Decisões Que Valem Registrar

### Limites vêm da mesma constante

O limite do Multer (`FileInterceptor` com `files: 1` e `fileSize`) e o do `ParseFilePipe` usam `USER_AVATAR_MAX_INPUT_BYTES`. O processor repete a checagem de bytes e aplica `USER_AVATAR_MAX_INPUT_PIXELS` (25 milhões de pixels), o que protege chamadas diretas ao use case e testes, não apenas HTTP.

### Formato pelos bytes

Não use `file.mimetype` como prova do formato: o valor vem do cliente, e a rota não usa `FileTypeValidator`. O processor detecta a assinatura dos bytes pela porta `IFileSignatureDetector` e o Sharp confirma que o conteúdo decodifica. `file-type` é ESM-only; o adapter o carrega com import dinâmico, o que mantém os testes compatíveis com o Jest atual e deixa o processor dependente só da porta.

Sharp remove metadata porque o código não chama `.withMetadata()`. O `.rotate()` aplica a orientação EXIF antes de ela ser descartada.

### Erros são o contrato estável

Os códigos `AVATAR_FILE_TOO_LARGE` (`413`), `UNSUPPORTED_AVATAR_FILE` (`415`), `INVALID_AVATAR_IMAGE` (`422`) e `AVATAR_UPLOAD_FAILED` (`503`) são o contrato com o frontend. Não exponha `requestId`, mensagem do R2, stack ou erro interno do Sharp.

### Input só com dado da sessão

`UpdateUserAvatarInput` recebe `userId` derivado da sessão autenticada e os bytes capturados pelo controller. Nunca aceite `userId`, bucket ou storage key do body.

### Invalidação de cache depois do commit

`CachedUserRepository.save()` invalida as chaves do usuário, inclusive quando recebe `manager`, e nesse caso a invalidação acontece antes do commit. Por isso o use case também chama `IUserCacheInvalidator.invalidate()` depois que `DataSource.transaction()` resolve: uma leitura concorrente entre a invalidação e o commit poderia ter repovoado o cache com o estado antigo. Falha nessa invalidação é registrada em log e não derruba a request, já que o avatar foi trocado.

### Eventos são drenados do aggregate editado

`User.changeAvatarAsset()` registra o evento no aggregate em memória. `userRepository.save()` devolve uma nova entidade reconstituída, sem eventos pendentes. Por isso o código usa:

```ts
await this.userRepository.save(user, { manager });
await this.outboxWriter.storeEvents(user.pullDomainEvents(), { manager });
```

Não use `savedUser.pullDomainEvents()`.

### Compensação é best effort

Se o R2 aceitou o objeto, mas a transação falhou, a linha continua `PENDING_UPLOAD` porque `markReady()` sofreu rollback. A compensação tenta apagar o objeto e marcar a linha como `FAILED` (`DATABASE_FINALIZATION_FAILED`). Se isso falhar, o reconciliador de assets expira o registro depois de `ASSET_RECONCILER_STALE_PENDING_MS`. Não substitua a reconciliação por uma falsa tentativa de transação distribuída entre PostgreSQL e R2.

Falha no upload marca o asset `FAILED` com o código do `ObjectStorageError` (ou `STORAGE_UPLOAD_FAILED`) e responde `503`.

### Throttling

A rota tem limite próprio (`USER_CHANGER_AVATAR_THROTTLE_*`): 3 tentativas por minuto e bloqueio de 1 hora. A remoção (`DELETE /users/me/avatar`) usa o mesmo limite.

## Testes

Existem testes unitários do processor (`sharp-avatar.image.processor.spec.ts`: normalização para WebP quadrado, limite de tamanho e assinatura não suportada) e do use case (`update-user-avatar.use-case.spec.ts`: commit conjunto de asset, usuário e outbox, falha de upload e remoção do objeto quando a finalização falha). Os mocks são das portas, não do SDK S3 nem de repositories TypeORM concretos.

O lock concorrente (`pessimistic_write`) não tem teste de integração com PostgreSQL real; SQLite não reproduz esse comportamento. A lacuna está registrada em [Avatar pending work](../reference/avatar-pending.md).

## Contrato HTTP

O contrato público, com campos, limites, erros e throttling, está em [Update user avatar](../../integrations/users/update-user-avatar.md). Os códigos de erro do módulo estão em [Error contract](../../integrations/errors.md).

## Pontos Para Revisar Em Mudanças No Fluxo

- `userId` vem de `@CurrentUser()`, nunca do multipart;
- bucket e key são definidos pelo backend;
- formato é detectado pelos bytes;
- R2 não é chamado dentro da transação PostgreSQL;
- o usuário só aponta para asset `READY`;
- lock é adquirido antes de ler `previousAssetId`;
- asset, user e outbox usam o mesmo `EntityManager`;
- eventos são drenados do aggregate manipulado;
- falha depois do upload tem compensação e reconciliação;
- cache é invalidado depois do commit;
- erros externos não vazam detalhes ao frontend;
- o consumidor de `user.avatar.updated` é idempotente (`DeleteAvatarAssetUseCase` trata asset inexistente ou `DELETED` como sucesso).
