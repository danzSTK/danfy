<p align="center">
  <a href="https://app.danfy.app">
    <img
      src=".github/assets/brand/danfy-wordmark-dark.png"
      alt="Danfy"
      width="680"
      height="200"
    />
  </a>
</p>

<h1 align="center">Danfy</h1>

<p align="center">
  Finanças pessoais para entender o que aconteceu com o seu dinheiro e planejar o próximo mês.
</p>

<p align="center">
  <a href="https://app.danfy.app">Aplicação</a>
  ·
  <a href="./docs/README.md">Documentação</a>
  ·
  <a href="./api/docs/integrations/README.md">Contratos da API</a>
  ·
  <a href="https://github.com/danzSTK/danfy/issues/new/choose">Reportar um problema</a>
  ·
  <a href="https://github.com/danzSTK/danfy/releases">Releases</a>
</p>

<p align="center">
  <a href="https://github.com/danzSTK/danfy/actions/workflows/backend-ci.yml">
    <img
      src="https://github.com/danzSTK/danfy/actions/workflows/backend-ci.yml/badge.svg"
      alt="CI"
    />
  </a>
  <a href="https://github.com/danzSTK/danfy/releases">
    <img
      src="https://img.shields.io/github/v/release/danzSTK/danfy?display_name=tag&amp;sort=semver"
      alt="GitHub Release"
    />
  </a>
  <a href="https://nodejs.org/">
    <img
      src="https://img.shields.io/badge/Node.js-24-339933?logo=nodedotjs&amp;logoColor=white"
      alt="Node.js 24"
    />
  </a>
  <a href="./LICENSE">
    <img
      src="https://img.shields.io/badge/licen%C3%A7a-PolyForm%20Strict%201.0.0-2563eb"
      alt="Licença PolyForm Strict 1.0.0"
    />
  </a>
</p>

---

## Sobre o projeto

O Danfy ajuda, especialmente, pessoas de baixa e média renda a compreender gratuitamente suas movimentações financeiras e a decidir melhor sobre o próprio dinheiro.

Ele nasceu de um problema real: as soluções disponíveis não atendiam às necessidades que motivaram sua criação. A visão do produto inclui análises apoiadas por inteligência artificial para tornar o planejamento mais acessível. Essa parte ainda não existe.

O projeto também é um laboratório de engenharia de software, usado para estudar e aplicar arquitetura modular, processamento assíncrono, consistência transacional, segurança de sessões, observabilidade e entrega contínua.

