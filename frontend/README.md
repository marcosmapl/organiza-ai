# Frontend — referência técnica e integração

Base da análise: fontes em **11/11/2026**. O estado implementado está descrito abaixo; requisitos propostos em [SPEC.md](../SPEC.md) e contratos em [backend/README.md](../backend/README.md). Presença de uma chamada não comprova funcionamento ponta a ponta.

## 1. Arquitetura e stack

SPA React em JavaScript/JSX, módulos ES, Vite e React Router. Faixas do manifesto: React/React DOM `^19.2.7`, React Router DOM `^7.18.0`, Axios `^1.18.1`, Vite `^8.1.0`, plugin-react `^6.0.2`, Oxlint `^1.69.0`. @types não torna o projeto TypeScript; faixas não substituem versões resolvidas no lockfile.

Organização por responsabilidade: pages/components/state/api/utils. Componentes funcionais e hooks; Context API só para sessão; formulário e dados remotos em estado local. CRUD configurável reaproveita formulário/tabela. Não há Redux, biblioteca de query/cache, camada de services de domínio, schemas frontend ou design system.

```text
index.html → main.jsx
  StrictMode → BrowserRouter → AuthProvider → App
    /login → LoginPage
    / → ProtectedRoute → Layout → Outlet → página
    página → Axios client → Express API
```

| Local | Responsabilidade |
| --- | --- |
| src/main.jsx | Bootstrap/providers e CSS |
| src/App.jsx | Rotas e fallback |
| src/api/client.js | Axios baseURL e interceptor Bearer de request |
| src/state/ | Context/provider e único hook customizado useAuth |
| src/components/ | Layout, ProtectedRoute, CrudPage |
| src/pages/ | Seis páginas de autenticação e finanças |
| src/utils/formatters.js | Moeda/data |
| src/index.css | CSS global, tabelas, grids e responsividade |
| public/ | favicon.svg e icons.svg; favicon referenciado pelo HTML |
| vite.config.js | Plugin React; sem proxy, alias, porta ou testes customizados |
| .oxlintrc.json | Plugins react/oxc; rules-of-hooks como erro e only-export-components como aviso |

## 2. Rotas de interface

| Caminho | Página | Comportamento |
| --- | --- | --- |
| /login | LoginPage | Pública; alterna login/cadastro; com token redireciona a / |
| / | DashboardPage | Index de Layout protegido |
| /accounts | AccountsPage | Protegida, CRUD de contas |
| /income | IncomePage | Protegida; API usa plural /incomes |
| /expenses | ExpensesPage | Protegida, CRUD de despesas |
| /transfers | TransfersPage | Protegida, CRUD de transferências |
| * | Navigate | Redireciona para /; proteção pode levar a /login |

Não há /register, detalhes por ID, perfil, usuários, status ou página 404. Edição ocorre na mesma página sem alterar URL. BrowserRouter requer fallback de hospedagem para index.html em deep links.

## 3. Páginas e fluxos

| Página | Dados e comportamento |
| --- | --- |
| LoginPage | useAuth.login envia identity/password; register envia username/email/password. Estado registering alterna modo; exibe message do servidor; sem estado de envio ou minLength alinhado ao backend |
| DashboardPage | GET /dashboard/summary com startDate/endDate. Intervalo inicial primeiro/último dia do mês, convertido para ISO e cortado para YYYY-MM-DD. Cards de previstos/diferença/contagem de transferências e lista de saldos |
| AccountsPage | GET /users para selecionar proprietário; CrudPage /accounts com code/title/active/color/initialBalance/currentBalance/userId |
| IncomePage | GET /accounts para opções; CrudPage /incomes com description/expectedAmount/actualAmount/scheduledDate/effectiveDate/relatedAccountId |
| ExpensesPage | Mesma configuração de IncomePage para /expenses |
| TransfersPage | GET /accounts para origem e destino; CrudPage /transfers com description/amount/sourceAccountId/destinationAccountId/scheduledDate/effectiveDate |

Tabelas: contas mostram código/título/saldo atual/status; receitas/despesas mostram descrição/previsto/data agendada/conta; transferências mostram descrição/valor/origem/destino/data agendada. Valor realizado e data efetiva aparecem nos formulários, mas não nas tabelas. O dashboard recebe transferências completas, porém mostra só quantidade.

