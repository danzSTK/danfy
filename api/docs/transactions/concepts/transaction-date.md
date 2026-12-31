---
area: transactions
type: concept
status: current
related:
  - ./transaction.md
  - ./transaction-status.md
  - ../../platform/dates-and-times/dates-and-times.md
---

# Transaction Date

Transaction date representa as datas financeiras relevantes de uma transaction.

Uma transaction separa a data financeira do lançamento do momento em que ele foi efetivado.

## Objetivo

O objetivo é diferenciar previsão, competência financeira e realização real.

Uma transaction pode ser planejada para uma data, mas acontecer em outra.

Exemplo:

O usuário cadastrou uma conta para o dia 15, mas pagou no dia 3.

Nesse caso:

- a data financeira planejada era dia 15;
- a efetivação aconteceu dia 3.

## `date`

`date` representa a data financeira principal da transaction.

Ela indica quando o lançamento aconteceu ou quando está previsto para acontecer.

`date` é um `DateOnly`: uma data civil no formato `YYYY-MM-DD`, sem hora e sem timezone.

Ela não deve ser convertida para `Date` JavaScript dentro da aplicação. `2026-06-28` significa o dia `2026-06-28`, não o instante `2026-06-28T00:00:00.000Z`.

Exemplos:

- data da compra;
- data do pagamento previsto;
- data do recebimento previsto;
- data da transferência planejada;
- data usada para ordenar o lançamento no histórico financeiro.

## `effectiveAt`

`effectiveAt` representa quando a transaction foi efetivada.

Ela indica quando o lançamento deixou de ser previsão e passou a ser realidade financeira.

`effectiveAt` é um `Instant`: um momento exato no tempo, salvo como `timestamptz` e exposto como ISO UTC.

Regra:

- transaction `PENDING` deve ter `effectiveAt` vazio;
- transaction `EFFECTIVE` deve ter `effectiveAt` preenchido;
- ao confirmar uma transaction pendente, o sistema deve preencher `effectiveAt`;
- uma transaction criada diretamente como efetivada já nasce com `effectiveAt`.

`effectiveAt` é sempre o instante em que o servidor registrou a efetivação (criação ou confirmação). Ele não é derivado de `date` e não pode ser enviado pelo cliente.

## Diferença Entre `date` E `effectiveAt`

`date` responde:

“Qual é a data financeira desse lançamento?”

`effectiveAt` responde:

“Quando esse lançamento foi confirmado como realizado?”

Em muitos casos, as duas datas serão iguais.

Exemplo:

O usuário pagou uma despesa hoje e cadastrou como já paga.

- `date`: hoje;
- `effectiveAt`: hoje.

Em outros casos, elas podem ser diferentes.

Exemplo:

O usuário cadastrou uma conta para o dia 15, mas pagou no dia 3.

- `date`: dia 15, se o usuário confirmar sem alterar a data, ou dia 3, se enviar `date` na confirmação;
- `effectiveAt`: dia 3.

## Confirmação De Pendência

Durante a confirmação de uma transaction pendente, o usuário pode ajustar a data financeira para refletir o que realmente aconteceu.

Exemplo:

Uma despesa estava prevista para o dia 15, mas foi paga no dia 3.

Na confirmação, o usuário pode enviar `date` com o dia 3 (`PATCH /transactions/:id/confirm`). Sem `date` no body, a data original é mantida.

O sistema não guarda a data planejada original separadamente: a transaction passa a refletir a realidade confirmada.

## Data Planejada Original

Não há campo para a data planejada original. Depois da confirmação com `date` alterada, o valor previsto deixa de existir.

Motivo:

- reduz complexidade;
- evita transformar transaction em histórico de alteração;
- atende o objetivo principal de refletir a realidade financeira atual.

## Schema

`transactions.date` é `date not null default CURRENT_DATE` e `transactions.effective_at` é `timestamptz` nulo. A constraint `CHK_transactions_effective_at_status` amarra `effective_at` ao status. Detalhes em [Schema](../reference/schema.md).

## Regra Central

Transaction tem duas datas conceituais:

- `date`: data financeira principal;
- `effectiveAt`: data/momento em que a transaction foi efetivada.

Transactions pendentes não possuem `effectiveAt`.

Transactions efetivadas devem possuir `effectiveAt`.
