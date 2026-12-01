# Especificação de evolução — Organiza AI

Referência: **11/11/2026**. Este documento orienta desenvolvimento spec-driven a partir da varredura. As regras de destino são **propostas**, não funcionalidades entregues ou decisões de produto já aprovadas. Contratos atuais: [backend](backend/README.md) e [frontend](frontend/README.md).

## 1. Objetivo, estados e prioridades

Completar os fluxos existentes com isolamento por usuário, correção financeira e contratos testáveis antes de ampliar produto. Nenhuma integração de IA foi encontrada no código.

Estados: implementado (localizado), parcial (existe com lacunas), não implementado (ausente), decisão pendente (destino a definir). Não marcar requisito concluído por estar documentado.

| ID | Prioridade | Estado atual | Entrega proposta | Dependência |
| --- | --- | --- | --- | --- |
| SEC-001 | P0 | Não implementado | Propriedade e autorização | Definir gestão users/status |
| SEC-002 | P0 | Parcial | Usuário sem hash e configuração segura | Nenhuma para remover password |
| DATA-001 | P0 | Parcial | Datas/números/null e validação de estado final | Fuso e precisão a decidir |
| FIN-001 | P1 | Não implementado | Saldo consistente e operações atômicas | SEC-001, DATA-001 e decisões financeiras |
| API-001 | P1 | Parcial | Erros, params/query, paginação e contrato | SEC-001 e DATA-001 |
| AUTH-001 | P1 | Parcial | Sessão consultável e expiração | SEC-001/002 e política de sessão |
| UI-001 | P1 | Parcial | Formulários/feedback consistentes | DATA-001 e contratos afetados |
| UI-002 | P2 | Parcial | Filtros e cobertura acordada | API-001; FIN-001 quando aplicável |
| OPS-001 | P2 | Parcial | Setup, CI e operação | Ambiente de entrega a definir |

P0: antes de considerar uso multiusuário. P1: completar consistência central. P2: experiência e operação. A ordem é recomendação técnica, não autorização para implementar todas as propostas nesta tarefa de documentação.

## 2. SEC-001 — propriedade e autorização

**Evidência:** req.user não chega aos services/repositories de CRUD/dashboard; Account aceita userId arbitrário; movimentos aceitam qualquer conta. Users/status têm CRUD para qualquer token válido.

**Destino proposto:** usuário autenticado determina proprietário financeiro. Receitas/despesas pertencem ao dono de relatedAccount; transferência exige propriedade de ambas as contas. List/get/create/update/delete e dashboard aplicam o mesmo escopo. Corpo não permite atribuir conta a outro usuário.

**Decisão:** haverá administradores? Se sim, definir papéis, modelo e permissões antes de gestão global. Sem decisão, não criar telas administrativas. Acordar 403 ou 404 para recurso alheio; recomendação 404 para não revelar existência.

**Critérios de aceite:**

1. Dados usuários A/B, quando A lista dados ou consulta resumo, nenhum dado de B é retornado.
2. A não consulta/altera/exclui ID de B; recusa mantém banco inalterado.
3. A não cria/reassocia registro com userId ou conta de B.
4. Transferência valida propriedade das duas contas inclusive em PUT parcial.
5. Gestão global de users/status exige permissão explícita; AccountsPage deixa de exigir lista global de usuários no fluxo pessoal.

**Verificação:** integração HTTP com dois usuários e banco isolado, todos os métodos/recursos e dashboard; não testar apenas listagem.

## 3. SEC-002 — credenciais e configuração

**Evidência:** CRUD users retorna password/hash; somente AuthService sanitiza; secret tem fallback change-me; status não controla login.

**Destino proposto:** projeção/DTO de usuário sem password em qualquer resposta; validar configuração do ambiente de entrega; definir bloqueio de conta inativa e efeito em tokens existentes.

**Aceite:** list/get/create/update users e login/register não contêm password em nenhum nível; unicidade concorrente de email/username vira conflito documentado; configuração inválida impede início no ambiente acordado; regra de status definida e testada. Não registrar senha/hash/token em logs. Seed permanece local e explícito.

**Verificação:** testes de cada resposta de usuário e dos modos de configuração. Remover exposição do hash não depende da decisão de papéis.

## 4. DATA-001 — dados e tempo

**Evidência:** serialize(Date) gera {}; UI envia vazios; endDate usa início do dia; transferência parcial não compara estado persistido.

**Contrato proposto:**

