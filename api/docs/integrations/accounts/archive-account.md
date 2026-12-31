---
area: accounts
type: integration
status: current
endpoint: PATCH /accounts/:id/archive
---

# Archive Account

Arquiva uma account preservando seu histórico.

```http
PATCH /accounts/:id/archive
```

## Body

Não possui body.

## Regras

- A account precisa pertencer ao usuário autenticado.
- Account default não pode ser arquivada (`ACCOUNT_CANNOT_BE_ARCHIVED`).
- Account com transações `PENDING` futuras (data posterior a hoje), como origem ou destino, não pode ser arquivada (`ACCOUNT_HAS_SCHEDULED_TRANSACTIONS`).
- O usuário precisa continuar com pelo menos uma account ativa (`ACCOUNT_MUST_REMAIN_ACTIVE`).
- Arquivar uma account que já está arquivada também retorna `204`.
- O frontend não deve oferecer arquivamento para `CASH`. O backend só a protege enquanto ela for a default.

## Efeito No Frontend

Este endpoint retorna `204` sem body. Após sucesso, recarregue `GET /accounts`.

## Respostas

| Status | Quando |
|---:|---|
| `204` | Account arquivada |
| `400` | `:id` não é um UUID válido (`BAD_REQUEST`); a rota não consulta o banco. |
| `401` | Sessão ausente ou inválida |
| `404` | Account não encontrada para o usuário autenticado |
| `409` | Regra de arquivamento violada (um dos códigos acima) |
