---
area: assets
type: flow
status: current
related:
  - ../concepts/asset.md
  - ../concepts/asset-purpose.md
  - ../concepts/storage-key.md
  - ./confirm-asset-upload.md
---

# Register Asset

Reserva a identidade e a localização de um objeto antes do upload.

## Fluxo

1. O caso de uso consumidor valida ownership e finalidade.
2. `AssetFactory.createPendingUpload` reserva um UUID para o asset e gera a localização canônica com `AssetStorageKeyFactory`.
3. O asset nasce como `PENDING_UPLOAD`, no bucket do purpose (público para `USER_AVATAR`, privado para `TRANSACTION_ATTACHMENT`).
4. O repository persiste a linha.

Quem registra:

- `users`: `UpdateUserAvatarUseCase` registra o avatar depois de processar a imagem e antes de enviá-la ao R2;
- `transactions`: `AddTransactionAttachmentsUseCase` registra um asset por arquivo, na mesma transação PostgreSQL que reserva o vínculo em `transaction_attachments` e verifica o limite de 3 anexos ativos.

Registrar um asset não significa que seus bytes já existem no R2.

## Falhas

- Se o envio ao R2 falhar, o consumidor marca o asset como `FAILED` com o código da falha (ou o descarta, se o envio já tinha sido tentado). Veja [Confirm asset upload](./confirm-asset-upload.md).
- Se o processo cair depois do registro e antes da confirmação, o asset fica em `PENDING_UPLOAD` até o [reconciliador](./reconcile-assets.md) expirá-lo (2 horas sem atualização), removendo qualquer objeto órfão e marcando `FAILED` com `UPLOAD_TIMEOUT`.
