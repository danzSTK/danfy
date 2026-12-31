---
area: transactions
type: concept
status: current
related:
  - ./transaction.md
  - ../../categories/decisions/categories.md
  - ../../accounts/decisions/transfers-are-neutral.md
---

# Transaction Type

Transaction type representa a natureza financeira do lançamento.

Ele ajuda o domínio a decidir como uma transaction deve ser interpretada no histórico financeiro.

O type não existe para explicar a tela ou a forma de pagamento. Ele existe para definir a semântica principal do lançamento.

## Objetivo

O objetivo do transaction type é responder:

- isso é uma entrada de dinheiro?
- isso é uma saída de dinheiro?
- isso é uma movimentação interna entre accounts?
- isso é uma correção técnica de saldo?

## Imutável Depois Da Criação

O type é definido na criação e nunca muda. `PATCH /transactions/:id` e `PATCH /transactions/:id/confirm` não aceitam `type` (`400 VALIDATION_ERROR`).

Motivo: a category pertence a um type; trocar o type deixava a transaction com category incompatível, e anexos, nota fiscal e destino de transferência dependem do type.

Quem escolheu o type errado exclui a transaction e cria outra. `TRANSFER` não pode ser excluída: corrija com uma transferência reversa. Veja [Transactions can be deleted](../decisions/transactions-can-be-deleted.md).

## Tipos

### `INCOME`

Representa entrada de dinheiro.

Exemplos:

- salário;
- pix recebido;
- venda;
- rendimento recebido;
- reembolso enquanto a regra própria de estorno não existir.

Regra:

- aumenta o saldo da account quando a transaction estiver efetivada;
- pode entrar em relatórios de receita;
- deve usar category compatível com receita.

### `EXPENSE`

Representa saída de dinheiro.

Exemplos:

- mercado;
- aluguel;
- transporte;
- assinatura;
- boleto pago;
- pix enviado.

Regra:

- diminui o saldo da account quando a transaction estiver efetivada;
- pode entrar em relatórios de despesa;
- deve usar category compatível com despesa.

### `TRANSFER`

Representa movimentação entre accounts do próprio usuário.

Exemplos:

- transferência da account banco para account carteira;
- saque de banco para dinheiro físico;
- movimentação entre duas accounts próprias.

Regra:

- não é receita;
- não é despesa;
- não altera o resultado financeiro total do usuário;
- pode alterar o saldo das accounts envolvidas (`accountId` é a origem e `destinationAccountId` é o destino, na mesma linha);
- deve ser neutra em relatórios de receita e despesa.

A regra principal de transferência também existe em [Transfers are neutral](../../accounts/decisions/transfers-are-neutral.md).

### `ADJUSTMENT`

Representa correção técnica de saldo.

Exemplos:

- corrigir saldo depois de erro de cadastro;
- ajustar divergência entre saldo do app e saldo real;
- registrar correção depois que a account já possui movimentações.

Regra:

- não é receita comum;
- não é despesa comum;
- deve existir para preservar histórico de correções;
- deve usar semântica técnica de ajuste;
- aumenta ou diminui saldo conforme `direction` (`INCREASE` ou `DECREASE`), campo exclusivo deste type.

Pode ser criado manualmente (`POST /transactions` com `direction` e `description`) ou por reajuste automático de saldo ([Balance adjustment](../flows/balance-adjustment.md)).

## Relação Com Category

Transaction type e category não são a mesma coisa.

O type define o comportamento financeiro principal da transaction.

A category classifica o motivo financeiro do lançamento.

Exemplo:

Uma transaction `EXPENSE` pode usar category `Alimentação`.

Uma transaction `INCOME` pode usar category `Salário`.

Uma transaction `TRANSFER` usa a category técnica de transferência, resolvida pelo backend.

Uma transaction `ADJUSTMENT` usa a category técnica de ajuste, resolvida pelo backend.

`INCOME` e `EXPENSE` exigem `categoryId` de uma category gerenciável do mesmo type. O backend rejeita combinações incompatíveis (`TRANSACTION_CATEGORY_INCOMPATIBLE`).

## O Que Type Não É

Transaction type não deve representar:

- banco;
- account;
- categoria visual;
- recorrência;
- forma de pagamento;
- fatura;
- parcela;
- comprovante;
- relatório.

Essas coisas pertencem a outros conceitos ou módulos.

## Fora Do Escopo

Os seguintes casos não são types de transaction:

- `CREDIT_CARD`;
- `INSTALLMENT`;
- `INVOICE_PAYMENT`;
- `REFUND`;
- `INVESTMENT`.

Motivo:

Esses casos precisam de regras próprias antes de entrarem no núcleo de transactions.

Cartão de crédito precisa de fatura, fechamento, vencimento, pagamento e parcelamento.

Recorrência seria uma regra que gera transactions, não um type de transaction.

Reembolso é registrado como `INCOME` enquanto não houver regra de estorno.

`INVESTMENT` existe como type de category, mas não afeta o comportamento de transaction.

## Regra Central

Transaction type é pequeno e estável.

O domínio tem:

- `INCOME`;
- `EXPENSE`;
- `TRANSFER`;
- `ADJUSTMENT`.

Novos tipos só entram quando houver regra de negócio clara para eles.
