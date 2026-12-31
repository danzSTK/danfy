---
area: categories
type: decision
status: current
related:
  - ../README.md
  - ./subcategories.md
  - ../reference/visual-tokens.md
  - ../../events/user-created.md
  - ../../integrations/categories/README.md
---

# Categories Decisions

## Definição

Categoria é a classificação financeira de uma transaction.

Ela não é uma tag genérica. Ela representa a semântica do movimento financeiro: receita, despesa, transferência, ajuste ou investimento.

Uma categoria deve ajudar o sistema a responder:

- por que esse dinheiro saiu?
- por que esse dinheiro entrou?
- isso deve entrar em relatório de despesa ou receita?
- isso é uma transferência neutra entre contas do próprio usuário?
- isso é um ajuste técnico de saldo?

## O Que Categoria Não É

Categoria não deve representar tudo.

Não use categoria para representar:

- banco ou carteira, porque isso é `account`;
- pessoa, loja ou recebedor, porque isso deve ser `payee`, `merchant` ou contato;
- projeto específico demais, porque isso tende a ser `tag`;
- recorrência, porque isso deve ser regra de transaction recorrente;
- conta de origem/destino em transferência, porque isso pertence ao fluxo de accounts/transactions.

## Ownership

Toda categoria pertence a um usuário.

Mesmo categorias técnicas como `TRANSFER` e `ADJUSTMENT` devem ser criadas por usuário, não como registro global compartilhado. Isso evita queries com `user_id = X OR user_id IS NULL`, reduz risco de vazamento entre tenants e mantém as FKs simples.

O frontend nunca envia `userId`. O backend sempre usa o usuário autenticado.

## Nome Exibido E Nome Canônico

Categorias têm dois nomes:

| Campo         | Função                               | Exemplo       |
| ------------- | ------------------------------------ | ------------- |
| `displayName` | Texto exibido ao usuário             | `Alimentação` |
| `name`        | Nome canônico para busca e unicidade | `alimentacao` |

`name` é gerado pelo domínio a partir de `displayName`:

1. remove espaços nas pontas;
2. usa normalização Unicode `NFD`;
3. remove acentos;
4. converte para lowercase;
5. remove tudo que não for letra, espaço ou hífen (números e símbolos);
6. troca espaços por hífen;
7. compacta hífens repetidos;
8. remove hífens nas pontas.

Exemplos:

| `displayName`    | `name`           |
| ---------------- | ---------------- |
| `Alimentação`    | `alimentacao`    |
| `Cartão Crédito` | `cartao-credito` |
| `  SAÚDE  `      | `saude`          |

O `name` não aceita números. O padrão esperado é:

```text
^[a-z]+(-[a-z]+)*$
```

Um `displayName` sem nenhuma letra (por exemplo `123`) gera `name` vazio e falha com `400 INVALID_CATEGORY`.

## Unicidade

Uma categoria ativa deve ser única por:

```text
userId + type + parentId + name (NULLS NOT DISTINCT para parentId = null)
```

Categorias raiz (`parentId = null`) não podem repetir `name` ativo dentro do mesmo `(userId, type)`. Subcategorias sob o mesmo pai também não podem repetir `name` ativo, mas pais diferentes podem ter subcategorias com o mesmo nome (ex.: `Alimentação > Outros` e `Transporte > Outros`), e uma subcategoria pode ter o mesmo `name` de uma raiz.

Categorias arquivadas podem ter o mesmo nome canônico de uma categoria ativa. Isso permite corrigir uma categoria criada errada sem bloquear uma nova categoria ativa.

Ao desarquivar, a mesma regra volta a valer no escopo do pai atual. Se já existir uma categoria ativa com o mesmo `userId`, `type`, `parentId` e `name`, o backend retorna conflito. Veja mais detalhes de hierarquia em [Subcategories](./subcategories.md).

## Tipos

### INCOME

Categoria de receita.

Usada para entradas de dinheiro, como salário, reembolso, venda ou rendimento recebido.

Transactions de receita devem usar categorias `INCOME`.

### EXPENSE

Categoria de despesa.

Usada para saídas de dinheiro de consumo ou obrigação, como mercado, aluguel, transporte, saúde e lazer.

Transactions de despesa devem usar categorias `EXPENSE`.

### INVESTMENT

Categoria de investimento.

Representa movimentos relacionados a investimento. A semântica final ainda pode evoluir conforme o módulo de investimentos amadurecer.

Pode ser criada, editada e arquivada como categoria gerenciável (o onboarding cria `Aportes` e `Renda variável`), mas nenhum tipo de transaction aceita categoria `INVESTMENT`: `INCOME` exige categoria `INCOME`, `EXPENSE` exige `EXPENSE`, e transferência e ajuste usam as categorias técnicas. Relatórios precisam tratar investimento com cuidado para não misturar automaticamente com despesa comum.

