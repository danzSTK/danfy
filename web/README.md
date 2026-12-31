# Danfy — Interface

Interface do Danfy, em React e TypeScript. A visão do produto está no [README da raiz](../README.md), e o mapa de módulos e decisões em [docs/README.md](./docs/README.md).

## Desenvolvimento

É preciso ter Node.js 24 e a [API rodando localmente](../api/docs/getting-started.md) em `http://localhost:3000`.

A partir desta pasta:

```bash
npm ci
cp .env.example .env
npm run dev
```

A interface abre em `http://localhost:3001`. Na API, `FRONTEND_URL` e `CSRF_ALLOWED_ORIGINS` precisam apontar para esse endereço.

| Variável | Uso |
|---|---|
| `VITE_API_URL` | endereço da API. Sem ela, vale `http://localhost:3000` |

## Validação

```bash
npm run lint
npm test
npm run build
```

`npm run format` aplica o Prettier, e `npm run preview` serve o build em `http://localhost:4173`.

## Tecnologias

- **Base:** Vite 8, React 19, TypeScript 5 e React Router 7
- **Dados:** TanStack Query para o servidor, Zustand para o estado local e Axios com sessão por cookie HTTP-only
- **Formulários:** React Hook Form, Zod e IMask
- **Visual:** Tailwind CSS 4, shadcn/ui, Radix UI e Lucide
- **Testes:** Vitest e Testing Library

## Estrutura

```text
src/
├── app/                 raiz, providers, rotas e guards
├── features/            módulos do produto
│   ├── accounts/        contas e identidade visual
│   ├── auth/            acesso, sessões, perfil, configurações e navegação
│   ├── budgets/         orçamentos mensais e saldo livre
│   ├── categories/      categorias e subcategorias
│   ├── fiscal-notes/    leitor de NFC-e e lista de compras
│   ├── notifications/   notificações e novidades
│   ├── transactions/    lançamentos, transferências e comprovantes
│   └── _template/       base para um módulo novo
├── shared/              componentes, erros, hooks e utilitários comuns
└── tests/               configuração dos testes
```

Os componentes seguem Atomic Design: `atoms`, `molecules`, `organisms`, `templates` e `pages`. Um nível nunca importa outro acima dele.

A sessão vive em cookies HTTP-only. Nenhum token passa pelo JavaScript nem fica em `localStorage`.

## Antes de mudar algo

- Regras do projeto: [AGENTS.md](./AGENTS.md)
- Componentes padrão, privacidade de valores e datas: [src/shared/AGENTS.md](./src/shared/AGENTS.md)
- Módulo novo: [src/features/_template/README.md](./src/features/_template/README.md)
- Contratos HTTP: [api/docs/integrations](../api/docs/integrations/README.md)
- Design system: [docs/design-system](./docs/design-system/danfy-finance-design-system.md)

## Licença

[PolyForm Strict License 1.0.0](../LICENSE). O nome e a identidade visual têm [regras próprias](../TRADEMARKS.md).
