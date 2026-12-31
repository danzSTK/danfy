---
area: users
type: reference
status: open
related:
  - ../flows/update-user-avatar.md
  - ../flows/remove-user-avatar.md
  - ../../assets/flows/reconcile-assets.md
---

# Avatar Pending Work

## Implementado

- `PUT /users/me/avatar`;
- `DELETE /users/me/avatar` idempotente;
- `GET /users/me` expondo `avatarUrl` quando o avatar atual está `READY`;
- processamento JPEG/PNG/WebP para WebP `512x512`;
- persistência do ciclo de vida em `assets`;
- eventos `user.avatar.updated` e `user.avatar.removed` via outbox;
- remoção assíncrona e idempotente no Object Storage;
- reconciliação no worker de assets `DELETE_PENDING` (com quarentena e alerta crítico após 5 falhas) e de `PENDING_UPLOAD` abandonados há mais de 2 horas, que viram `FAILED` com o objeto apagado ([Reconcile assets](../../assets/flows/reconcile-assets.md)).

## Pendente

### Reconciliação

Ainda não existe rotina para:

- assets `FAILED` elegíveis para limpeza (as linhas permanecem na tabela);
- objetos órfãos no R2 sem referência válida no PostgreSQL (ver [Assets open questions](../../assets/reference/open-questions.md)).

### Testes De Integração

Não há cenário E2E ou de integração autenticado para upload, substituição e remoção de avatar. Esse teste precisa verificar banco, outbox e Object Storage sem depender apenas de mocks unitários. Hoje a cobertura é de testes unitários dos use cases, do processor de imagem e dos handlers.

### Operação

Não há métricas nem alertas para mensagens de avatar da outbox em `FAILED` ou `DEAD`, para falhas de compensação do upload nem para crescimento de assets pendentes. O único alerta operacional do fluxo é o de asset em quarentena no reconciliador.
