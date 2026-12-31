---
area: assets
type: concept
status: current
related:
  - ./asset.md
  - ../reference/schema.md
---

# Asset Metadata

Metadata guarda propriedades técnicas confirmadas sobre o objeto final e o estado operacional da remoção física.

Para imagens (`width`, `height` e `format`):

```json
{
  "width": 512,
  "height": 512,
  "format": "webp"
}
```

Isso evita baixar ou decodificar novamente um objeto apenas para descobrir dimensões ou formato. A otimização de anexos de transação (`applyOptimization`) atualiza essas chaves quando reescreve o objeto como WebP.

Enquanto o asset está em `DELETE_PENDING`, o reconciliador registra o andamento das tentativas de remoção:

| Chave | Conteúdo |
| --- | --- |
| `delete_attempts` | número de falhas consecutivas ao remover o objeto |
| `last_delete_error` | mensagem do erro da última falha |
| `last_delete_attempt_at` | instante (ISO 8601) da última falha |
| `quarantine` | `true` quando `delete_attempts` chega a 5 |

Ao chegar em `DELETED`, essas chaves são descartadas e só `width`, `height` e `format` permanecem.

Metadata não deve armazenar:

- regra de negócio;
- dados arbitrários enviados pelo cliente;
- resposta completa do SDK;
- stack trace;
- URL pública.

Campos consultados frequentemente ou necessários a constraints devem virar colunas explícitas em vez de crescer indefinidamente dentro do JSONB.
