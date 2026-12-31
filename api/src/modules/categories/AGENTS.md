# Módulo Categories — Instruções Locais

Este módulo gerencia as categorias financeiras de receitas, despesas e investimentos (sistema e personalizadas pelo usuário), com hierarquia fixa de 2 níveis (categoria raiz → subcategorias), e provisiona as categorias iniciais no onboarding.

## Documentação Obrigatória
Antes de planejar ou alterar código neste módulo, leia:
- `api/docs/categories/README.md` — Índice e estado atual.
- `api/docs/categories/decisions/categories.md` e `api/docs/categories/decisions/subcategories.md` — Regras de negócio, hierarquia, ciclo de vida e integração com `budgets` (Casos A/B/C do merge).
- `api/docs/integrations/categories/` — Contrato HTTP consumido pelo frontend.
- `api/docs/specs/categories/subcategories/specs/` e demais `api/docs/specs/` correspondentes às operações de categorias.
- `api/docs/architecture/module-boundaries.md` — Limites e dívida técnica documentada (§6: fronteira com `budgets`).

## Regras de Fronteira e Invariantes
- **Integridade Referencial:** Categorias do sistema (`isSystem`) e técnicas (`TRANSFER`, `ADJUSTMENT`) não podem ser deletadas, arquivadas, editadas nem ter pai ou subcategorias.
- **Categorias com Transações:** A verificação de transações vinculadas a uma categoria deve respeitar o princípio de limites modulares; use ports de consulta e evite queries invasivas em tabelas de outros agregados. `transactions` expande `categoryId` para subcategorias via `CategoryHierarchyQueryPort`.
- **Categorias com Orçamentos:** nunca leia nem escreva em `budgets` a partir deste módulo. Delete simples, merge e mudança de `parentId` usam `BudgetCategoryLifecyclePort` (de `budgets`) dentro do mesmo `EntityManager`; `budgets` trava categorias por `CategoryBudgetLockQueryPort` (deste módulo).
- **Hierarquia:** mutações que mexem em pai/filhas rodam em transação com `FOR UPDATE` ordenado por UUID. Sem cascata em arquivar, deletar ou mesclar.
- **Multi-tenancy:** Categorias personalizadas devem ser obrigatoriamente filtradas pelo `userId` do token JWT.
- **Cache:** as chaves Redis são `categories:v2:*`, invalidadas somente após o commit; `invalidateUserCache` também apaga as chaves legadas `categories:*` (`CacheKeys.categories.legacy`), sem nunca escrevê-las.
- **Erros:** códigos de hierarquia e orçamento em `application/errors/category-error-codes.constants.ts` (`CategoryErrorCodes`). Use a skill `platform-errors` para criar ou alterar qualquer erro.