Listas de contas não filtram active/propriedade. Opções carregam ao montar a página, sem cache ou sincronização entre telas. As quatro telas financeiras têm criação, edição e exclusão.

## 4. Componentes reutilizáveis

### CrudPage

| Prop | Contrato |
| --- | --- |
| title | Título e base da mensagem de sucesso |
| endpoint | Caminho relativo de GET/POST e base de PUT/DELETE por ID |
| fields | Array `{ name, label, type?, required?, options? }` |
| options | Array `{ value, label }` de select |
| columns | Array `{ label, key?, render? }`; render recebe item completo |

Estados: items, editingId, feedback, error e form. Checkbox inicia false; demais campos iniciam `""`. Isso cria conta com active=false na UI apesar do default true no Prisma. Submit envia form completo, inclusive opcionais vazios; POST cria, PUT atualiza; depois recarrega lista e reseta. GET espera array direto da API.

normalize ao editar: datetime-local via `new Date(valor).toISOString().slice(0,16)`; checkbox via Boolean; null/undefined viram vazio. A conversão usa UTC sem preservar a semântica local; com `{}` vindo do backend, toISOString pode lançar erro. Não há normalização de payload para números/null/datas antes do envio.

Submit captura erro e mostra somente response.data.message. Load e delete não capturam falhas. Delete é imediato; sem confirmação ou prevenção de clique repetido. Não há loading, empty state explícito, filtros, paginação ou ordenação. Mensagem singular usa title.slice(0,-1), produzindo texto incorreto em Income. Uma falha no reload após gravação pode aparecer como falha da operação já persistida.

### Layout e ProtectedRoute

Layout monta header/menu/logout e Outlet. NavLink usa array local de links. ProtectedRoute verifica apenas presença de token; não checa expiração, servidor ou permissões, nem preserva destino original. Proteção de UI não substitui autorização no servidor.

## 5. Hooks e estado

| Hook | Uso |
| --- | --- |
| useAuth (state/useAuth.js) | Único hook customizado: useContext(AuthContext), sem checagem de provider |
| useState | Sessão, formulário, modo, erros, listas, opções, intervalo e resumo |
| useEffect | Busca de opções/lista/resumo na montagem e dependências |
| useCallback | login/register/logout, load do CRUD, loadSummary do dashboard |
| useMemo | value do contexto, optionsCache e previsão líquida |
| useNavigate | Navegação após autenticação |

AuthContext é declarado em AuthContextValue.js. AuthProvider expõe `{ token, user, login, register, logout }`, lê/persiste localStorage nas chaves token/user. Logout apaga ambas. JSON.parse de user não tem proteção e pode quebrar bootstrap com storage corrompido. Não há sincronização entre abas, consulta de sessão, refresh ou resposta global de 401.

StrictMode envolve a árvore: efeitos devem tolerar reexecução em desenvolvimento. Não há cancelamento de request ou controle de resposta fora de ordem nas mudanças rápidas de filtro.

## 6. Integração e cobertura das rotas backend

Axios usa `VITE_API_URL` ou `http://localhost:3000/api`. Interceptor lê token do storage a cada request e adiciona Authorization quando existir, inclusive auth. Não há timeout, retry, transformação de payload ou interceptor de resposta configurado.

| API backend | Consumo atual | Cobertura/lacuna |
| --- | --- | --- |
| POST /auth/login | LoginPage/AuthProvider | Implementado |
| POST /auth/register | LoginPage/AuthProvider | Implementado na mesma tela, sem userStatusId |
| GET /users | AccountsPage | Só opções; resposta pode incluir hash |
| GET /users/:id e POST/PUT/DELETE users | Nenhum | Sem gestão de usuários; depende de autorização |
| Cinco endpoints /user-statuses | Nenhum | Sem UI; papel/gestão a decidir |
| GET/POST /accounts e PUT/DELETE /accounts/:id | AccountsPage/CrudPage | Fluxo presente; GET também abastece seletores |
| GET /accounts/:id | Nenhum | Edição usa item da lista |
| GET/POST /incomes e PUT/DELETE /incomes/:id | IncomePage/CrudPage | Presente, sem filtros na UI |
| GET /incomes/:id | Nenhum | Sem detalhe próprio |
| GET/POST /expenses e PUT/DELETE /expenses/:id | ExpensesPage/CrudPage | Presente, sem filtros na UI |
| GET /expenses/:id | Nenhum | Sem detalhe próprio |
| GET/POST /transfers e PUT/DELETE /transfers/:id | TransfersPage/CrudPage | Presente; mesmos IDs disponíveis em origem/destino |
| GET /transfers/:id | Nenhum | Sem detalhe próprio |
| GET /dashboard/summary | DashboardPage | Filtro consumido; transferências só contadas |
| GET /health (fora de /api) | Nenhum | Operacional; não demanda tela de produto |

