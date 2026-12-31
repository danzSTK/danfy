---
area: assets
type: flow
status: current
related:
  - ../concepts/asset-status.md
  - ../concepts/asset-metadata.md
  - ./register-asset.md
  - ./reconcile-assets.md
---

# Confirm Asset Upload

Confirma que o objeto final foi armazenado com sucesso.

## Fluxo

1. O consumidor processa e valida o arquivo antes de reservar o asset (avatar: normalização para WebP; anexo: validação de tipo, tamanho e dimensões).
2. Object Storage confirma o envio para `bucket + key`.
3. Em uma transação PostgreSQL, `Asset.markReady` grava `contentType`, `sizeBytes`, checksum SHA-256 e metadata, muda o status de `PENDING_UPLOAD` para `READY` e persiste `ready_at`.
   - Avatar: a mesma transação aponta `users.avatar_asset_id` para o novo asset e grava o evento de substituição na outbox.
   - Anexo: a mesma transação revalida, com lock, que a transação financeira ainda existe e aceita anexos.

Somente assets `READY` podem ser usados como referência ativa por outro módulo.

## Otimização De Anexos

Depois de confirmado, cada anexo de transação gera um job BullMQ na fila `transaction-attachments-optimization`. O processador baixa o objeto, reencoda como WebP (rotação por EXIF, lado máximo de 2560 px, qualidade 80) e sobrescreve a mesma key. `Asset.applyOptimization` atualiza `contentType`, tamanho, checksum e metadata sem mudar o status. A falha ao enfileirar só gera log: o anexo continua utilizável com o objeto original.

Se o asset sair de `READY` durante a otimização, o processador aborta a atualização e remove o objeto sobrescrito, para que um objeto já excluído não reapareça.

## Falhas

| Falha | Resultado |
|:---|:---|
| Envio ao R2 falha (avatar) | asset `FAILED` com o código do erro de storage; o avatar atual não muda |
| Envio ao R2 falha (anexos) | vínculos do lote removidos; assets não enviados vão a `FAILED`; assets com envio tentado são descartados (`FAILED` seguido de `DELETE_PENDING`) para o reconciliador limpar o objeto |
| Transação no banco falha depois do envio (avatar) | o objeto é removido e o asset vai a `FAILED` com `DATABASE_FINALIZATION_FAILED`; se a remoção falhar, o asset fica em `PENDING_UPLOAD` até o reconciliador expirá-lo |
| Transação financeira excluída durante o upload (anexos) | vínculos removidos e assets descartados com `TRANSACTION_DELETED` |

Os códigos de falha estão em [Asset status](../concepts/asset-status.md#34-failure_code-de-assets-failed).
