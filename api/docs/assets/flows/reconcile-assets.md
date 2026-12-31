---
area: assets
type: flow
status: current
related:
  - ../concepts/asset-status.md
  - ../decisions/asynchronous-deletion-via-reconciler.md
  - ./delete-asset.md
  - ../reference/invariants.md
---

# Reconcile Assets

O serviço `AssetReconcilerService` no Worker é o motor de execução contínua que mantém a consistência eventual entre a tabela `assets` no PostgreSQL e os objetos no Cloudflare R2.

Ele consome o índice parcial:

```sql
CREATE INDEX "idx_assets_status_updated_at"
ON "assets" ("status", "updated_at")
WHERE "status" IN ('PENDING_UPLOAD', 'DELETE_PENDING', 'FAILED');
```

---

## 1. Fluxo de Desalocação Física (`DELETE_PENDING`)

### 1.1. Gatilho e Agendamento
- **Frequência:** Executado a cada 60 segundos (`ASSET_RECONCILER_INTERVAL_MS`). Cada ciclo processa primeiro `DELETE_PENDING` e depois `PENDING_UPLOAD` abandonados, em lotes de até 50 itens (`ASSET_RECONCILER_BATCH_SIZE`).
- **Garantia de Não-Sobreposição:** Se um ciclo anterior ainda estiver em execução (`isRunning = true`), o novo ciclo é ignorado para não sobrecarregar I/O.
- **Dependência fora:** O ciclo não roda enquanto o monitor de dependências do worker marcar o PostgreSQL como indisponível. Se a própria varredura falhar (por exemplo, erro de consulta), o poller aplica backoff exponencial entre ciclos, limitado a `WORKER_POLLER_BACKOFF_MAX_MS` (padrão 60 s), e registra o início e a recuperação da falha.
- **Desligamento Seguro:** Em caso de `SIGTERM`, o reconciliador ativa `isDraining = true`, cancela o timer, não inicia novos itens e deixa terminar o item em curso antes de liberar o processo.

### 1.2. Passo a Passo do Ciclo
1. **Cálculo da Janela de Carência:** Define `cutoff = now() - 30 seconds`.
2. **Seleção com Concorrência Segura:**
   ```sql
   SELECT id, bucket, storage_key, metadata, status, updated_at
   FROM assets
   WHERE status = 'DELETE_PENDING'
     AND updated_at < :cutoff
     AND (metadata->>'quarantine' IS NULL OR metadata->>'quarantine' = 'false')
   ORDER BY updated_at ASC
   LIMIT 50
   FOR UPDATE SKIP LOCKED;
   ```
   *Nota:* Na transação curta de claim, os registros selecionados recebem `updated_at = now()` antes do `COMMIT` para liberar o lock do banco imediatamente antes do I/O no R2. Esse `updated_at` renovado reinicia a janela de carência do item.
3. **Desalocação Idempotente:** Para cada asset selecionado, chama `IObjectStorage.deleteObject({ bucket: asset.bucket, key: asset.storageKey })`.
4. **Resolução de Sucesso:**
   - Se o objeto foi excluído com sucesso ou se o R2 retornou que o arquivo não existe mais (404 / `NotFound`), a remoção é considerada concluída.
   - O asset executa `asset.markDeleted()` (preenchendo `deleted_at = now()`) e descarta de `metadata` as chaves de tentativas e quarentena, mantendo só `width`, `height` e `format`.
   - O registro é persistido no banco com `status = 'DELETED'`.
5. **Resolução de Falha:**
   - Se o R2 retornar erro de rede, timeout ou erro 5xx, o erro é capturado de forma isolada sem abortar o restante do lote.
   - Incrementa `metadata.delete_attempts = (metadata.delete_attempts || 0) + 1`.
   - Registra `metadata.last_delete_error = error.message` e `metadata.last_delete_attempt_at = now()`.
   - Atualiza `updated_at = now()`, empurrando o item para o final da fila de prioridade cronológica. Não há espera crescente por item: a nova tentativa ocorre no primeiro ciclo depois que a carência de 30s expira.
   - **Quarentena:** Se `delete_attempts >= 5` (`ASSET_MAX_DELETE_ATTEMPTS`), marca `metadata.quarantine = true`, emite log estruturado de nível `ERROR` (`[ASSET_DELETE_QUARANTINED]`) e um alerta operacional crítico (chave `worker:asset-reconciler:quarantine:{assetId}`), retirando o asset das próximas buscas automáticas.

