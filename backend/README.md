# Backend — referência técnica e contratos

Base da análise: fontes em **11/11/2026**. Este documento descreve o estado implementado. [SPEC.md](../SPEC.md) contém requisitos propostos, prioridades, decisões e critérios de aceite. Não houve alteração do código de aplicação nesta documentação.

## 1. Stack e arquitetura

Faixas declaradas em package.json: Express `^5.2.1`, Prisma/Client `^6.16.0`, Zod `^4.4.3`, jsonwebtoken `^9.0.3`, bcryptjs `^3.0.3`, cors e express-rate-limit. Jest e Supertest estão nas dependências de desenvolvimento; apenas Jest é usado no teste localizado. As faixas não garantem a versão instalada.

Fluxo principal: `server → app → routes → middlewares → controller → service → repository → Prisma → SQLite`. O DashboardService acessa Prisma diretamente; AuthService acessa `userStatusRepository.model`. Não existe contêiner de injeção: `buildRouter()` instancia e conecta objetos manualmente.

| Local | Responsabilidade |
| --- | --- |
| `src/server.js` | Executa app.listen(port); sem encerramento gracioso |
| `src/app.js` | CORS aberto, JSON, /health, /api e errorHandler |
| `src/config/env.js` | dotenv; PORT padrão 3000, JWT_SECRET `change-me`, JWT_EXPIRES_IN `1d`; sem validação de ambiente |
| `src/lib/prisma.js` | Instância compartilhada de PrismaClient |
| `src/routes/index.js` | Composição de dependências, autenticação e montagem dos endpoints |
| `src/routes/entityRoutes.js` | Factory createEntityRouter com cinco operações CRUD |
| `src/validations/` | Schemas Zod de escrita; não valida params ou query |
| `src/middleware/` | Autenticação, validação e erros |
| `src/utils/` | ApiError, asyncHandler e serialize |

Padrões observados: Repository, Service Layer, controllers HTTP, factory de router, herança de CRUD e injeção por construtor. As abstrações recebem parâmetros próximos ao Prisma; não há interfaces ou entidades de domínio independentes. Não classificar como DDD ou Clean Architecture completos.

## 2. Modelo Prisma

Fonte autoritativa: [prisma/schema.prisma](prisma/schema.prisma). Os seis models representam entidades persistidas, não classes de domínio implementadas manualmente. **Todos** têm `id Int @id @default(autoincrement())`, `createdAt DateTime @default(now())` e `updatedAt DateTime @updatedAt`. A tabela completa os campos escalares; `?` indica anulável.

| Modelo | Campos além de id/timestamps | Descrição |
| --- | --- | --- |
| User | `username String @unique`, `password String`, `email String @unique`, `userStatusId Int?` | Identidade; password recebe hash bcrypt nos services |
| UserStatus | `code String @unique`, `title String` | Catálogo de status, sem enum ou bloqueio de login por status |
| Account | `code String`, `title String`, `active Boolean @default(true)`, `color String?`, `initialBalance Decimal @default(0)`, `currentBalance Decimal @default(0)`, `userId Int` | Conta de um usuário; `@@unique([userId, code])` |
| Income | `description String`, `expectedAmount Decimal`, `actualAmount Decimal?`, `scheduledDate DateTime`, `effectiveDate DateTime?`, `relatedAccountId Int` | Receita prevista/efetivada, sem estado explícito ou efeito automático no saldo |
| Expense | Mesmos campos e tipos escalares de Income | Despesa prevista/efetivada |
| Transfer | `description String`, `amount Decimal`, `sourceAccountId Int`, `destinationAccountId Int`, `scheduledDate DateTime`, `effectiveDate DateTime?` | Transferência sem execução financeira transacional |

### Relações completas

