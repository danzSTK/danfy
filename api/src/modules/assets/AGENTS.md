# Módulo Assets — Instruções Locais

Este módulo é o responsável exclusivo pelo registro persistido, integridade técnica e ciclo de vida dos arquivos externos armazenados no Object Storage (Cloudflare R2). Os purposes existentes são `USER_AVATAR` (bucket público) e `TRANSACTION_ATTACHMENT` (bucket privado).

## Documentação Obrigatória
Antes de planejar ou alterar código neste módulo, leia:
- `api/docs/assets/README.md` — Índice e mapa do módulo.
- `api/docs/assets/concepts/asset-status.md` e `asset-purpose.md` — Máquina de estados do ciclo de vida e finalidades de arquivos.
- `api/docs/assets/flows/delete-asset.md` e `reconcile-assets.md` — Padrão de desalocação física e reconciliação assíncrona.
- `api/docs/assets/decisions/asynchronous-deletion-via-reconciler.md` — Motivos do modelo assíncrono via Worker.
- `api/docs/architecture/module-boundaries.md` — Fronteiras entre módulos de negócio e o módulo de assets.

## Regras de Fronteira e Invariantes
- **Isolamento de SDK/Storage:** Nenhum módulo conhece o SDK S3: todos falam com o port `IObjectStorage` (`api/src/shared/object-storage/`). Os consumidores (`users`, `transactions`) processam o arquivo e enviam os bytes; só usam `deleteObject` para desfazer o que acabaram de gravar. A remoção física de assets descartados é do módulo `assets`.
- **Ciclo de Vida:** O status `DELETED` só pode ser atribuído após a confirmação da remoção física no Object Storage (`deleteObject`), por `AssetReconcilerService` ou `DeleteAvatarAssetUseCase`.
- **Módulos Consumidores:** Módulos de negócio guardam o `asset_id`, reservam e confirmam assets pelo `IAssetRepository` e marcam `DELETE_PENDING` quando o vínculo acaba. Não removem objetos descartados, nem chamam `deleteObject` para assets já confirmados.
- **Purposes e keys:** Um purpose novo exige uma entrada em `AssetStorageKeyFactory`, o valor no enum `AssetPurpose` e a atualização de `CHK_assets_purpose` por migration. Veja a skill `migration-rollout` antes de mexer em schema.
- **Reconciliador:** Roda só no worker (`AssetsWorkerModule`), com claim `FOR UPDATE SKIP LOCKED` e carência de 30 s. Foi pensado para uma única instância de worker; veja a dívida técnica em `api/docs/assets/reference/open-questions.md` antes de escalar.
- **Fora de `assets`:** Logos de templates institucionais de conta não são assets (`accounts`, sem linha em `assets`).
