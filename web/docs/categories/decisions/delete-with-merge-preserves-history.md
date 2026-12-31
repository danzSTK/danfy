---
area: categories
type: decision
status: current
decision-id: DEC-002
decision-status: accepted
last_reviewed: 2026-12-31
related:
  - ../README.md
  - ../flows/manage-category-lifecycle.md
  - ../reference/api-and-contracts.md
  - ./two-level-subcategories-and-command-combobox.md
---

# Exclusão com transações ou orçamentos vinculados transiciona para merge guiado

## Problema

Excluir uma categoria ou subcategoria já associada a lançamentos ou orçamentos mensais quebraria a integridade histórica das transações e dos orçamentos ou obrigaria o usuário a recategorizá-los manualmente antes de conseguir remover a categoria.

## Decisão

Tentar inicialmente `DELETE /categories/:id` após confirmação e, ao receber o código estável `CATEGORY_HAS_TRANSACTIONS`, transicionar automaticamente o `CategoryDeleteDialogs` do `AlertDialog` de confirmação para o `Dialog` de merge (`POST /categories/:id/delete-with-merge`), restringindo as opções de destino a categorias ativas, gerenciáveis e do mesmo `type` — aceitando tanto **Categorias Pai** quanto **Subcategorias** (incluindo o próprio Pai quando a origem for subcategoria) em um `CategoryHierarchyCommand` inline pesquisável carregado sob demanda (`enabled: isMergeOpen`). Quando o código é `CATEGORY_HAS_BUDGETS`, o `AlertDialog` permanece aberto com o erro e o botão `Mover para outra categoria`, que abre o mesmo `Dialog` de merge. Categorias raiz que ainda possuem subcategorias (`CATEGORY_HAS_SUBCATEGORIES`) permanecem bloqueadas no `AlertDialog` sem transicionar para merge.

## Consequência

- Trata os conflitos `409 CATEGORY_HAS_TRANSACTIONS` e `409 CATEGORY_HAS_BUDGETS` como um fluxo guiado de produto, e não como erro técnico bloqueante.
- Preserva o histórico financeiro migrando transações e orçamentos compatíveis no backend de forma atômica, inclusive permitindo consolidar uma subcategoria de volta na sua Categoria Pai. Conflitos de orçamento (`CATEGORY_MERGE_BUDGET_CONFLICT`, `CATEGORY_MERGE_BUDGET_LIMIT_EXCEEDED`) são exibidos no próprio `Dialog` para que o usuário escolha outro destino.
- `useDeleteCategoryWithMerge` invalida `CATEGORY_QUERY_KEYS.categories` (`['categories']`), `CATEGORY_EXTERNAL_QUERY_KEY_PREFIXES.budgets` (`['budgets']`) e `CATEGORY_EXTERNAL_QUERY_KEY_PREFIXES.transactions` (`['transactions']`), mantendo as listagens de orçamentos e transações sincronizadas sem violar a fronteira acíclica `transactions -> categories` nem `budgets -> categories`.
