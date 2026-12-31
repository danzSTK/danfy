---
area: accounts
type: integration
status: current
endpoint: PATCH /accounts/:id/default
---

# Set Default Account

Define uma account como default do usuário autenticado.

```http
PATCH /accounts/:id/default
```

## Body

Não possui body.

## Regras

- A account precisa pertencer ao usuário autenticado.
- Account arquivada não pode virar default (`ACCOUNT_CANNOT_BE_DEFAULT`).
- Account que já é default retorna `ACCOUNT_ALREADY_DEFAULT`.
- Se já existir outra default ativa, ela deixa de ser default.
- O usuário deve terminar com uma única default ativa.

## Efeito No Frontend

Este endpoint retorna `204` sem body. Após sucesso, recarregue `GET /accounts` para atualizar `isDefault` da lista.

## Respostas

| Status | Quando |
|---:|---|
| `204` | Default alterada |
| `400` | `:id` não é um UUID válido (`BAD_REQUEST`); a rota não consulta o banco. |
| `401` | Sessão ausente ou inválida |
| `404` | Account não encontrada para o usuário autenticado |
| `409` | `ACCOUNT_CANNOT_BE_DEFAULT` (arquivada) ou `ACCOUNT_ALREADY_DEFAULT` |