| Relação | Campos de navegação | Cardinalidade |
| --- | --- | --- |
| Status/usuário | UserStatus.users / User.userStatus | Status 1:N usuários; status do usuário opcional |
| Usuário/conta | User.accounts / Account.user | Usuário 1:N contas; usuário obrigatório na conta |
| Conta/receita | Account.incomes / Income.relatedAccount | Conta 1:N receitas |
| Conta/despesa | Account.expenses / Expense.relatedAccount | Conta 1:N despesas |
| Conta/transferência de saída | Account.transfersFromSource / Transfer.sourceAccount | Conta 1:N transferências; relação nomeada sourceAccount |
| Conta/transferência de entrada | Account.transfersToDest / Transfer.destinationAccount | Conta 1:N transferências; relação nomeada destinationAccount |

```mermaid
erDiagram
  UserStatus o|--o{ User : classifica
  User ||--o{ Account : possui
  Account ||--o{ Income : recebe
  Account ||--o{ Expense : paga
  Account ||--o{ Transfer : origem
  Account ||--o{ Transfer : destino
```

Uma migração: `prisma/migrations/20260626160649_init/migration.sql`. Cria as seis tabelas e os índices únicos descritos acima. FK opcional User.userStatusId usa ON DELETE SET NULL; FKs obrigatórias usam RESTRICT; todas usam ON UPDATE CASCADE. Não há soft delete, cascata de exclusão de movimentos ou índices de data explícitos.

Provider SQLite, DATABASE_URL referenciada no schema e em prisma.config.ts. Decimal é convertido em Number na API, sem regra explícita de precisão/arredondamento. Não há moeda, categorias, recorrências, orçamento ou auditoria de negócio; timestamps não substituem histórico de alterações.

## 3. Repositórios implementados

| Classe/arquivo | Métodos e comportamento |
| --- | --- |
| BaseRepository — `src/repositories/baseRepository.js` | findMany(params), findUnique(id, params), create(data, params), update(id, data, params), delete(id); delegam ao model Prisma |
| UserRepository — `src/repositories/userRepository.js` | Estende BaseRepository; findByUsernameOrEmail(value) faz findFirst com OR username/email, sem include de status |

Instâncias montadas em routes/index.js: UserRepository(prisma.user) e cinco BaseRepository para userStatus/account/income/expense/transfer. **Não existem** AccountRepository, IncomeRepository, ExpenseRepository ou TransferRepository específicos. Nenhum repositório aplica escopo do usuário autenticado.

## 4. Services e controllers

| Service | Implementação |
| --- | --- |
| BaseCrudService | list recebe where e include; getById lança 404 se ausente; create delega; update/delete verificam existência antes de persistir |
| UserService | Estende CRUD; bcrypt com custo 10 em create e update de password; não remove hash da resposta |
| AuthService | register verifica username/email, usa ACTIVE se existir e status não informado, aplica hash e retorna token/usuário sanitizado; login compara hash; JWT leva sub e username |
| DashboardService | Promise.all para somas previstas, transferências efetivadas e contas; usa Prisma diretamente; não filtra usuário |

| Controller | Handlers e resultado |
| --- | --- |
| BaseCrudController | list 200 array; getById 200 objeto; create 201; update 200; delete 204 sem corpo; IDs via Number e entidades via serialize |
| AuthController | register 201 e login 200 com `{ token, user }`, sem serialize |
| DashboardController | summary 200; query dates via Date; início padrão usa dia 1 preservando horário atual, fim padrão agora |

Não existem services/controllers financeiros especializados. O CRUD de lançamentos apenas grava os campos; não atualiza saldos.

### Includes das entidades

| Recurso | Relações em list/get/create/update |
| --- | --- |
| users | userStatus completo, com escalares de User inclusive password |
| user-statuses | Nenhuma |
| accounts | user: id/username |
| incomes/expenses | relatedAccount: id/title |
| transfers | sourceAccount e destinationAccount: id/title |

Registro inclui userStatus; login retorna apenas escalares do usuário, sem password. Não há DTO uniforme entre as duas respostas de autenticação.

## 5. Routers e contrato HTTP atual

