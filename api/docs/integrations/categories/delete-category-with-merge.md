---
area: categories
type: integration
status: current
endpoint: POST /categories/:id/delete-with-merge
---

# Delete Category With Merge

Move todas as transactions da categoria origem para outra categoria e deleta a origem.

```http
POST /categories/:id/delete-with-merge
```

## Body

```json
{
  "targetCategoryId": "0cc2f492-0f76-4df7-9c2d-170710951ab9"
}
```

## Regras

- origem e destino precisam pertencer ao usuário autenticado;
- origem não pode ser sistêmica ou técnica;
- **hierarquia:** se a categoria origem for uma categoria raiz e possuir qualquer subcategoria vinculada (ativa ou arquivada), a operação é bloqueada com `409 CATEGORY_HAS_SUBCATEGORIES`;
- destino precisa ser uma categoria ativa e gerenciável (pode ser outra categoria raiz ou outra subcategoria do mesmo `type`);
- uma subcategoria pode sofrer merge para qualquer categoria ativa compatível do mesmo `userId` e mesmo `type` — inclusive outra subcategoria, outra raiz ou a **própria categoria pai**;
- destino não pode ser a própria origem;
- destino precisa ter o mesmo `type` da origem;
- **orçamentos:** os orçamentos da origem (em qualquer mês) são movidos para o destino. Se origem e destino tiverem orçamento no mesmo `yearMonth`, a operação é bloqueada com `409 CATEGORY_MERGE_BUDGET_CONFLICT` (`details: { conflictingYearMonths }`); os limites nunca são somados. Se mover o orçamento fizer a soma das subcategorias passar do limite do pai (ou o limite de uma raiz destino ficar abaixo da soma das subcategorias já orçadas), a operação é bloqueada com `409 CATEGORY_MERGE_BUDGET_LIMIT_EXCEEDED` (`details: { conflicts }`). Formato em [Categories Integration](./README.md#códigos-de-erro-do-ciclo-de-vida-com-orçamentos);
- a operação é atômica: move orçamentos e transactions e deleta a origem, ou não faz nada.

## UX Recomendada

Quando o frontend detectar que a categoria possui transactions, exiba um fluxo de confirmação pedindo a categoria destino (impedindo o envio caso a categoria raiz ainda possua subcategorias).

Depois de sucesso:

- remova a categoria origem do cache local;
- recarregue a lista de categorias;
- se houver tela de transactions aberta, recarregue a lista de transactions.

## Respostas

| Status | Código / Quando |
|---:|---|
| `204` | Transactions movidas e categoria deletada |
| `400` | Body inválido ou `:id` que não é UUID (`BAD_REQUEST`) |
| `401` | Sessão ausente ou inválida |
| `404` | `CATEGORY_NOT_FOUND` — categoria origem não encontrada ou não gerenciável |
| `409` | `CATEGORY_HAS_SUBCATEGORIES` (origem possui subcategorias), `CATEGORY_INVALID_MERGE` (destino inexistente, arquivado, não gerenciável, de outro tipo ou igual à origem), `CATEGORY_MERGE_BUDGET_CONFLICT` ou `CATEGORY_MERGE_BUDGET_LIMIT_EXCEEDED` |
