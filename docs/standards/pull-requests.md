---
area: platform
type: guide
status: current
last_reviewed: 2026-12-31
related:
  - ./README.md
  - ./commits-and-versioning.md
  - ./board-workflow.md
---

# Pull Requests — Danfy

## Ao Abrir

- Siga `.github/PULL_REQUEST_TEMPLATE.md`.
- Escolha o tipo do título pelo [guia de versão](./commits-and-versioning.md) e informe ao usuário o tipo e o efeito na versão.
- PR que resolve uma issue inclui `Closes #<numero>` na seção `## Issue vinculada`.
- Se a branch ou o worktree da tarefa já existe, não crie outra. Sem branch, use `gh issue develop <N> --base develop --name <branch>`.
- Contextos independentes ficam em commits separados.

## Vínculo Com Issues

A branch padrão é `develop`. Em PR para ela, `Closes` vincula a issue e a fecha no merge. Issue fechada significa "integrada em `develop`", não "em produção".

- Uma PR vincula no máximo 10 issues; acima disso, divida a entrega.
- Confirme o vínculo antes de marcar a PR como pronta: `gh pr view <PR> --json closingIssuesReferences`.
- Em PR direta para `main` (hotfix), o GitHub ignora `Closes`: feche a issue manualmente e leve a correção para `develop`.

## Merge

| De → para | Método | Título |
|---|---|---|
| trabalho → `develop` | squash | Conventional Commits seguido de `(#<PR>)` |
| `develop` → `main` | merge commit | `Merge pull request #<PR> from <owner>/develop` |

Não há exceção por a branch ter commits organizados. O merge só acontece com aprovação do usuário.

## Releases

Tags `v*` e releases são criadas somente pelo Release Please, a partir de `main`. A interface do GitHub e o `gh release create` partem de `develop` e publicariam código não promovido.
