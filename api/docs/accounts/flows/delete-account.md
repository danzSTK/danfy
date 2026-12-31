---
area: accounts
type: flow
status: draft
related:
  - ../decisions/delete-only-without-movement.md
  - ./archive-account.md
---

# Delete Account

Não existe endpoint nem use case para deletar account. O caminho disponível é [arquivar](./archive-account.md).

## Regra Definida

Delete só deve ser permitido quando a account nunca teve:

- transação;
- agendamento;
- transferência;
- qualquer vínculo financeiro.

Após qualquer movimentação ou vínculo financeiro, a account não pode ser deletada e o caminho é arquivar.

## Motivação

Permitir apagar erro de criação recente sem comprometer integridade histórica.
