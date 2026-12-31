# Módulo Accounts — Instruções Locais

Este módulo gerencia contas financeiras e templates visuais de contas institucionais e personalizadas.

## Documentação Obrigatória
Antes de planejar ou alterar código neste módulo, leia:
- `api/docs/accounts/README.md` — Índice geral e mapa do módulo.
- `api/docs/accounts/concepts/account.md` e `account-template.md` — Modelo de agregados separados.
- `api/docs/accounts/decisions/` — Decisões de catálogo institucional e persistência.
- `api/docs/accounts/reference/invariants.md` — Invariantes de saldo inicial e moedas.

## Regras de Fronteira e Invariantes
- **Agregados separados:** `Account` e `AccountTemplate` são agregados distintos. Um não deve mutar diretamente a tabela do outro.
- **CASH e onboarding:** a `CASH` default nasce do evento `user.created` (`ProvisionDefaultAccountOnUserHandler` → `CreateDefaultAccountUseCase`), de forma idempotente; a unicidade é garantida só pelo índice `UQ_accounts_user_cash`. Arquivar, trocar o tipo ou criar `CASH` manualmente não têm regra própria no domínio.
- **Isolamento de saldo:** O saldo atual é computado sob demanda a partir das transações ativas; contas não possuem coluna mutável de saldo em banco.
- **Limites:** Não chame diretamente repositórios de transações para mutações.
- **Teto do saldo inicial:** `initialBalanceCents <= ACCOUNT_INITIAL_BALANCE_CENTS_MAX` em `Account.create` e no DTO; `reconstitute` não valida (contas legadas). O volume por account é lido por `IAccountBalanceRepository.getVolumes` / `AccountBalanceQueryPort.getAccountVolumes` e imposto pelos fluxos de `transactions`; qualquer fluxo que edite `initialBalanceCents` deve validar o teto e o volume (hoje nenhum endpoint o edita).
