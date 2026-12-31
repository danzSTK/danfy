---
area: assets
type: reference
status: current
related:
  - ../../database/schema.md
---

# Assets Schema

A referência completa de colunas, checks, índices e relacionamentos está em [Database schema](../../database/schema.md#assets).

## Resumo

- `assets.user_id` identifica ownership;
- `assets.purpose` aceita `USER_AVATAR` e `TRANSACTION_ATTACHMENT` (`CHK_assets_purpose`);
- `users.avatar_asset_id` identifica o avatar atual (único, `ON DELETE SET NULL`);
- `transaction_attachments.asset_id` liga cada anexo ao seu asset (`ON DELETE RESTRICT`);
- `(bucket, storage_key)` é único;
- índices operacionais apoiam busca por usuário e reconciliação por status (`idx_assets_status_updated_at` é parcial, sobre `PENDING_UPLOAD`, `DELETE_PENDING` e `FAILED`);
- `metadata` é JSONB técnico (veja [Asset metadata](../concepts/asset-metadata.md));
- `failure_code` é uma classificação operacional, não HTTP status.

## Checksum

`CHK_assets_checksum` valida apenas o formato contratado para SHA-256: 64 caracteres hexadecimais minúsculos. Ele não calcula o checksum nem consulta o R2.
