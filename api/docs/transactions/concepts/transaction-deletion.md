---
area: transactions
type: concept
status: current
related:
  - ./transaction.md
  - ./transaction-status.md
  - ../decisions/transactions-can-be-deleted.md
  - ../flows/delete-transaction.md
  - ../reference/invariants.md
---

# Transaction Deletion

Transaction deletion representa a exclusão de um lançamento financeiro do histórico ativo do usuário.

No produto, o comportamento deve ser chamado de delete.

Transactions não devem ter conceito de archive.

## Objetivo

Permitir que o usuário corrija lançamentos criados por engano, duplicados ou registrados com dados errados.

Como o app é de finanças pessoais, o usuário deve ter liberdade para excluir lançamentos manuais quando necessário.

## Delete Não É Archive

Archive faz sentido para cadastros que deixam de ser usados, como account e category.

Transaction é diferente.

Ela representa o próprio histórico financeiro.

Arquivar uma transaction criaria ambiguidade:

- ainda afeta saldo?
- ainda aparece em relatórios?
- ainda aparece em histórico?
- some apenas da tela principal?

Por isso, transaction não é arquivada: não existe rota nem campo de arquivamento.

## Comportamento De Produto

Quando uma transaction é excluída, ela deixa de participar das leituras comuns do sistema.

Regra:

- não aparece em listagens comuns;
- não afeta saldo atual;
- não afeta saldo previsto;
- não aparece como pendência;
- não entra em relatórios comuns.

## Implementação Interna

O comportamento de produto é delete.

A implementação usa soft delete: preenche `deleted_at` e todas as leituras e cálculos ignoram linhas com `deleted_at` preenchido.

Mesmo com soft delete, a transaction excluída é tratada como removida do histórico ativo do usuário. Excluir de novo uma transaction já excluída responde `404 TRANSACTION_NOT_FOUND`.

Na mesma transação de banco, o delete também:

- marca os assets dos anexos ativos como `DELETE_PENDING` (a remoção física no storage é do reconciliador de assets);
- faz soft delete da nota fiscal ativa vinculada, se houver ([Fiscal notes](../../fiscal-notes/README.md)).

## Transactions Efetivadas

Transactions `EFFECTIVE` podem ser excluídas.

Ao excluir uma transaction efetivada, seus efeitos saem dos cálculos.

Isso pode alterar:

- saldo atual;
- relatórios;
- histórico financeiro;
- projeções derivadas.

## Transactions Pendentes

Transactions `PENDING` podem ser excluídas.

Ao excluir uma transaction pendente, ela deixa de afetar projeções, pendências e saldos previstos.

Como pendência não afeta saldo atual, excluir uma pendência não deve alterar saldo atual.

## Transferências

Transactions `TRANSFER` não podem ser deletadas, pendentes ou efetivadas: o domínio lança `TRANSACTION_CANNOT_DELETE_TRANSFER` (`409`) e a constraint `CHK_transactions_transfer_not_deleted` bloqueia no banco.

Uma transferência representa uma movimentação entre accounts próprias.

Se o usuário quiser desfazer uma transferência, deve registrar uma nova transferência no sentido contrário.

Exemplo:

- transferência original: account A -> account B;
- correção: nova transferência account B -> account A.

Isso preserva histórico e evita apagar uma movimentação interna já realizada.

## Recorrência

Não existe recorrência em transactions. Excluir remove apenas o lançamento indicado.

## Regra Central

Transaction pode ser excluída para corrigir o histórico ativo do usuário.

Transaction não é arquivada.

Transferência não deve ser deletada; deve ser revertida por nova transferência.
