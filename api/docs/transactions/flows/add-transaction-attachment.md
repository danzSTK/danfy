---
area: transactions
type: flow
status: current
related:
  - ../README.md
  - ../concepts/transaction-attachment.md
  - ./delete-transaction-attachment.md
  - ../decisions/attachment-limits-and-types.md
  - ../decisions/private-bucket-and-presigned-urls.md
  - ../../assets/concepts/asset-status.md
  - ../../storage/README.md
---

# Fluxo: Adicionar Anexos à Transação (Upload e Otimização)

Este documento descreve o fluxo síncrono e assíncrono de upload, persistência e otimização de comprovantes anexados a transações financeiras.

## Diagrama de Sequência

```text
Cliente                  API (AddUseCase)              PostgreSQL            R2 Privado          Worker (BullMQ)
   |                             |                          |                    |                      |
   |-- POST /:id/attachments --->|                          |                    |                      |
   |   (multipart 1 a 3 files)   |-- Validação Síncrona --->|                    |                      |
   |                             |   (magic bytes, 5MB, 60MP)                    |                      |
   |                             |                          |                    |                      |
   |                             |-- BEGIN ---------------->|                    |                      |
   |                             |   SELECT FOR UPDATE tx   |                    |                      |
   |                             |   Valida type & limits   |                    |                      |
   |                             |   Cria Assets PENDING    |                    |                      |
   |                             |   Cria Attachments pos   |                    |                      |
   |                             |-- COMMIT --------------->|                    |                      |
   |                             |                          |                    |                      |
   |                             |-- putObject (original) ---------------------->|                      |
   |                             |                          |                    |                      |
   |                             |-- BEGIN ---------------->|                    |                      |
   |                             |   SELECT FOR UPDATE tx   |                    |                      |
   |                             |   markReady(assets)      |                    |                      |
   |                             |-- COMMIT --------------->|                    |                      |
   |                             |                          |                    |                      |
   |                             |-- Enfileira BullMQ ------------------------------------------------->|
   |                             |                          |                    |                      |
   |                             |-- buildSignedReadUrl --->|                    |                      |
   |                             |   (300s expiração)       |                    |                      |
   |<- 201 Created --------------|                          |                    |                      |
   |   [attachment com URL]      |                          |                    |                      |
   |                             |                          |                    |                      |
   |                             |                          |                    |   getObject(orig) <--|
   |                             |                          |                    |   Sharp 2560x2560    |
   |                             |                          |                    |   putObject(webp) -->|
   |                             |                          |   UPDATE lock a <--|                      |
   |                             |                          |   (se status READY)|                      |
```

## Etapas do Processamento

### 1. Validação Síncrona na Borda (API)
- Pelo menos 1 e no máximo 3 arquivos por lote (campo multipart `files`); sem arquivos, a resposta é `400`;
- Inspeciona magic bytes via `file-type` (somente `image/png`, `image/jpeg` e `image/webp`);
- Valida tamanho máximo de 5 MB por arquivo;
- Inspeciona dimensões com Sharp (`width * height <= 60_000_000` pixels).

### 2. Reserva Transacional Curta (PostgreSQL)
- Adquire lock pessimista (`SELECT FOR UPDATE`) na transação;
- Valida tipo (`INCOME` ou `EXPENSE`) e que a transação não está deletada;
- Expurga vínculos antigos cujos assets não estão mais ativos (`FAILED`, `DELETE_PENDING` ou `DELETED`) para liberar slots;
- Valida que `activeCount + files.length <= 3`;
- Gera `Asset` com status `PENDING_UPLOAD` no bucket privado;
- Gera `TransactionAttachment` com posições ordinais disponíveis (0, 1, 2);
- Salva no banco e faz commit liberando o lock imediatamente.

