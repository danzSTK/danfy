---
area: assets
type: index
status: current
last_reviewed: 2026-12-31
---

# Assets

Assets é o módulo responsável pelo registro persistido e pelo ciclo de vida dos objetos externos usados pela plataforma.

O PostgreSQL guarda identidade, ownership, finalidade, localização e estado. O Object Storage guarda os bytes. Essa separação permite reconciliar falhas, substituir objetos e limpar órfãos sem fazer uma entidade como `User` conhecer bucket, key ou SDK S3.

Para a infraestrutura técnica R2/S3, veja [Object Storage](../storage/README.md).

## Canvas

- [Assets canvas](./assets.canvas)

## Mapa

### Conceitos

- [Asset](./concepts/asset.md)
- [Asset purpose](./concepts/asset-purpose.md)
- [Asset status](./concepts/asset-status.md)
- [Storage key](./concepts/storage-key.md)
- [Asset metadata](./concepts/asset-metadata.md)

### Fluxos

- [Register asset](./flows/register-asset.md)
- [Confirm asset upload](./flows/confirm-asset-upload.md)
- [Delete asset](./flows/delete-asset.md)
- [Reconcile assets](./flows/reconcile-assets.md)

### Decisões

- [Persist asset metadata separately](./decisions/persist-asset-metadata-separately.md)
- [Generate storage keys outside Asset](./decisions/generate-storage-keys-outside-asset.md)
- [Retain deleted asset records](./decisions/retain-deleted-asset-records.md)
- [Asynchronous deletion via reconciler](./decisions/asynchronous-deletion-via-reconciler.md)

### Referência

- [Schema](./reference/schema.md)
- [Invariants](./reference/invariants.md)
- [Open questions](./reference/open-questions.md)

## Estado Atual

Implementado:

- tabela `assets`, `users.avatar_asset_id` e `transaction_attachments.asset_id`;
- purposes `USER_AVATAR` (bucket público) e `TRANSACTION_ATTACHMENT` (bucket privado);
- ciclo de vida `PENDING_UPLOAD`, `READY`, `DELETE_PENDING`, `DELETED` e `FAILED`;
- entidade de domínio, entidade ORM, `StorageKey`, `AssetStorageKeyFactory`, `AssetFactory`, `AssetMapper` e `IAssetRepository` com suporte a transações;
- reserva, confirmação e descarte de assets feitos pelos módulos consumidores: `users` (avatar) e `transactions` (anexos de transação, com otimização assíncrona para WebP);
- `DeleteAvatarAssetUseCase` e consumidores idempotentes dos eventos `user.avatar.updated` e `user.avatar.removed`;
- `AssetReconcilerService` no worker: remove objetos de assets em `DELETE_PENDING`, coloca em quarentena os que falham 5 vezes e expira uploads abandonados em `PENDING_UPLOAD`.

Não existe:

- varredura de objetos no bucket sem linha em `assets`;
- expurgo de linhas `DELETED`;
- lease explícito do reconciliador para mais de uma instância de worker (veja [Open questions](./reference/open-questions.md)).

Logos institucionais de templates de conta não são assets: ficam no bucket público sem linha em `assets` (veja [Asset purpose](./concepts/asset-purpose.md)).
