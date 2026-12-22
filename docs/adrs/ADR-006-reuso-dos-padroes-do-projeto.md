# ADR-006: Reuso dos padrões existentes do projeto

- **Data do registro:** 22/12/2026
- **Decisores:** Larissa (Tech Lead), Bruno (Pedidos), Diego (Plataforma)
- **ADRs relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md)

## Status

Aceito. Decidido na reunião técnica ([09:30] Larissa).

## Contexto

O OMS já tem convenções estáveis. Cada domínio é um módulo em `src/modules`, com controller, service, repository, routes e schemas ([09:27] Bruno). Erros, logs, validação e autorização são centralizados. A feature de webhooks traz um módulo novo e um processo novo, e a equipe precisava decidir se eles seguiriam essas convenções ou teriam estrutura própria.

## Decisão

Construir os webhooks como **mais um módulo do projeto**, com reuso máximo do que existe ([09:30] Larissa).

| Padrão | Onde está hoje | Como os webhooks usam |
|---|---|---|
| Estrutura de módulo | `src/modules/orders/order.routes.ts` e demais arquivos do módulo | Módulo `src/modules/webhooks` (a criar), com as mesmas camadas ([09:27] Bruno) |
| Classes de erro | `src/shared/errors/http-errors.ts` | Classes novas derivadas de `AppError`, com códigos de prefixo `WEBHOOK_` ([09:29] Larissa) |
| Validação com Zod | `src/modules/orders/order.schemas.ts` e `src/middlewares/validate.middleware.ts` | Schemas próprios do módulo, aplicados nas rotas ([09:30] Larissa) |
| Tratamento de erro | `src/middlewares/error.middleware.ts` | Sem mudança: já trata `AppError`, Zod e Prisma ([09:29] Bruno) |
| Logger Pino | `src/shared/logger/index.ts` | O mesmo logger, na API e no worker ([09:29] Bruno) |
| Autorização | `src/middlewares/auth.middleware.ts` | `requireRole` na rota de replay ([09:36] Larissa) |

A integração com pedidos é uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)`, que o `OrderService` chama com o `tx` da transação aberta ([09:41] Bruno).

## Alternativas Consideradas

### Injetar o repository de webhooks no `OrderService`

- **A favor:** segue a injeção por construtor que o projeto já usa.
- **Contra:** o módulo de pedidos passaria a conhecer a persistência dos webhooks. Uma função que recebe o `tx` basta ([09:41] Diego).
- **Resultado:** descartada.

### Compartilhar a instância do PrismaClient entre API e worker

- **A favor:** uma só configuração de acesso ao banco. O Diego perguntou se seria a mesma instância ou uma separada ([09:29] Diego).
- **Contra:** o `PrismaClient` é por processo, e o worker roda em outro ([09:30] Bruno).
- **Resultado:** descartada. O worker cria a própria instância, com a mesma `DATABASE_URL`.

## Consequências

**Positivas**

- Quem conhece os módulos atuais encontra o mesmo desenho nos webhooks.
- Os erros do módulo saem no mesmo formato de resposta das outras rotas.
- Nenhuma dependência nova só para erro, log ou validação.

**Negativas**

- O módulo herda também os limites dos padrões atuais, listados a seguir.
- `OrderService` passa a depender de uma função do módulo de webhooks.

**Trade-off assumido:** aceitamos as restrições dos padrões atuais em troca de consistência e de menos código para manter.

## Pontos levantados na escrita

A leitura do código mostrou ajustes que a reunião não previu:

- **Códigos fixos:** `NotFoundError` e `ValidationError` têm código próprio e não aceitam outro, então `WEBHOOK_NOT_FOUND` pede uma classe nova. Já `BadRequestError`, `ConflictError` e `UnprocessableEntityError` recebem o código no construtor e podem servir de base.
- **URL sem https:** a Sofia pediu a validação no schema Zod ([09:23] Sofia), e o Bruno citou o código `WEBHOOK_INVALID_URL` ([09:28] Bruno). Hoje, todo erro de schema sai como `VALIDATION_ERROR`, em `src/middlewares/validate.middleware.ts`. Conciliar os dois é assunto do FDD.
- **Role ADMIN:** `POST /auth/register` é público e aceita `role: ADMIN`. A regra do replay só protege de fato depois que esse cadastro for restringido, o que está fora do escopo desta feature.
- **Dono do webhook:** segundo o Marcos, há usuários que representam o cliente ([09:32] Marcos), mas o banco não tem vínculo entre usuário e customer. Como o CRUD aceita qualquer role ([09:37] Sofia), qualquer usuário consegue alterar o webhook de qualquer customer.

## Referências

- `src/modules/orders/order.service.ts`: ponto de chamada da função de publicação
- `src/shared/errors/app-error.ts`: classe base dos erros
- `src/modules/auth/auth.routes.ts` e `src/modules/auth/auth.schemas.ts`: cadastro público com escolha de role
- `prisma/schema.prisma`: modelos `User` e `Customer`, sem relação entre si