Não consumir rota não implica obrigatoriedade de criar página. Detalhes podem continuar sem tela; gestão de users/status exige decisão de produto e permissões. Perfil, recuperação, refresh e sessão atual não têm endpoints backend existentes.

Movimentos suportam startDate/endDate/completed=true no backend, sem controles na UI. completed=false não filtra pendentes no backend atual. Paginação, busca, filtro por conta e totais realizados precisam de novos contratos servidor antes da integração.

## 7. Incompatibilidades e funcionalidades ausentes

| Problema observado | Efeito derivado do código | Requisito |
| --- | --- | --- |
| Backend serializa Date como {} | Datas inválidas e edição pode falhar | DATA-001 |
| Campos opcionais enviados vazios | actualAmount pode virar 0; effectiveDate pode causar 400 | DATA-001/UI-001 |
| datetime-local transformado por UTC | Possível deslocamento do horário ao editar | DATA-001/UI-001 |
| endDate YYYY-MM-DD vira meia-noite | Dashboard pode excluir restante do último dia | DATA-001 |
| Proprietário selecionável/lista global | Reflete ausência de isolamento no servidor | SEC-001 |
| Saldo manual e CRUD sem efeito financeiro | Saldos não acompanham lançamentos | FIN-001 |
| Token expirado preservado | UI permanece protegida só por presença e calls falham 401 | AUTH-001 |
| GET/DELETE sem captura | Falhas não explicadas ao usuário | UI-001 |
| Inputs number sem step/min | Frações podem ser barradas pelo step padrão 1; negativos não restringidos pela aplicação | FIN-001/UI-001 |

money usa en-US/USD fixos; dateTime usa locale/fuso do navegador. HTML tem lang=en e title=frontend; UI em inglês. Não há decisão persistida de moeda/fuso/idioma: documentação em português não significa BRL como regra de produto.

## 8. Convenções e orientação de projeto

Componentes/arquivos JSX PascalCase; páginas com sufixo Page; hooks começam com use; funções e utilitários camelCase. Componentes têm default export; provider/context/hook usam named exports. Imports normalmente omitem extensão, exceto no bootstrap. Predominam aspas simples, dois espaços e ausência de ponto e vírgula. CSS global com classes simples e kebab-case.

Proposta: manter páginas como composição, extrair normalizadores e feedback compartilhado; introduzir hooks de dados quando responsabilidade reutilizável estiver clara. Não reestruturar toda a aplicação ou adicionar store global sem requisito. Corrigir contratos/autorização antes de expandir telas administrativas.

Próximos passos: DATA-001 e normalização UI-001; SEC-001 e contas da sessão; AUTH-001 e tratamento de expiração; FIN-001 e saldos; UI-002 com filtros/cobertura acordada. Critérios em [SPEC.md](../SPEC.md).

## 9. Execução e qualidade

Seguir [README macro](../README.md#execução-local). Scripts: dev, build, lint e preview. Não há script test, testes de componentes ou E2E. Build/lint não verificam contratos HTTP ou regras financeiras. Sem proxy Vite; VITE_API_URL precisa apontar a API acessível pelo navegador. Preview serve o build local.

CSS implementa grids adaptáveis, overflow horizontal em tabela e header em coluna abaixo de 640px. Não houve auditoria visual, de acessibilidade ou dispositivo. Verificar teclado, foco, feedback acessível e telas pequenas em UI-001. Esta varredura não executou interface, testes, lint ou build.