### TRANSFER

Categoria técnica de transferência.

Usada para movimentos entre contas do próprio usuário. Transferência é neutra: não é receita e não é despesa.

Categorias `TRANSFER` são estruturais do sistema:

- `isSystem=true`;
- não aparecem nas telas comuns de gerenciamento;
- não podem ser criadas manualmente pelo usuário;
- não podem ser renomeadas;
- não podem ser arquivadas;
- não podem ser deletadas;
- devem ser usadas internamente por fluxos de transferência.

### ADJUSTMENT

Categoria técnica de ajuste.

Usada quando o usuário precisa corrigir saldo por uma transaction de ajuste, especialmente depois que a account já possui movimentações.

Importante: `initialBalanceCents` de account não precisa de categoria enquanto a conta ainda não teve movimentação. `initialBalanceCents` é ponto de abertura da conta. Ajustes posteriores devem ser transactions técnicas com categoria `ADJUSTMENT`.

Categorias `ADJUSTMENT` seguem a mesma proteção de `TRANSFER`.

## Categoria Sistêmica

`isSystem` significa que a aplicação depende estruturalmente da categoria.

Não significa "foi criada pelo sistema".

Categorias default visíveis, como "Moradia", "Mercado" ou "Salário", são criadas automaticamente no onboarding, mas não são sistêmicas porque o sistema não depende especificamente delas.

Regras de categoria sistêmica:

- não pode ser editada pelo usuário;
- não pode ser arquivada;
- não pode ser deletada;
- pode ser usada internamente por fluxos do sistema;
- normalmente não aparece nas telas comuns de gerenciamento.

## Categoria Técnica

Categoria técnica é derivada do tipo.

Hoje são técnicas:

- `TRANSFER`;
- `ADJUSTMENT`.

Essas categorias não aparecem em `GET /categories` nem em `GET /categories/:id`, porque essas rotas são de gerenciamento do usuário. Categorias sistêmicas e técnicas também não podem ter `parentId` nem possuir subcategorias.

Em `GET /categories`, o backend retorna categorias raiz paginadas com suas subcategorias aninhadas em `children[]`; em `GET /categories/:id`, categorias raiz incluem `children[]` e subcategorias omitem esse campo. Detalhes completos da hierarquia estão em [Subcategories](./subcategories.md).

## Visibilidade

Visibilidade não é uma coluna separada.

A visibilidade de gerenciamento é regra de domínio:

```text
isVisibleInManagement = !isTechnical
```

Categorias técnicas não aparecem no CRUD comum de categories; ficam reservadas aos fluxos internos de transferência e ajuste.

## Edição

Uma categoria é editável quando:

```text
!isSystem && !isTechnical && !isArchived
```

Campos editáveis:

- `parentId` (reorganização: mover subcategoria, promover para raiz ou rebaixar raiz sem filhas);
- `displayName`;
- `description`;
- `colorToken`;
- `iconKey`;
- `includeInReports`;
- `sortOrder` (inteiro entre `0` e `2147483647`, o máximo da coluna `integer` do PostgreSQL).

O tipo não é editável. Trocar uma categoria de `EXPENSE` para `INCOME`, por exemplo, alteraria a semântica das transactions antigas e da hierarquia pai/filha. Para subcategorias, `colorToken` e `iconKey` são retornados crus como salvos no banco (`null` quando não sobrescritos), cabendo ao frontend aplicar herança visual a partir do pai.

## Tokens Visuais

Categorias não salvam hexadecimal livre, SVG ou nome de componente de UI.

Elas salvam:

- `colorToken`;
- `iconKey`.

Esses valores pertencem ao catálogo oficial do backend e são documentados em [Category visual tokens](../reference/visual-tokens.md).

O objetivo é manter o banco independente da implementação visual do frontend. Hoje o frontend pode renderizar `iconKey=utensils` com Lucide React; no futuro esse mesmo token pode apontar para outro pacote ou SVG próprio sem migration.

O backend valida os tokens na criação e edição. O frontend pode buscar o catálogo em [GET /categories/metadata](../../integrations/categories/get-category-metadata.md).

## Arquivamento

Arquivar significa impedir uso futuro sem perder histórico.

Uma categoria arquivada:

- permanece vinculada às transactions antigas;
- não deve ser usada em novas transactions manuais;
- pode aparecer apenas quando o usuário pedir explicitamente categorias arquivadas;
- não é editável enquanto arquivada;
- pode ser desarquivada se não houver conflito de nome ativo no escopo do pai e se o pai (quando subcategoria) estiver ativo.

