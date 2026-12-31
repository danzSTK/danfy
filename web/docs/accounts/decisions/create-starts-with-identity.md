---
area: accounts
type: decision
status: current
decision-id: DEC-002
decision-status: accepted
related:
  - ../README.md
  - ../flows/create-and-update-account.md
  - ../components/account-components.md
  - ../../specs/accounts/account-templates-flow/specs/decisions.md
---

# Criação começa pela identidade da conta

## Problema

Identidade institucional e identidade personalizada exigem campos diferentes. Mostrar todas as opções no mesmo formulário aumentaria a carga de decisão, especialmente no mobile, e permitiria combinar campos de identidade institucional e personalizada no mesmo envio.

## Decisão

Abrir `+ Nova conta` na etapa de escolha entre o catálogo de templates institucionais (`AccountTemplatePicker`) e `Criar personalizada`. A seleção avança com transição direcional de `200ms` (removida sob `prefers-reduced-motion`) e foco programático no título da etapa ativa, levando ao formulário apropriado:
- institucional pré-preenche `name` com `template.name` editável;
- personalizada expõe os pickers de cor e ícone (`CustomAccountIdentityFields`).

Na edição (`mode: 'edit'`), a classe visual não é alterada e `initialBalanceCents` permanece somente leitura.

## Consequência

- O usuário decide primeiro a identidade e recebe apenas os campos aplicáveis.
- A UI envia apenas `template` discriminado (`institutional` ou `custom`) e nunca `color`/`icon` na raiz, campos que o backend rejeita com `400 VALIDATION_ERROR`.
- Ao voltar à etapa 1 e selecionar uma nova identidade, `form.reset(...)` reinicia os campos com os defaults da escolha selecionada.
