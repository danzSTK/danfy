---
area: assets
type: concept
status: current
related:
  - ./asset.md
  - ./storage-key.md
---

# Asset Purpose

`purpose` é uma chave estável que explica para qual função do produto um asset foi criado.

## Catálogo Atual

| Purpose | Significado |
| --- | --- |
| `USER_AVATAR` | Imagem pública de perfil pertencente a um usuário. |
| `TRANSACTION_ATTACHMENT` | Comprovante privado (recibo, cupom ou nota) vinculado a uma transação financeira. |

| Purpose | Bucket | Storage key | Módulo consumidor |
| --- | --- | --- | --- |
| `USER_AVATAR` | público (`R2_PUBLIC_BUCKET_NAME`) | `users/{userId}/avatars/{assetId}.webp` | `users` (`users.avatar_asset_id`) |
| `TRANSACTION_ATTACHMENT` | privado (`R2_PRIVATE_BUCKET_NAME`) | `users/{userId}/transaction-attachments/{assetId}` | `transactions` (`transaction_attachments.asset_id`) |

O catálogo existe no enum `AssetPurpose` e na constraint `CHK_assets_purpose`. Os dois lugares precisam andar juntos.

Purpose não é MIME type, nome de pasta nem descrição livre enviada pelo frontend. Um novo valor deve representar uma nova finalidade real e entrar explicitamente no catálogo do domínio.

O purpose orienta a policy de geração da key (`AssetStorageKeyFactory`). Ele não faz a entidade `Asset` conhecer todos os formatos de caminho.

## O Que Não É Asset

Logos de templates institucionais de conta não usam esta tabela. São objetos globais da plataforma, gravados no bucket público, e o `account_template` guarda somente a storage key relativa. Veja [Assets institucionais usam storage controlado pela Danfy](../../accounts/decisions/institutional-template-assets-use-controlled-storage.md).
