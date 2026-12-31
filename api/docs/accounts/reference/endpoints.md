---
area: accounts
type: reference
status: current
related:
  - ../../integrations/accounts/README.md
---

# Endpoints Accounts

| Método | Rota | Auth | Status principal | Descrição |
|---|---|---|---:|---|
| `POST` | `/accounts` | `JwtAuthGuard` | `201` | Cria account |
| `GET` | `/accounts` | `JwtAuthGuard` | `200` | Lista accounts ativas por padrão, com saldo |
| `GET` | `/accounts/summary` | `JwtAuthGuard` | `200` | Saldo agregado das accounts do usuário |
| `GET` | `/account-templates` | `JwtAuthGuard` | `200` | Lista templates institucionais ativos |
| `PATCH` | `/accounts/:id` | `JwtAuthGuard` | `200` | Atualiza account |
| `PATCH` | `/accounts/:id/archive` | `JwtAuthGuard` | `204` | Arquiva account |
| `PATCH` | `/accounts/:id/unarchive` | `JwtAuthGuard` | `204` | Desarquiva account |
| `PATCH` | `/accounts/:id/default` | `JwtAuthGuard` | `204` | Define account default |

Todos os endpoints usam o usuário autenticado como fonte de `userId`.

## Códigos De Erro Do Módulo

| Código | Status | Origem |
|---|---:|---|
| `ACCOUNT_NOT_FOUND` | `404` | Account inexistente ou de outro usuário |
| `ACCOUNT_TEMPLATE_NOT_FOUND` | `404` | Template institucional inexistente, inativo ou não institucional |
| `ACCOUNT_ARCHIVED` | `409` | Update de account arquivada |
| `ACCOUNT_UPDATE_EMPTY` | `409` | `PATCH /accounts/:id` sem nenhum campo |
| `ACCOUNT_CANNOT_BE_ARCHIVED` | `409` | Arquivar a account default |
| `ACCOUNT_HAS_SCHEDULED_TRANSACTIONS` | `409` | Arquivar account com transactions `PENDING` futuras |
| `ACCOUNT_MUST_REMAIN_ACTIVE` | `409` | Arquivar a única account ativa |
| `ACCOUNT_NOT_ARCHIVED` | `409` | Desarquivar account que não está arquivada |
| `ACCOUNT_ALREADY_DEFAULT` | `409` | Definir como default quem já é default |
| `ACCOUNT_CANNOT_BE_DEFAULT` | `409` | Definir account arquivada como default |
| `ACCOUNT_ARCHIVED_MUTATION` | `409` | Mutação de account arquivada no domínio (sem caminho HTTP atual) |
| `INVALID_ACCOUNT` | `400` | Regra de domínio, como saldo inicial fora de `0..100_000_000_000` |
| `INVALID_ACCOUNT_NAME` | `400` | Nome inválido em `PATCH /accounts/:id` |
| `INVALID_ACCOUNT_TEMPLATE` | `400` | Template customizado inválido, como nome vazio |
| `VALIDATION_ERROR` | `400` | Body ou query fora do DTO |

Os status vêm do `AppExceptionFilter`. Detalhes por endpoint em [Accounts integration](../../integrations/accounts/README.md).
