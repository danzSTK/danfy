---
area: assets
type: flow
status: current
related:
  - ../concepts/asset-status.md
  - ../decisions/retain-deleted-asset-records.md
  - ../decisions/asynchronous-deletion-via-reconciler.md
  - ./reconcile-assets.md
---

# Delete Asset

Remove um objeto que deixou de ser referenciado na aplicação.

## 1. Fluxo Canônico Desacoplado (Anexos De Transação)

Este é o padrão para módulos que não conhecem o storage:

1. **Ação de Negócio (API):** o módulo consumidor abre uma transação PostgreSQL, desvincula a referência e atualiza o asset para `DELETE_PENDING`. Hoje isso acontece quando `transactions` exclui uma transação (todos os anexos dela) e quando exclui um anexo individual (`DELETE /transactions/:id/attachments/:attachmentId`). Só assets `READY` ou `FAILED` podem passar para `DELETE_PENDING` (`canMarkDeletePending`).
2. **Efeito Imediato:** o asset deixa de ser retornado pelas consultas de leitura (que filtram `status = 'READY'`).
3. **Desalocação Física (Worker):** o `AssetReconcilerService` varre os registros em `DELETE_PENDING` que já ultrapassaram o grace period (30s).
4. **Chamada ao Storage:** executa `IObjectStorage.deleteObject({ bucket, key })` no Cloudflare R2 de forma idempotente (se o objeto já não existir, trata como sucesso).
5. **Conclusão de Ciclo:** o asset avança para `DELETED`, recebendo `deleted_at = now()`.

Se a chamada ao R2 falhar por erro de rede ou 5xx, o asset permanece em `DELETE_PENDING` e o contador `metadata.delete_attempts` é incrementado para nova tentativa no próximo ciclo. Ao atingir o teto de 5 tentativas, o asset é colocado em quarentena (`metadata.quarantine = true`).

Ao excluir um anexo individual, o vínculo em `transaction_attachments` é apagado na mesma transação e as posições restantes são reordenadas. Ao excluir a transação, os vínculos permanecem. Em ambos os casos, upload, exclusão e reordenação de anexos da mesma transação removem antes os vínculos cujo asset já não está `PENDING_UPLOAD` nem `READY`, o que libera os slots.

---

## 2. Fluxo Do Avatar De Usuário

Trocar ou remover o avatar não marca o asset antigo na transação HTTP. O módulo `users` grava um evento na Transactional Outbox junto com a mudança em `users.avatar_asset_id` (`UserAvatarUpdatedEvent` quando há troca, `UserAvatarRemovedEvent` na remoção):

1. O handler no Worker escuta o evento e aciona `DeleteAvatarAssetUseCase` (na troca, ignora o primeiro avatar e o caso em que o asset anterior é o atual).
2. O use case ignora assets inexistentes ou já `DELETED`, rejeita assets que não sejam `USER_AVATAR`, marca `DELETE_PENDING`, chama `deleteObject` e avança para `DELETED`.
3. Se o storage falhar, o asset fica em `DELETE_PENDING`, o erro é propagado (`suppressErrors: false`) para a outbox tentar de novo e o `AssetReconcilerService` atua como rede de segurança, garantindo que o asset não fique órfão.

Eventos: [user.avatar.updated](../../events/user-avatar-updated.md) e [user.avatar.removed](../../events/user-avatar-removed.md).