---

## 2. Fluxo de Expiração de Uploads Abandonados (`PENDING_UPLOAD`)

### 2.1. Problema Mitigado
Quando um cliente HTTP inicia o processo de upload (reservando um asset no banco), mas aborta, fecha o navegador ou tem a conexão interrompida antes de enviar os bytes ao storage, o asset permaneceria indefinidamente em `PENDING_UPLOAD`.

Isso geraria:
- Linhas órfãs perpétuas no PostgreSQL;
- Ocupação indevida de slots de regras de negócio (como o limite de 3 anexos ativos por transação).

### 2.2. Passo a Passo da Expiração
1. **Cálculo de Inatividade:** Define `staleCutoff = now() - 2 hours` (`ASSET_RECONCILER_STALE_PENDING_MS`, padrão `7200000`).
2. **Seleção de Abandonados:**
   ```sql
   SELECT id, status, updated_at
   FROM assets
   WHERE status = 'PENDING_UPLOAD'
     AND updated_at < :staleCutoff
   ORDER BY updated_at ASC
   LIMIT 50
   FOR UPDATE SKIP LOCKED;
   ```
3. **Limpeza Idempotente e Transição Terminal:** Para cada asset localizado:
   - Executa `IObjectStorage.deleteObject({ bucket: asset.bucket, key: asset.storageKey })` para remover eventuais bytes órfãos que tenham chegado ao R2 antes de uma queda da API entre o upload e o `markReady()` (tratando `404`/`NotFound` como sucesso idempotente).
   - Se a remoção no R2 falhar por indisponibilidade transitória, o erro é registrado em log e o asset permanece em `PENDING_UPLOAD` para nova tentativa no ciclo seguinte.
   - Após confirmação da limpeza, executa `asset.markFailed('UPLOAD_TIMEOUT')` e persiste no banco com `status = 'FAILED'`, liberando as validações de limite de uploads ativos da entidade de negócio.

---

## 3. Matriz de Resiliência a Falhas

| Evento | Impacto na Aplicação | Recuperação pelo Reconciliador |
|:---|:---|:---|
| R2 fora do ar por 15 minutos | Nenhum impacto na API | O worker falha os itens, incrementa tentativas e retenta a cada ciclo; com 5 falhas seguidas o item vai para quarentena, mesmo que o R2 volte depois |
| Objeto deletado manualmente no R2 | Nenhum | O adapter trata 404 como sucesso idempotente e transiciona para `DELETED` |
| Queda repentina do container Worker | Nenhum | Graças ao `SKIP LOCKED`, o lock é liberado pelo PostgreSQL; o próximo ciclo ou container retoma os itens pendentes |
| Chave de acesso do R2 revogada | Alerta após 5 tentativas | Os assets entram em quarentena (`quarantine = true`) sem travar a CPU do worker nem inundar os logs |

---

## 4. Dívida Técnica — Escala Horizontal de Workers (Lease Explícito)

Na implementação atual (pensada para 1 instância de Worker), a reserva do lote durante a transação curta de claim é feita atualizando `updated_at = now()`, apoiando-se na janela de carência (`ASSET_RECONCILER_DELETE_GRACE_PERIOD_MS = 30s`).

- **Limitação sob múltiplos containers de Worker:** Esses 30 segundos funcionam como um *lease implícito* para o lote inteiro de 50 itens. Se a execução sequencial das 50 chamadas ao Cloudflare R2 ultrapassar 30 segundos (por exemplo, sob alta latência de rede), os últimos itens do lote ainda não atualizados para `DELETED` voltarão a ter `updated_at < now() - 30s` e poderão ser selecionados concorrentemente por um segundo container de Worker.
- **Por que é seguro hoje:** A topologia atual roda com 1 único container de Worker (protegido contra sobreposição por `isRunning`) e `deleteObject` é idempotente.
- **Evolução necessária para escala horizontal:** Antes de escalar horizontalmente para múltiplos containers de Worker, deve-se adotar o mesmo padrão de *lease explícito* utilizado em `outbox_messages`:
  1. Separar a idade do registro do controle de concorrência adicionando `locked_by` e `locked_until` (ou controle equivalente);
  2. Renovar periodicamente o lease (`leaseRenewIntervalMs`) enquanto o Worker estiver processando o lote.
