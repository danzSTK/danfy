---
area: assets
type: concept
status: current
related:
  - ./asset-purpose.md
  - ../decisions/generate-storage-keys-outside-asset.md
  - ../../storage/README.md
---

# Storage Key

Storage key é o caminho relativo do objeto dentro de um bucket.

Ela não contém nome do bucket, endpoint R2, protocolo ou URL pública.

Exemplos:

```text
users/{userId}/avatars/{assetId}.webp
users/{userId}/transaction-attachments/{assetId}
```

O anexo de transação não leva extensão: o formato do objeto fica em `content_type` e em `metadata.format`.

## Propriedades Gerais

- não vazia;
- relativa, sem `/` inicial;
- com no máximo 1024 caracteres;
- gerada pelo backend;
- única em conjunto com o bucket;
- contém o `assetId` para rastreabilidade;
- segue uma policy própria da finalidade.

## Limite De Responsabilidade

Validar que uma key é relativa cabe ao value object `StorageKey`.

Decidir que `USER_AVATAR` usa a pasta `users/{userId}/avatars` e que `TRANSACTION_ATTACHMENT` usa `users/{userId}/transaction-attachments` cabe a `AssetStorageKeyFactory`. Colocar todos os formatos dentro de `Asset.validateStorageKey()` obrigaria a entidade a mudar sempre que um purpose novo fosse criado.

O banco valida somente que a key não é vazia nem começa com `/` (`CHK_assets_storage_key`), o limite de 1024 caracteres (coluna `varchar(1024)`) e a unicidade com o bucket. A organização física por purpose fica na factory e não em uma constraint PostgreSQL.