- Datas ISO 8601 com offset/UTC; serializador preserva Date. Opcionais aceitam null/omissão; UI normaliza vazio antes de chamar API.
- Distinguir pendente (effectiveDate=null) de realizado zero; definir semântica de actualAmount e permitir limpar opcionais com null.
- Intervalos de dias cobrem todo o período no fuso de negócio escolhido; recomendação: fim inclusivo da UI convertido em limite exclusivo do próximo dia. Registrar semântica antes de alterar contrato.
- Params/queries validados; ID positivo inteiro e intervalo inválido geram 400 antes do Prisma. Se adotado completed=false, deve selecionar pendentes explicitamente.
- Transferência valida entidade final (persistido + payload), não só os dois IDs recebidos juntos.

**Decisões:** fuso por usuário/conta ou global; moeda e escala; transporte monetário (string decimal ou representação sem perda); zero/negativos; effectiveDate futura; realizado sem actualAmount.

**Aceite:** criar/ler/editar preserva instante; nenhuma data retorna {}; vazio opcional não vira zero; limpar campo persiste null; filtros incluem fim do último dia; intervalo inválido é 400; update de apenas origem/destino não iguala a outra conta. Cobrir zero, null, frações e mudança de mês.

**Camadas:** serialize/validations/controllers/filtros backend; normalizadores, CrudPage e DashboardPage frontend. Conferir login/register para uniformidade de datas.

## 5. FIN-001 — saldos e transações

**Evidência:** BaseCrudService não atualiza currentBalance; saldo editável no formulário; não existe transação financeira nos services.

**Invariante candidata, dependente de decisão:**

```text
saldo = saldoInicial
      + receitasEfetivadas(actualAmount)
      - despesasEfetivadas(actualAmount)
      + transferênciasRecebidasEfetivadas(amount)
      - transferênciasEnviadasEfetivadas(amount)
```

**Decisões:** saldo calculado em leitura ou materializado; exigir actualAmount para efetivar; permitir negativo; editar/excluir realizado ou exigir estorno; conta inativa; alteração de saldoInicial; reconciliação do currentBalance já existente. Definir se PUT basta ou criar endpoints de efetivação/estorno (inexistentes hoje).

**Destino proposto:** saldo não é editado livremente pelo cliente; services financeiros específicos validam regras. Movimento e efeitos são atômicos. Edição considera efeito anterior/novo; materialização exige débito/crédito na mesma transação.

**Aceite:**

1. Pendente não altera saldo; efetivação aplica efeito exatamente uma vez.
2. Repetir PUT não duplica efeito; editar valor/conta aplica diferença correta.
3. Excluir/estornar obedece política definida e mantém invariante.
4. Falha entre débito/crédito reverte tudo; concorrência não perde atualização.
5. Contas/dashboard mostram saldos consistentes e UI não edita currentBalance arbitrariamente.
6. Migração/reconciliação dos saldos anteriores é documentada e testada.

**Verificação:** banco/transações reais; pendente→realizado, realizado→pendente se permitido, troca de conta/valor, falha e concorrência. Testes devem verificar saldo persistido, não só chamadas internas.

## 6. API-001 — contrato verificável

**Destino proposto:** schemas params/query, erros uniformes sem mensagem interna Prisma e contrato executável (por exemplo OpenAPI). Definir paginação/ordenação estável e adaptar consumidores de array direto juntos.

**Aceite:** ID/query inválidos e intervalo invertido → 400; ausente → 404; duplicidade → 409; FK/exclusão restrita → erro de negócio documentado; inesperado sem detalhes internos. Rota desconhecida/rate limit seguem envelope acordado. Testes de contrato cobrem recursos/status. Paginação não quebra CrudPage ou seletores que hoje carregam tudo.

**Decisões:** envelope, política de FK, limites, compatibilidade/versionamento. GET por ID sem tela não cria obrigação de página de detalhe.

## 7. AUTH-001 — sessão

**Destino proposto:** endpoint consultável da sessão (sugestão /api/auth/me, ainda inexistente) e tratamento de expiração. Bootstrap tolera storage corrompido e distingue loading/autenticado/anônimo. Refresh, revogação, recuperação e troca de senha dependem de decisão e novos contratos.

**Aceite mínimo:** inválido/expirado encerra sessão com feedback/navegação coerentes; sem token não carrega recursos protegidos; JSON inválido não quebra app; sessão retornada sem hash. Se houver refresh, definir/testar rotação, falha e concorrência antes de retries.

Backend precede consumidor. ProtectedRoute é navegação; autorização permanece na API.

## 8. UI-001 — formulários e falhas