O produto está em desenvolvimento ativo e em produção em [app.danfy.app](https://app.danfy.app). As versões seguem versionamento semântico, com um número único para a API e a interface; a atual está em [Releases](https://github.com/danzSTK/danfy/releases).

## O que já dá para fazer

### Acesso e perfil

- criar conta e entrar com e-mail e senha ou com Google;
- confirmar o e-mail e pedir um novo link;
- vincular e-mail e senha a uma conta criada com Google, e o contrário;
- trocar a senha, com limite de tentativas e aviso por e-mail;
- ver as sessões ativas e encerrar qualquer uma;
- editar nome, username e foto de perfil.

### Contas

- usar contas de dinheiro, banco, cartão de crédito e investimento, com a identidade visual da instituição ou personalizada;
- acompanhar saldo atual, saldo projetado e resumo por período;
- arquivar, restaurar e escolher a conta padrão;
- reajustar o saldo quando ele não bate com o do banco.

### Transações

- registrar receitas, despesas e transferências, pendentes ou efetivas;
- confirmar, editar e excluir lançamentos;
- anexar comprovantes em imagem;
- buscar, filtrar e ordenar, com resumo do período.

### Categorias e orçamentos

- organizar categorias em dois níveis, com cor e ícone;
- arquivar, restaurar e excluir, movendo os lançamentos para outra categoria;
- definir orçamentos mensais por categoria e copiá-los de um mês para outro;
- ver quanto ainda está livre para gastar e o ritmo dos gastos no mês.

### Notas fiscais

- ler a NFC-e pelo QR Code ou pela chave e importar como despesa;
- vincular uma nota a um lançamento existente;
- consultar a lista de compras com os itens de cada nota.

A leitura funciona para notas do Ceará e do Piauí. A situação dos outros estados está na [matriz por UF](./api/docs/fiscal-notes/reference/uf-support-matrix.md).

### Interface

- esconder os valores com o modo privacidade;
- acompanhar as novidades do produto, com leitura sincronizada entre aparelhos;
- usar no celular e no computador.

## Limitações atuais

- não há redefinição de senha para quem a esqueceu;
- cartão de crédito e investimento funcionam como conta comum, sem fatura, limite ou rendimento;
- não há recorrência, parcelamento, reembolso nem metas;
- não há importação de extrato nem conexão com bancos;
- análises com inteligência artificial ainda não existem.

A lista descreve o estado do produto, sem promessa de prazo.

## Como o repositório é organizado

São três projetos independentes, cada um com dependências, documentação e deploy próprios. Não há workspaces nem código compartilhado.

| Pasta | O que é | Onde começar | Documentação |
|---|---|---|---|
| [`api/`](./api/) | API HTTP e worker | [Desenvolvimento local](./api/docs/getting-started.md) | [`api/docs/`](./api/docs/README.md) |
| [`web/`](./web/) | Interface | [`web/README.md`](./web/README.md) | [`web/docs/`](./web/docs/README.md) |
| [`sefaz-relay/`](./sefaz-relay/) | Relay no Brasil para consultar a SEFAZ | [`sefaz-relay/README.md`](./sefaz-relay/README.md) | [`api/docs/fiscal-notes/`](./api/docs/fiscal-notes/README.md) |

O que vale para todos, como padrões, CI/CD e serviços externos, fica em [`docs/`](./docs/README.md). Agentes de código encontram as regras comuns em [`AGENTS.md`](./AGENTS.md) e as de cada projeto no `AGENTS.md` da pasta.

## Arquitetura

```mermaid
flowchart LR
  U[Navegador] --> W[Interface<br/>Cloudflare Pages]
  U --> A[API]
  A --> PG[(PostgreSQL)]
  A --> R[(Redis: cache e sessões)]
  A --> R2[(Cloudflare R2)]
  A --> S[Relay SEFAZ<br/>Vercel, São Paulo]
  K[Worker] --> PG
  K --> Q[(Redis: filas)]
  K --> R2
  K --> B[Brevo: e-mail]
```

### API e worker separados

Usam o mesmo código e a mesma imagem, mas rodam como processos independentes. A API atende requisições e registra o trabalho assíncrono. O worker processa eventos, consome filas, envia e-mails e faz reconciliação e limpeza. Uma réplica nova da API não inicia consumidores.

### Eventos que não se perdem

O evento é gravado na mesma transação que altera os dados de negócio (Transactional Outbox). O worker reivindica as mensagens com `FOR UPDATE SKIP LOCKED` e renova a posse durante o processamento. A entrega é *at-least-once*, e os consumidores toleram repetição.

### Filas

O BullMQ usa um Redis dedicado, com AOF e `noeviction`, separado do cache e das sessões. A intenção de um e-mail é gravada no PostgreSQL antes de entrar na fila. Se houver falha entre as duas etapas, um reconciliador enfileira de novo.

### Sessões

Os tokens ficam em cookies HTTP-only. O refresh token muda a cada uso, e a reapresentação de um token antigo encerra todas as sessões da conta.

### Dinheiro e datas

Valores são inteiros em centavos, nunca ponto flutuante. O saldo é calculado a partir das transações, sem coluna que possa divergir. Datas civis e instantes são tipos separados.

### Arquivos

O PostgreSQL guarda a identidade e o estado de cada arquivo; os bytes ficam no R2. O conteúdo é validado pelos bytes, não pela extensão, e comprovantes ficam em bucket privado, com URL temporária.

### Observabilidade

Logs estruturados sem dados pessoais, correlação entre API e worker, alertas no Telegram para dependências fora do ar e um monitor externo que avisa se o servidor parar.

### Testes

- **unitários:** domínio, casos de uso, configuração e componentes da interface;
- **E2E:** contratos HTTP, guards e validação;
- **integração:** PostgreSQL, Redis, BullMQ e Toxiproxy reais, com Testcontainers;
- **smoke test:** a imagem de produção sobe com migrations, API e worker antes de ser aceita.

A visão completa está em [Arquitetura e organização do código](./api/docs/architecture.md).

## Tecnologias

| Área | Principais |
|---|---|
| API e worker | Node.js 24, TypeScript, NestJS 11, TypeORM, PostgreSQL 16, Redis 7, BullMQ, Passport, Sharp, Zod, Joi |
| Interface | React 19, Vite 8, TypeScript, TanStack Query, React Router, Tailwind CSS 4, shadcn/ui, React Hook Form, Zod |
| Testes | Jest, Supertest, Testcontainers, Toxiproxy, Vitest, Testing Library |
| Entrega | Docker, GitHub Actions, GitHub Container Registry, Release Please, Trivy, zizmor, Tailscale |
| Hospedagem | Oracle Cloud, NGINX, Cloudflare (DNS, Pages e R2), Vercel |
| Serviços | Google OAuth, Brevo, Telegram |

Os serviços externos e a documentação oficial de cada um estão em [`docs/external-services/`](./docs/external-services/README.md).

## Executando localmente

É preciso ter Node.js 24 e Docker. O PostgreSQL e os dois Redis rodam no Docker Compose; API, worker e interface rodam em modo de desenvolvimento.

1. Siga o [guia de desenvolvimento local](./api/docs/getting-started.md) para subir as dependências, a API e o worker.
2. Siga o [README da interface](./web/README.md) para subir o frontend.

Em desenvolvimento, a documentação interativa da API abre em `http://localhost:3000/docs`. Em produção ela fica desligada.

## Documentação

| Procura | Onde está |
|---|---|
| Contratos HTTP e códigos de erro | [Integrações](./api/docs/integrations/README.md) |
| Variáveis de ambiente | [Configuração](./api/docs/configuration.md) |
| Comandos | [Comandos principais](./api/docs/commands.md) |
| Banco de dados | [Schema](./api/docs/database/schema.md) |
| Eventos, filas e worker | [Eventos](./api/docs/events/README.md) e [workers](./api/docs/platform/workers/README.md) |
| Segurança | [Baseline técnico](./api/docs/security/README.md) |
| Deploy e operação | [Guia de deploy](./api/docs/deploy.md) |
| CI, releases e dependências | [CI/CD](./docs/ci-cd/README.md) |
| Padrões de issue, commit e PR | [Padrões](./docs/standards/README.md) |
| Design e módulos da interface | [Documentação da interface](./web/docs/README.md) |
| Requisitos e decisões | [Specs do backend](./api/docs/specs/README.md), [da interface](./web/docs/README.md) e [do repositório](./docs/specs/README.md) |

## Participação e contribuições

Issues, sugestões e relatos de bugs são bem-vindos pelos [templates públicos do projeto](https://github.com/danzSTK/danfy/issues/new/choose). Vulnerabilidades também são bem-vindas, mas devem ser enviadas exclusivamente pelo canal privado descrito em [SECURITY.md](./SECURITY.md).

Contribuições externas de código ainda não estão abertas. Caso deseje ajudar no desenvolvimento, consulte [CONTRIBUTING.md](./CONTRIBUTING.md) e entre em contato com o autor antes de criar qualquer modificação ou pull request.

Para dúvidas, incidentes operacionais, parcerias ou licenciamento, consulte [SUPPORT.md](./SUPPORT.md). Toda interação nos espaços do projeto está sujeita ao [Código de Conduta](./CODE_OF_CONDUCT.md).

## Segurança

Problemas de segurança não devem ser publicados diretamente em uma issue pública. Consulte a [Política de Segurança](./SECURITY.md) e use exclusivamente o [GitHub Private Vulnerability Reporting](https://github.com/danzSTK/danfy/security/advisories/new).

## Autor

Desenvolvido por **Daniel Félix**.

- [LinkedIn](https://www.linkedin.com/in/danielfelixdev/)
- [GitHub](https://github.com/danzSTK)
- Portfólio — em breve

Todo e qualquer colaborador do projeto será explicitamente citado e agradecido por sua contribuição.

## License

Danfy is source-available software licensed under the [PolyForm Strict License 1.0.0](./LICENSE).

Noncommercial use is permitted. Modification, redistribution, derivative works, and commercial use are not permitted.

No trademark rights are granted under the software license. See [TRADEMARKS.md](./TRADEMARKS.md).

For commercial licensing or other permissions, contact [danielfelix.dev@gmail.com](mailto:danielfelix.dev@gmail.com).