Prefixo `/api`, exceto `/health`. buildRouter monta auth pública com rate limit e validação; depois `router.use(auth)` protege os recursos seguintes. JWT válido é a única autorização; req.user não é usado para limitar os dados.

| Método | Caminho | Entrada | Saída |
| --- | --- | --- | --- |
| GET | /health | Público | 200 `{ "status": "ok" }`; não consulta banco |
| POST | /api/auth/register | username/email/password; userStatusId opcional | 201 `{ token, user }` |
| POST | /api/auth/login | identity/password | 200 `{ token, user }` |
| GET | /api/dashboard/summary | startDate/endDate opcionais | 200 resumo |

Para **cada** prefixo `/api/users`, `/api/user-statuses`, `/api/accounts`, `/api/incomes`, `/api/expenses`, `/api/transfers`, createEntityRouter implementa:

| Método/sufixo | Entrada e comportamento | Resultado |
| --- | --- | --- |
| GET / | Filtros apenas onde configurados | 200 array direto, sem paginação |
| GET /:id | Number(req.params.id), sem schema | 200 objeto ou 404 se não existir |
| POST / | validate(createSchema) | 201 objeto |
| PUT /:id | validate(updateSchema); atualização parcial | 200 objeto |
| DELETE /:id | Verifica existência e remove | 204 sem corpo ou 404 |

Total: 34 combinações método/caminho (30 CRUD, 2 auth, dashboard e health). Não há PATCH, auth/me, refresh, logout no servidor ou endpoints de efetivação/estorno. PUT parcial não implementa substituição completa do recurso.

### Corpos e validações

| Recurso | Obrigatórios em create | Opcionais em create |
| --- | --- | --- |
| register/users | username string min 3; email válido; password min 6 | userStatusId inteiro positivo |
| login | identity/password strings não vazias | Nenhum |
| user-statuses | code/title strings não vazias | Nenhum |
| accounts | code/title não vazios; initialBalance/currentBalance números coercíveis; userId inteiro positivo | active boolean coercível; color string ou null |
| incomes/expenses | description não vazia; expectedAmount número coercível; scheduledDate data coercível; relatedAccountId inteiro positivo | actualAmount número ou null; effectiveDate data ou null |
| transfers | description não vazia; amount número coercível; sourceAccountId/destinationAccountId inteiros positivos; scheduledDate data coercível | effectiveDate data ou null |

Updates usam schema parcial com ao menos um campo reconhecido. Objetos Zod removem chaves desconhecidas. initialBalance/currentBalance são obrigatórios na API apesar dos defaults do banco. Não há restrição de valores monetários positivos, escala, formato de cor, conta ativa ou normalização de email/username.

Coerções: string numérica vazia pode virar zero; string `"false"` não equivale ao boolean false na coerção genérica. Opcional de data aceita omissão/null, mas string vazia não deve ser tratada como omissão. Transfer create rejeita origem=destino; update só compara se ambos os IDs vierem, permitindo violação ao alterar apenas um.

Exemplo de receita (a conta precisa existir):

```json
{
  "description": "Salário",
  "expectedAmount": 3500.50,
  "actualAmount": null,
  "scheduledDate": "2026-11-15T12:00:00.000Z",
  "effectiveDate": null,
  "relatedAccountId": 1
}
```

### Filtros e dashboard

GET incomes/expenses/transfers aceita startDate (gte) e endDate (lte) sobre **scheduledDate**. Apenas `completed=true` acrescenta effectiveDate não nulo. `completed=false` é ignorado. Não há validação de query, ordenação explícita, paginação, busca ou filtro por conta.

Dashboard soma expectedAmount de receitas/despesas por scheduledDate; transferências são selecionadas por scheduledDate e effectiveDate não nulo (mesmo se futura). Contas não são filtradas por período, active ou usuário. A data efetiva não é o eixo do filtro.

```text
{
  expectedIncome: number,          // soma esperada ou 0
  expectedExpenses: number,        // soma esperada ou 0
  completedTransfers: Transfer[], // includes de origem/destino
  accounts: [{ id, code, title, currentBalance, color, active }]
}
```