**Destino proposto:** estados loading/empty/error/success, tratamento de GET/DELETE, prevenção de envio duplicado, validação por campo, normalização e política de confirmação de exclusão alinhada a FIN-001.

**Aceite:**

- Carregamentos/gravações têm feedback e recuperação; reload que falha após gravação não é reportado como gravação malsucedida.
- Pendente é criado com opcionais vazios; edição preserva null/valor/instante e aceita frações na precisão escolhida.
- UI evita origem=destino, com validação equivalente no servidor.
- Contas usam sessão após SEC-001 e saldo consistente após FIN-001; active tem default intencional.
- Erros de validação aparecem junto ao campo; teclado, foco, feedback acessível e tela pequena são verificados.

**Verificação:** componentes e fluxo login→conta→lançamento pendente→edição→transferência→falha de exclusão→dashboard. Ferramenta de testes frontend ainda a escolher; não há suíte configurada.

## 9. UI-002 — filtros e cobertura

**Destino proposto:** intervalo/conclusão nas listas de movimentos; paginação/ordenação quando API-001 existir. Decidir detalhes de transferências e totais realizados no dashboard.

**Aceite:** UI gera query correta; pendentes/concluídos obedecem semântica; resposta antiga não sobrescreve filtro mais recente; paginação mantém seletores corretos.

Gestão de users/status e perfil é condicional à autorização/contratos. Não criar telas automaticamente para toda rota. Categoria, orçamento, recorrência, anexos, importação e IA estão fora do escopo implementado e precisam de especificações próprias.

## 10. OPS-001 — reprodução e operação

**Destino proposto:** env.example sem segredos reais; versão Node validada; CI com backend tests, frontend lint/build e contratos; separar migração de desenvolvimento de entrega; definir hospedagem API/SPA, CORS, backup e shutdown.

**Aceite:** checkout limpo inicia pelas instruções; exemplos correspondem às variáveis usadas; CI usa banco isolado; seed não roda automaticamente em produção; distinguir health/readiness se ambos existirem; deep links funcionam na hospedagem acordada. Infraestrutura não existe atualmente.

## 11. Próximas fatias recomendadas

1. **Dados e credenciais:** regressão Date/null, correção de serialize, projeção sem password e normalização mínima dos formulários.
2. **Isolamento:** contexto autenticado em CRUD/relações/dashboard, ajuste de AccountsPage e testes com dois usuários.
3. **Finanças:** resolver decisões FIN-001, implementar services/transações, reconciliação e adaptação UI/dashboard.
4. **Contrato e sessão:** params/query/erros, contrato executável, sessão e consumidores; antecipar partes exigidas pelas fatias anteriores.
5. **Experiência e operação:** filtros, paginação, feedback completo, CI e deploy definido.

Remoção de password e correção de Date podem avançar sem decidir moeda ou administração. Mudanças no modelo financeiro/de autorização exigem registrar as decisões associadas.

## 12. Procedimento para agentes de código

1. Ler mapa e documento do projeto; conferir requisito contra código atual.
2. Especificar fatia com ID, comportamento atual/destino, entradas/saídas, invariantes, limites, critérios e arquivos.
3. Fechar decisões de contrato/produto, registrando escolha e consequência; não inventar moeda/papéis silenciosamente.
4. Implementar backend/consumidores coordenados, testar comportamento com banco isolado sem alterar banco do usuário e executar verificações pertinentes.
5. Atualizar documentação/contrato/estado com evidência; distinguir não executado, falhou e passou.

Modelo de especificação de mudança:

```markdown
### <ID> — <título>
Estado: proposta | em implementação | concluída
Problema/evidência:
Comportamento desejado:
Entrada/saída e erros:
Invariantes/limites:
Decisões:
Critérios Dado/Quando/Então:
Arquivos/dependências:
Verificação executada/resultados:
Impacto em dados/compatibilidade:
Fora de escopo:
```

Concluído exige critérios com evidência, testes relevantes aprovados, integração atualizada, documentação coerente e impacto em dados registrado. Não inferir conclusão por build. Registrar parcial se houver bloqueio ou verificação pendente.

## 13. Limites da varredura

Foram lidos fontes backend/frontend, schema, migração, seed, configurações, manifests e teste. Não foram lidos segredos do .env, executadas migrações/seed ou alterado código de aplicação. Achados são de inspeção estática, sem teste exploratório no navegador ou banco. A chamada npm --version encontrou EPERM no ambiente desta sessão; não há execução de testes/build/lint a reportar. Conferência documental não equivale a validação funcional.
