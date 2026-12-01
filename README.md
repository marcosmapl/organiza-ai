# Organiza AI — estrutura e desenvolvimento

Plataforma de finanças pessoais com usuários, contas, receitas, despesas, transferências e dashboard de previsão financeira. O repositório contém dois projetos independentes, sem workspace npm ou orquestração na raiz.

Documentação baseada na leitura do código em **11/11/2026**. “Implementado” significa localizado no código, sem implicar validação ponta a ponta. Requisitos de evolução são propostas identificadas separadamente do comportamento atual.

## Documentos de referência

| Documento | Conteúdo |
| --- | --- |
| [Backend](backend/README.md) | Arquitetura, modelo Prisma, repositórios, services, controllers, routers, validações e contratos HTTP |
| [Frontend](frontend/README.md) | Arquitetura, rotas, páginas, componentes, hooks, estado e cobertura da API |
| [Especificação de evolução](SPEC.md) | Lacunas priorizadas, requisitos rastreáveis, decisões pendentes, critérios de aceite e próximos passos para agentes |

## Estrutura macro

```text
organiza-ai/
├── README.md                  # Visão macro e execução
├── SPEC.md                    # Requisitos propostos e plano de evolução
├── LICENSE
├── backend/
│   ├── package.json           # Dependências/scripts próprios
│   ├── prisma.config.ts
│   ├── prisma/
│   │   ├── schema.prisma      # Seis modelos persistidos
│   │   ├── migrations/        # Uma migração inicial
│   │   └── seed.js            # Status ACTIVE e usuário local
│   └── src/
│       ├── server.js          # Inicialização HTTP
│       ├── app.js             # Express e middlewares
│       ├── routes/            # Routers e composição das dependências
│       ├── controllers/       # Entrada/saída HTTP
│       ├── services/          # Casos de uso e CRUD
│       ├── repositories/      # Acesso ao Prisma
│       ├── validations/       # Zod e um teste unitário
│       ├── middleware/
│       ├── config/
│       ├── lib/
│       └── utils/
└── frontend/
    ├── package.json           # Dependências/scripts próprios
    ├── index.html
    ├── vite.config.js
    ├── public/                # SVGs
    └── src/
        ├── main.jsx          # React, router e provider
        ├── App.jsx           # Árvore de rotas
        ├── api/              # Axios
        ├── state/            # Autenticação e useAuth
        ├── components/       # Layout, proteção e CRUD
        ├── pages/            # Seis páginas
        ├── utils/            # Formatação
        └── index.css         # Estilos globais
```

```mermaid
flowchart LR
  UI[React SPA] -->|Axios /api + Bearer JWT| API[Express]
  API --> Routes[Routes e middlewares]
  Routes --> Controllers[Controllers]
  Controllers --> Services[Services]
  Services --> Repositories[Repositories]
  Repositories --> Prisma[Prisma Client]
  Services -->|DashboardService diretamente| Prisma
  Prisma --> DB[(SQLite)]
```

Backend em Node.js/CommonJS, Express, Prisma e SQLite, organizado em camadas com CRUD por classes base e injeção manual de dependências. Frontend SPA React/JavaScript com Context API para autenticação e estado local nas páginas. Não há evidência de DDD completo, Clean Architecture, microserviços ou CQRS.

## Estado funcional

| Capacidade | Backend | Frontend | Principal lacuna |
| --- | --- | --- | --- |
| Cadastro/login | JWT e bcrypt | Formulário com alternância | Ciclo de sessão incompleto |
| Usuários/status | CRUD autenticado | Usuários como opções de contas | Sem autorização por papel; CRUD de users pode devolver hash |
| Contas | CRUD | Lista/formulário | Proprietário selecionável; saldo manual |
| Receitas/despesas | CRUD e filtros | Lista/formulário | Sem atualização de saldo; filtros não expostos na UI |
| Transferências | CRUD e filtros | Lista/formulário | Sem execução financeira transacional |
| Dashboard | Agregações | Totais previstos e saldos | Dados globais e problemas de datas |

JWT não impõe propriedade dos registros. Os bloqueadores e suas evidências estão em [SPEC.md](SPEC.md): isolamento de dados, exposição de hash, serialização de datas e regras financeiras.

## Execução local

Cada projeto usa instalação, lockfile e terminal próprios. Os comandos são instruções de preparação; esta varredura não executou instalação, migração ou seed.

### Backend

Criar `backend/.env` local: não há `.env.example` versionado.

```dotenv
DATABASE_URL="file:./dev.db"
PORT=3000
JWT_SECRET="substitua-por-um-segredo-local"
JWT_EXPIRES_IN="1d"
```

```sh
cd backend
npm install
npm run prisma:migrate
npm run seed
npm run dev
```

`postinstall` gera o Prisma Client; `npm run prisma:generate` permite geração explícita. Confirmar o arquivo SQLite resolvido pela configuração Prisma antes de usar banco existente. O seed cria/atualiza ACTIVE e `testuser` / `Test1234!`, redefinindo a senha se o usuário já existir; destina-se ao ambiente local.

API padrão: `http://localhost:3000/api`. Health público: `GET http://localhost:3000/health`, sem consulta ao banco.

### Frontend

```sh
cd frontend
npm install
npm run dev
```

`VITE_API_URL` pode ser definido no `.env` do frontend, com padrão `http://localhost:3000/api`. Usar a URL exibida pelo Vite; não há porta customizada. Variáveis VITE são expostas ao cliente e não devem conter segredos.

### Verificações disponíveis

| Projeto | Comandos | Cobertura atual |
| --- | --- | --- |
| Backend | `npm test` | Um teste de rejeição de transferência para a mesma conta |
| Frontend | `npm run lint`, `npm run build` | Análise estática e empacotamento; sem teste funcional configurado |

Não há CI, contêineres, deploy, contrato OpenAPI ou tipos compartilhados implementados. BrowserRouter exige fallback da hospedagem para index.html em rotas internas.

## Desenvolvimento orientado por especificação

Ler este mapa, o documento do projeto afetado e o requisito em [SPEC.md](SPEC.md). Fechar decisões de contrato, implementar uma fatia vertical e verificar critérios de aceite com testes relevantes. Atualizar documentação e contrato na mesma mudança. Sempre confrontar esta fotografia com o código mais recente antes de executar os próximos passos.