Não retorna totais realizados, histórico ou saldo calculado. Frontend calcula previsão líquida. YYYY-MM-DD em endDate torna o limite o início daquele dia, excluindo seu restante; início padrão do controller preserva hora/minuto/segundo atuais no dia 1.

### Middlewares, erros e serialização

- validate parseia body para req.validated. ZodError retorna 400 `{ message: "Validation error", details: issues }`.
- ApiError define status e `{ message, details: null | valor }`. Credenciais/token inválidos: 401; cadastro duplicado detectado: 409; entidade ausente: 404.
- Erros Prisma sem status viram 500 com mensagem interna, inclusive conflitos concorrentes, FK e exclusão restrita. IDs inválidos podem chegar ao Prisma. Rota inexistente usa fallback padrão Express, sem envelope JSON customizado.
- Login/registro compartilham rate limit de 10 por 60 segundos por chave padrão/IP. O 429 não usa ApiError.
- auth verifica assinatura/expiração JWT e grava req.user; não verifica usuário/status atual, papéis ou revogação.
- **Defeito por inspeção:** serialize converte Decimal em Number, mas trata Date como objeto genérico. Como Object.entries(Date) é vazio, datas tornam-se `{}` nos CRUDs e nas transferências do dashboard. Auth usa res.json diretamente e preserva ISO nativo. Correção proposta em DATA-001.

## 6. Convenções de nomenclatura e projeto

| Elemento | Convenção observada |
| --- | --- |
| Classes/modelos | PascalCase singular: UserService, Account |
| Arquivos JS backend | camelCase: baseRepository.js, entityValidation.js |
| Campos/métodos | camelCase; FKs terminam em Id |
| Rotas | Substantivos plurais; kebab-case em user-statuses; agrupamentos auth/dashboard |
| Módulos | CommonJS; exceção prisma.config.ts com import/TypeScript |
| Estilo | Predominam aspas simples, dois espaços, sem ponto e vírgula; seed/config têm variações |
| Testes | Jest em src/validations/__tests__/*.test.js |

Não há lint/formatter backend configurado. Manter estilo local. Orientação proposta: HTTP em controllers, regras em services, persistência em repositories; criar services financeiros para FIN-001 em vez de colocar regras de saldo no controller ou frontend. Não há convenção de commits ou branches definida no repositório inspecionado.

## 7. O que falta implementar

| Referência | Lacuna | Camadas afetadas |
| --- | --- | --- |
| SEC-001 | Isolamento, propriedade das relações e autorização users/status | auth, routes, services/repositories, dashboard |
| SEC-002 | Remoção de hash em CRUD users, configuração segura e política de status | UserService/DTOs, config, AuthService |
| DATA-001 | Date/null/número, params/query, intervalo e estado final de transferência | serialize, validations, controllers, filtros |
| FIN-001 | Saldo consistente, transações, efetivação e estorno definidos | Services financeiros a criar e persistência |
| API-001 | Erros de domínio, paginação e contrato verificável | errors, schemas, routers |
| AUTH-001 | Sessão consultável e expiração; demais fluxos a decidir | auth e contratos futuros |
| OPS-001 | env.example, CI, deploy, shutdown e operação | config/server/infraestrutura |

Critérios verificáveis e decisões estão em [SPEC.md](../SPEC.md). Categorias, recorrências, orçamento e IA não são requisitos já aprovados.

## 8. Execução e validação

Seguir [README macro](../README.md#execução-local). Scripts: dev (nodemon), start, prisma:generate, prisma:migrate, seed, test e postinstall (generate). Não há build ou lint.

Um único teste encontrado: transferCreateSchema rejeita origem=destino. Não há integração HTTP, testes de isolamento, autenticação, transações, dashboard ou datas. Supertest como dependência não equivale a cobertura existente. Nesta varredura não foram executados testes ou consultas ao banco; os achados são de inspeção estática.
