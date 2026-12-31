---
area: accounts
type: integration
status: current
source: user.created outbox event
related:
  - ../../accounts/flows/onboarding-cash-account.md
---

# Default CASH Provisioning

Quando um usuário novo é criado, o backend registra um evento `user.created` na outbox. O processor da outbox publica esse evento e o módulo de accounts cria uma account `CASH` default para o usuário.

Esse fluxo vale para:

- cadastro por email/senha;
- primeiro acesso por OAuth quando o usuário ainda não existia.

## Comportamento Para O Frontend

O frontend não chama endpoint específico para criar a account inicial. Após autenticar um usuário novo, chame:

```http
GET /accounts
```

Se a lista ainda estiver vazia, mostre um estado de carregamento curto e tente novamente. O provisionamento roda de forma assíncrona via outbox, então pode haver um pequeno delay entre criação do usuário e disponibilidade da account.

## Account Criada

```json
{
  "name": "Carteira",
  "type": "CASH",
  "initialBalanceCents": 0,
  "templateId": "uuid-do-template-custom-privado",
  "includeInTotal": true,
  "isArchived": false,
  "isDefault": true
}
```

O backend garante no banco no máximo uma account `CASH` por usuário. O provisionamento é idempotente: repetir o evento não cria outra `CASH`. O template é um `CUSTOM` privado chamado `Carteira`, com `colorToken` e `iconKey` `null`.

## Regras De UI

São orientações para o frontend. Do lado do backend, só a unicidade da `CASH` é garantida; arquivar (quando não é default) e trocar o `type` da `CASH` não são bloqueados.

- Não renderize ação de criar `CASH` manualmente.
- Não renderize ação de arquivar `CASH`.
- Não existe delete de account na API; não há ação de deletar `CASH`.
- Permita editar apenas dados visuais/exibição quando a conta for `CASH`: `name`, template e `includeInTotal`.
- Para fluxos financeiros que exigem account, aguarde existir pelo menos uma account ativa.

## Erros Esperados

Esse fluxo não tem endpoint direto. Falhas de provisionamento devem ser tratadas pelo backend via retry da outbox. Para o frontend, o sintoma esperado é a lista de accounts ainda estar vazia por alguns instantes após o onboarding.