### 3. Upload Físico ao Cloudflare R2 (com Compensação de Lote)
- Executa fora do lock do banco para não segurar conexões durante transferências de rede;
- Grava o arquivo original na storage key definitiva: `users/{userId}/transaction-attachments/{assetId}`;
- Aplica header `Cache-Control: private, max-age=300`;
- Se algum arquivo do lote falhar durante o `putObject`, a compensação transacional remove todos os vínculos `transaction_attachments` reservados no lote, move os assets já enviados/tentados para `DELETE_PENDING` via `discardUploadedPendingAsset` (para limpeza pelo reconciliador) e marca os ainda não enviados como `FAILED`.

### 4. Confirmação Transacional (`markReady`)
- Adquire lock curto novamente na transação;
- Se a transação tiver sido deletada ou convertida para tipo incompatível durante o upload:
  - Remove os vínculos `transaction_attachments` do lote;
  - Move os assets enviados para `DELETE_PENDING` via `discardUploadedPendingAsset(TRANSACTION_DELETED)`;
  - Rejeita a requisição com 404 (se deletada) ou 409 (se tipo incompatível), delegando a limpeza física ao `AssetReconcilerService`;
- Se ativa e elegível:
  - Invoca `asset.markReady(...)` registrando metadados, checksum SHA-256 e tamanho original;
  - Depois do commit, enfileira um job de otimização por arquivo na fila BullMQ `transaction-attachments-optimization`. Falha ao enfileirar é apenas registrada em log: o upload não falha e o original continua válido, sem otimização.

### 5. Resposta com Presigned URLs
- Gera Presigned URL via `@aws-sdk/s3-request-presigner` com expiração de 300 segundos;
- Retorna HTTP 201 com array de anexos (`object = transaction_attachment.item`) contendo `id`, `assetId`, `position`, `contentType`, `sizeBytes`, `url`, `expiresAt` e `cacheMaxAgeSeconds = 240`. `contentType` e `sizeBytes` são os do arquivo enviado, antes da otimização.

### 6. Otimização Assíncrona no Worker (Best-Effort)
- O processor BullMQ, executado no processo `worker` (`concurrency: 1`), consome a mensagem `{ assetId, userId }`;
- Valida se o asset continua em `READY`. Se tiver mudado para `DELETE_PENDING` ou `DELETED`, aborta imediatamente;
- Baixa o original via `getObject`;
- Processa no Sharp: rotação por EXIF, redimensionamento proporcional cabendo em 2560x2560 sem ampliação, conversão para WebP qualidade 80;
- Sobrescreve o objeto no R2 na mesma key;
- Sob lock pessimista no asset, verifica novamente se continua `READY`; se tiver sido movido para `DELETE_PENDING` ou `DELETED` durante o processamento, executa `deleteObject` compensatório no R2 para não recriar um arquivo excluído;
- Se ainda `READY`, atualiza `content_type = 'image/webp'`, novo checksum, novo tamanho e metadados no PostgreSQL.

## Erros

| Código | HTTP | Quando |
| --- | --- | --- |
| `TRANSACTION_ATTACHMENT_FILES_EMPTY` | `400` | Lista de arquivos vazia no use case. |
| `TRANSACTION_NOT_FOUND` | `404` | Transação inexistente, de outro usuário ou deletada (inclusive se deletada durante o upload). |
| `TRANSACTION_TYPE_DOES_NOT_SUPPORT_ATTACHMENTS` | `409` | Transação `TRANSFER` ou `ADJUSTMENT`. |
| `TRANSACTION_ATTACHMENT_LIMIT_EXCEEDED` | `409` | Anexos ativos mais os do lote passam de 3. |
| `PAYLOAD_TOO_LARGE` | `413` | Arquivo acima de 5 MB, barrado pelo parser do upload antes do use case. |
| `UNSUPPORTED_ATTACHMENT_FILE` | `415` | Magic bytes fora de PNG, JPEG ou WebP, ou imagem ilegível. |
| `ATTACHMENT_DIMENSIONS_EXCEEDED` | `422` | Mais de 60 MP. |

## Idempotência

Não há chave de idempotência: repetir o `POST` cria novos anexos, sujeitos ao limite de 3. O job de otimização só age sobre asset `READY`; se o asset já foi removido ou está em `DELETE_PENDING`, ele não grava nada.
