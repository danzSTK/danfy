---
area: assets
type: concept
status: current
related:
  - ./asset.md
  - ../flows/delete-asset.md
  - ../flows/reconcile-assets.md
  - ../decisions/asynchronous-deletion-via-reconciler.md
---

# Asset Status

O status de um asset representa a situação persistida do registro no PostgreSQL em relação aos seus bytes físicos no Object Storage (Cloudflare R2).

Ele separa de forma estrita a **disponibilidade de negócio** (se o arquivo pode ser consumido pela aplicação) da **disponibilidade de infraestrutura** (se os bytes já foram alocados ou desalocados no bucket).

---

## 1. Dicionário de Estados

| Status | Significado de Negócio | Visibilidade para a API | Responsável pela Transição |
|:---|:---|:---|:---|
| `PENDING_UPLOAD` | Identidade, propósito e storage key foram reservados. Aguarda upload e confirmação dos bytes. | Oculto (exceto em fluxos de upload sob lock). Nos anexos de transação ocupa um dos 3 slots da galeria. | Use case de reserva / criação de asset |
| `READY` | Arquivo processado, validado e armazenado com sucesso. Metadados e checksum confirmados. | **Visível** (único estado utilizável em galerias e perfil) | Use case de confirmação / upload |
| `DELETE_PENDING` | O vínculo de negócio foi removido ou substituído. O asset aguarda desalocação física idempotente no storage. | **Oculto** (efeito imediato no domínio) | Use case de negócio consumidor (ex: exclusão da transação ou de um anexo) ou `DeleteAvatarAssetUseCase` |
| `DELETED` | A remoção física dos bytes no Cloudflare R2 foi confirmada com sucesso (ou o objeto já não existia). Linha retida para auditoria e integridade. | Oculto | `AssetReconcilerService` no Worker ou `DeleteAvatarAssetUseCase` |
| `FAILED` | O upload inicial falhou, a finalização no banco falhou ou o upload expirou por inatividade. Terminal para o upload: só pode seguir para `DELETE_PENDING`. | Oculto | Use case de upload ou `AssetReconcilerService` (timeout) |

---

## 2. Diagrama de Transições de Estado

```mermaid
stateDiagram-v2
    [*] --> PENDING_UPLOAD: Reserva de ID e Storage Key

    PENDING_UPLOAD --> READY: Upload e validação concluídos (markReady)
    PENDING_UPLOAD --> FAILED: Falha antes do upload ou Timeout > 2h (markFailed)
    PENDING_UPLOAD --> DELETE_PENDING: Descarte após envio parcial/concorrente ao R2 (discardUploadedPendingAsset: markFailed + markDeletePending)

    READY --> READY: Otimização do objeto (applyOptimization)
    READY --> DELETE_PENDING: Entidade desvinculada / excluída (markDeletePending)
    FAILED --> DELETE_PENDING: Descarte de registro falho (markDeletePending)

    DELETE_PENDING --> DELETE_PENDING: Falha temporária R2 (delete_attempts++, nova tentativa no ciclo seguinte)
    DELETE_PENDING --> DELETE_PENDING: 5 falhas consecutivas (quarantine = true)

    DELETE_PENDING --> DELETED: Objeto apagado no R2 / 404 confirmado (markDeleted)

    DELETED --> DELETE_PENDING: Limpeza pós-otimização falhou (recordDeleteFailure)
    DELETED --> [*]: Registro retido para auditoria
```

---

## 3. Comportamento Operacional dos Estados

### 3.1. `DELETE_PENDING` — Desacoplamento entre Negócio e Storage
Quando uma transação financeira ou um anexo é excluído, o status do asset muda para `DELETE_PENDING` **na mesma transação do banco**.
- Para o usuário final, a exclusão é imediata: a query da API não lista mais o anexo;
- Para o storage, a exclusão é eventual: o worker limpa os bytes de 30 a 90 segundos depois;
- Isso impede que instabilidades de rede ou lentidão no Cloudflare R2 afetem o tempo de resposta ou a disponibilidade da API HTTP.

O avatar segue outro caminho: trocar ou remover o avatar grava um evento na outbox e o consumidor (`DeleteAvatarAssetUseCase`) marca `DELETE_PENDING`, remove o objeto e marca `DELETED`. Se ele falhar depois de marcar `DELETE_PENDING`, o reconciliador conclui a remoção. Veja [Delete asset](../flows/delete-asset.md).

### 3.2. Quarentena em `DELETE_PENDING`
Se a chamada ao Cloudflare R2 falhar repetidamente (ex.: credenciais corrompidas, erro 403, indisponibilidade prolongada), o asset **não muda para `FAILED`** (pois `FAILED` é reservado para falhas de upload inicial).
- O asset permanece em `DELETE_PENDING`, mas recebe `metadata.quarantine = true` ao atingir 5 tentativas (`ASSET_MAX_DELETE_ATTEMPTS`);
- Registros em quarentena são ignorados pelo poller automático do reconciliador, evitando tempestades de chamadas à API do R2 e vazamento de CPU no Worker;
- A entrada em quarentena gera o log `ASSET_DELETE_QUARANTINED` e um alerta operacional crítico;
- Não há rotina que retire o asset da quarentena: a resolução é feita por inspeção operacional.

### 3.3. Expiração de `PENDING_UPLOAD` (Uploads Zumbis)
Se um cliente inicia um upload e perde a conexão ou fecha a aba antes de enviar os bytes ao R2:
- O asset ficaria indefinidamente em `PENDING_UPLOAD`, travando limites lógicos de slots (como os 3 anexos por transaction);
- O reconciliador localiza registros em `PENDING_UPLOAD` com mais de 2 horas de inatividade, executa `deleteObject` idempotente no R2 (para limpar eventuais bytes órfãos de uma queda entre upload e confirmação) e então executa `markFailed('UPLOAD_TIMEOUT')`;
- Se a remoção no R2 falhar, o asset continua em `PENDING_UPLOAD` e é tentado de novo no ciclo seguinte;
- O estado `FAILED` libera a cota para novas tentativas legítimas: o próximo upload de anexo descarta os vínculos de assets `FAILED`, `DELETE_PENDING` e `DELETED`.

### 3.4. `failure_code` De Assets `FAILED`

`failure_code` classifica a falha operacional. Ele só existe em assets `FAILED` e é limpo ao passar para `DELETE_PENDING`.

| Código | Origem |
|:---|:---|
| `STORAGE_UPLOAD_FAILED` | falha do envio ao storage sem código mais específico |
| `TRANSACTION_DELETED` | a transação foi excluída durante o upload do anexo |
| `UPLOAD_TIMEOUT` | upload abandonado por mais de 2 horas, expirado pelo reconciliador |
| `OBJECT_STORAGE_*` / `PRIVATE_URL_UNAVAILABLE` | código do `ObjectStorageError` que causou a falha do envio |
| `DATABASE_FINALIZATION_FAILED` | avatar enviado ao R2, mas a transação que o ativa no banco falhou |