Regras hierárquicas de arquivamento (sem cascata):

- uma categoria raiz não pode ser arquivada enquanto possuir subcategorias ativas (`CATEGORY_HAS_ACTIVE_SUBCATEGORIES`), mas pode ser arquivada se todas as filhas já estiverem arquivadas;
- uma subcategoria não pode ser desarquivada enquanto sua categoria pai estiver arquivada (`CATEGORY_PARENT_ARCHIVED`);
- desarquivar uma categoria pai não desarquiva suas subcategorias automaticamente.

Categorias sistêmicas e técnicas não podem ser arquivadas.

Uma categoria com orçamentos pode ser arquivada. Os orçamentos dela deixam de aceitar criação e edição, mas continuam visíveis e podem ser excluídos (veja [Subcategories](./subcategories.md#integração-de-lifecycle-com-orçamentos-mensais-budgets)).

## Delete Simples

Uma categoria pode ser deletada diretamente quando:

- pertence ao usuário autenticado;
- não é sistêmica;
- não é técnica;
- não possui subcategorias vinculadas (ativas ou arquivadas); caso contrário retorna `CATEGORY_HAS_SUBCATEGORIES`;
- não possui transactions vinculadas (`CATEGORY_HAS_TRANSACTIONS`);
- não possui orçamentos vinculados em nenhum mês (`CATEGORY_HAS_BUDGETS`).

Essa rota existe para casos em que o usuário criou uma categoria errada e quer remover antes de qualquer uso.

## Delete Com Merge

Se a categoria possui transactions, ela não pode ser deletada diretamente.

Nesse caso o usuário pode deletar com merge:

1. o backend valida que a categoria origem não possui subcategorias vinculadas (ativas ou arquivadas; caso possua, bloqueia com `CATEGORY_HAS_SUBCATEGORIES`);
2. escolhe uma categoria destino (raiz ou subcategoria ativa compatível — no caso de uma subcategoria, inclusive o próprio pai);
3. o backend valida se destino pertence ao mesmo usuário;
4. o backend valida se destino é ativa, gerenciável, do mesmo tipo e diferente da origem (`CATEGORY_INVALID_MERGE`);
5. se a origem possui orçamentos, o backend os move para o destino, ou bloqueia com `CATEGORY_MERGE_BUDGET_CONFLICT` (origem e destino orçados no mesmo mês) ou `CATEGORY_MERGE_BUDGET_LIMIT_EXCEEDED` (a hierarquia de orçamentos deixaria de fechar). Regras completas em [Subcategories](./subcategories.md#integração-de-lifecycle-com-orçamentos-mensais-budgets);
6. todas as transactions da origem são movidas para o destino;
7. a categoria origem é deletada.

Essa operação deve ser atômica. Ou move orçamentos e transactions e deleta a origem, ou não faz nada.

## Relatórios

`includeInReports` indica se uma categoria gerenciável deve entrar em relatórios agregados.

Essa flag não substitui a semântica do `type`.

Mesmo que exista algum erro operacional, `TRANSFER` nunca deve ser tratada como receita ou despesa comum. Relatórios financeiros devem respeitar o tipo da categoria.

## Onboarding E Categorias Default

O evento [user.created](../../events/user-created.md) é consumido pelo módulo `categories` (`ProvisionDefaultCategoriesOnUserHandler` / `ProvisionDefaultCategoriesUseCase`) para criar as categorias iniciais do usuário de forma idempotente:

- categorias default visíveis de `INCOME`, `EXPENSE` e `INVESTMENT` com `isSystem=false` e `parentId=null` (planas, somente raízes):
  - `EXPENSE`: Moradia, Mercado, Restaurante, Transporte, Saúde, Educação, Lazer, Assinaturas, Impostos e Outros gastos;
  - `INCOME`: Salário, Freelance, Reembolso, Rendimentos e Outras receitas;
  - `INVESTMENT`: Aportes e Renda variável;
- categorias técnicas `TRANSFER` e `ADJUSTMENT` com `isSystem=true` e `parentId=null`;
- tokens visuais oficiais para cada categoria default;
- idempotência por usuário, tipo, escopo de raiz (`parentId=null`) e nome canônico.

## Segurança

Toda operação de categoria deve filtrar por `userId` do usuário autenticado.

O frontend não deve enviar `userId`, e o backend não deve confiar em `userId` vindo do body.

## Questões Abertas

- semântica final de `INVESTMENT`;
- como categorias técnicas aparecerão em telas de detalhe de transaction;
- se relatórios terão telas específicas para `TRANSFER` e `ADJUSTMENT`.
