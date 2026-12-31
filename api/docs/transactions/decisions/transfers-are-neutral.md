---
area: transactions
type: decision
status: current
related:
  - ../concepts/transaction-type.md
  - ../../accounts/decisions/transfers-are-neutral.md
  - ../../accounts/flows/transfer-between-accounts.md
---

# Transfers Are Neutral

## Decisão

Transferências entre accounts do próprio usuário não contam como receita nem despesa.

No domínio de transactions, uma transferência é representada com type `TRANSFER`.

## Contexto

Uma transferência representa movimentação interna de dinheiro.

Exemplos:

- mover dinheiro da account banco para account carteira;
- sacar dinheiro da conta bancária para dinheiro físico;
- mover dinheiro entre duas accounts próprias;
- enviar dinheiro de uma account principal para uma account separada de reserva.

Mesmo que o dinheiro saia de uma account e entre em outra, o usuário não ficou mais rico nem mais pobre por causa da transferência.

## Motivos

- Não altera o total financeiro do usuário.
- Representa deslocamento interno entre accounts.
- Não deve entrar em relatórios comuns de receita ou despesa.
- Evita falsa receita na account de destino.
- Evita falsa despesa na account de origem.
- Mantém relatórios de consumo e renda mais corretos.

## Relação Com Accounts

A regra principal de transferência pertence ao fluxo entre accounts.

Este arquivo registra apenas como transactions devem respeitar essa decisão no histórico financeiro.

Documentação relacionada:

- [Accounts transfers are neutral](../../accounts/decisions/transfers-are-neutral.md)
- [Transfer between accounts](../../accounts/flows/transfer-between-accounts.md)

## Impacto No Saldo

Uma transferência efetivada pode alterar o saldo das accounts envolvidas.

Regra:

- diminui saldo da account de origem;
- aumenta saldo da account de destino;
- não altera o total financeiro agregado do usuário.

Exemplo:

O usuário transfere R$ 100 da account banco para a account carteira.

Resultado:

```text
account banco: -100
account carteira: +100
total do usuário: 0
```

## Impacto Em Relatórios

Transferência não deve entrar como receita.

Transferência não deve entrar como despesa.

Ela pode aparecer em relatórios ou listagens específicas de movimentações internas, mas não em relatórios comuns de renda, gastos ou resultado financeiro.

## Categoria Técnica

Uma transaction `TRANSFER` usa a category técnica `TRANSFER`, resolvida pelo backend; o cliente não envia `categoryId`.

Essa category não é tratada como categoria comum de receita ou despesa.

## Taxas Em Transferência

Se uma transferência tiver taxa, a taxa não deve ser embutida na transferência principal.

A taxa deve ser registrada como uma transaction `EXPENSE` separada. O sistema não cria nem exige essa transaction; a regra é orientação de uso.

Exemplo:

Transferência de R$ 1.000 com taxa de R$ 5.

Resultado conceitual:

- transaction `TRANSFER` de R$ 1.000;
- transaction `EXPENSE` de R$ 5 na category de taxas.

Isso mantém a transferência neutra e registra corretamente o gasto real.

## Regra Técnica

Uma transferência é uma única linha em `transactions`, com `account_id` (origem) e `destination_account_id` (destino). Por ser uma linha só, ela é persistida de forma atômica: ou origem e destino mudam juntos, ou nada muda.

O banco garante (`CHK_transactions_transfer_destination`) que `TRANSFER` tem destino diferente da origem e que os demais types não têm destino. O backend valida que as duas accounts pertencem ao usuário e não estão arquivadas, e aplica o limite de volume às duas ([Amount and volume limits](./amount-and-volume-limits.md)).

Transferência pode ser criada como `PENDING` ou `EFFECTIVE`, como os demais types, e não pode ser deletada ([Transactions can be deleted](./transactions-can-be-deleted.md)).

## Regra Central

Transferência movimenta dinheiro entre accounts próprias.

Ela altera saldos individuais, mas não cria renda nem gasto.
