# Danfy — API e worker

Código NestJS compartilhado pela API HTTP, pelo worker assíncrono e pelos comandos operacionais do Danfy. A visão do produto está no [README da raiz](../README.md).

## Desenvolvimento

É preciso ter Node.js 24, com PostgreSQL, Redis e o Redis das filas no ar. O passo a passo, com variáveis de ambiente e migrations, está no [guia de desenvolvimento local](./docs/getting-started.md).

A partir desta pasta:

```bash
npm ci
npm run migration:run
npm run start:dev
```

Em outro terminal, o worker:

```bash
npm run start:worker:dev
```

A documentação interativa abre em `http://localhost:3000/docs`, somente em desenvolvimento.

## Validação

```bash
npm run format:check
npm run lint:check
npm run typecheck
npm test
npm run test:e2e
npm run test:integration   # exige Docker
```

## Estrutura

```text
src/
├── app/        composição da API e do worker
├── commands/   comandos operacionais
├── common/     constantes, filtros e utilitários
├── config/     leitura e validação de variáveis
├── database/   conexão, Redis e migrations
├── modules/    domínios do produto
└── shared/     e-mail, storage, filas, outbox e observabilidade
```

## Referências

- [Documentação do backend](./docs/README.md)
- [Contratos HTTP](./docs/integrations/README.md)
- [Arquitetura](./docs/architecture.md)
- [Comandos](./docs/commands.md) e [configuração](./docs/configuration.md)
- [Instruções para agentes](./AGENTS.md)
- [Política de segurança](../SECURITY.md)

## Licença

[PolyForm Strict License 1.0.0](../LICENSE). O nome e a identidade visual têm [regras próprias](../TRADEMARKS.md).
