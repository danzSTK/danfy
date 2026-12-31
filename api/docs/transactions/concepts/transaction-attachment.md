---
area: transactions
type: concept
status: current
related:
  - ../README.md
  - ../../assets/README.md
  - ../../storage/README.md
  - ../decisions/private-bucket-and-presigned-urls.md
  - ../decisions/attachment-limits-and-types.md
  - ../flows/add-transaction-attachment.md
  - ../flows/delete-transaction-attachment.md
  - ../../integrations/transactions/README.md
---

# Transaction Attachment

Transaction Attachment é o conceito que representa a associação de um comprovante financeiro (recibo, cupom fiscal, nota fiscal ou comprovante de pagamento) a uma transação financeira.

## Separação em Três Camadas

A arquitetura adota uma separação rigorosa de responsabilidades entre três entidades:

1. **`Transaction` (Domínio Financeiro):**
   - Agregado raiz da transação (`INCOME` ou `EXPENSE`).
   - Não conhece URLs, buckets, bytes físicos, resoluções ou metadados de imagem.
   - Contém apenas a contagem projetada de anexos ativos (`attachmentsCount`).

2. **`TransactionAttachment` (Associação e Galeria):**
   - Tabela associativa `transaction_attachments` com chave estrangeira para `transactions` (`ON DELETE CASCADE`) e `assets` (`ON DELETE RESTRICT`).
   - Mantém a propriedade ordinal `position` (0 a 2), que define a ordem visual dos comprovantes na galeria.
   - Garante que a transação possa ter até 3 comprovantes ordenados, sem acoplar a ordem visual ao asset físico.

3. **`Asset` (Módulo Assets / Object Storage):**
   - Controla o ciclo de vida do arquivo (`PENDING_UPLOAD`, `READY`, `DELETE_PENDING`, `DELETED`, `FAILED`).
   - Mantém metadados técnicos de armazenamento (`bucket`, `storageKey`, `contentType`, `sizeBytes`, `checksum`, `metadata`).
   - Fica isolado no bucket privado (`R2_PRIVATE_BUCKET_NAME`), protegido contra acesso público direto.

## Invariantes da Galeria

- **Capacidade Máxima:** Cada transação pode possuir no máximo 3 anexos ativos simultaneamente (`CHK_transaction_attachments_position` check `position >= 0 AND position <= 2`).
- **Unicidade de Vínculo:** Uma mesma transação não pode vincular o mesmo asset duas vezes (`UQ_transaction_attachments_transaction_asset`).
- **Unicidade de Posição:** Não podem existir duas imagens ocupando a mesma posição na galeria (`UQ_transaction_attachments_transaction_position`).
- **Reordenação Atômica:** A troca de posições é realizada em transação PostgreSQL, sem alterar storage keys ou dados físicos no R2.

## Operações

Todas sob `/transactions/:id/attachments`, autenticadas e restritas a transações do usuário (transação inexistente, deletada ou de outro usuário responde `404 TRANSACTION_NOT_FOUND`):

- `GET`: lista os anexos cujo asset está `READY`, ordenados por `position`, cada um com Presigned URL de leitura (`url`, `expiresAt`, `cacheMaxAgeSeconds`);
- `POST` (multipart, campo `files`, 1 a 3 arquivos): [Add transaction attachments](../flows/add-transaction-attachment.md);
- `DELETE /:attachmentId`: [Delete transaction attachments](../flows/delete-transaction-attachment.md);
- `PATCH /positions`: reordena a galeria.

### Reordenação

O body é `{ "positions": [{ "id": "<attachmentId>", "position": <n> }] }` e deve listar **todos** os anexos da transação, sem repetir `id` nem `position`, com posições de `0` a `N-1` (N = quantidade de anexos). Lista vazia é rejeitada na validação do DTO (`400 VALIDATION_ERROR`); qualquer outra violação responde `400 INVALID_ATTACHMENT_POSITION`. Sucesso responde `204 No Content`. A operação roda sob lock da transação e a unicidade de posição é verificada só no fim do commit (`UQ_transaction_attachments_transaction_position` é `DEFERRABLE INITIALLY DEFERRED`), o que permite trocar duas posições de uma vez.

Contratos completos em [Transactions integration](../../integrations/transactions/README.md).
