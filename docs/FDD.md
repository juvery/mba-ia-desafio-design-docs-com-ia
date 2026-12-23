# FDD: Sistema de Webhooks de Notificação de Pedidos

- **Versão:** 1.0
- **Data:** 22/12/2026
- **Responsável:** Juvery Teixeira de Assunção
- **Documentos:** [RFC](RFC.md), [ADRs](adrs/README.md), [PRD](PRD.md), [Tracker](TRACKER.md)

**Como ler.** O que está marcado como **(proposta)** não foi decidido na reunião: é a sugestão deste documento para que a implementação possa começar, e precisa da confirmação do time. O resto vem da reunião ou do código, com a origem no [Tracker](TRACKER.md). Arquivos marcados com "(a criar)" ainda não existem.

## Contexto e motivação técnica

O método `changeStatus`, em `src/modules/orders/order.service.ts`, abre uma transação que valida a transição, movimenta estoque quando preciso, atualiza o pedido e grava o histórico. Nada sai do sistema depois disso. Para saber de uma mudança, o cliente consulta a API repetidamente.

A feature acrescenta três peças:

1. uma gravação na outbox, dentro dessa transação;
2. um worker, em processo separado, que lê a outbox e chama o endpoint do cliente;
3. um módulo HTTP para o cliente configurar webhooks e consultar entregas, e para um ADMIN reprocessar falhas.

As razões de cada escolha estão nos ADRs e não se repetem aqui.

## Objetivos técnicos

| ID | Objetivo | Medida ou invariante |
|---|---|---|
| FDD-OBJ-01 | Atomicidade entre status e evento | Nenhum pedido muda de status sem gravar os eventos dos webhooks inscritos, e nenhum evento existe para uma transação desfeita. |
| FDD-OBJ-02 | Entrega em tempo hábil | Menos de 10 segundos entre a mudança de status e a chegada do aviso ao cliente, com ele disponível. Com envio sequencial, a meta só se sustenta sem fila acumulada, hipótese a validar com o Marcos (RFC-QE-05). |
| FDD-OBJ-03 | Isolamento da operação de pedidos | Nenhuma chamada HTTP dentro da transação do `changeStatus`. |
| FDD-OBJ-04 | Falha com fim definido | Todo evento termina como entregue ou na DLQ, salvo se o webhook dele for removido antes (FDD-FLUXO-06). |
| FDD-OBJ-05 | Origem verificável | Toda requisição sai assinada. Sem secret, não há envio. |
| FDD-OBJ-06 | Ordem por pedido | Com um worker e sem retry pendente, os eventos de um pedido saem na ordem em que foram gravados. |

## Escopo e exclusões

**Incluído**

- Tabelas de configuração, outbox, histórico de entregas e DLQ.
- Função de publicação chamada pelo `changeStatus`.
- Worker com polling, assinatura, retry e DLQ.
- Endpoints de cadastro, edição, remoção, listagem, rotação de secret, histórico e replay.

**Excluído**

| ID | Fora desta entrega |
|---|---|
| FDD-EXC-01 | Limite de ritmo de envio por cliente. |
| FDD-EXC-02 | Mais de um worker em paralelo. |
| FDD-EXC-03 | Arquivamento das linhas entregues. |
| FDD-EXC-04 | E-mail de aviso e painel visual. |
| FDD-EXC-05 | Evento na criação do pedido **(proposta)**. A reunião só tratou do `changeStatus`. |
| FDD-EXC-06 | Correção do cadastro público de usuários, tratada à parte como pré-requisito **(proposta)**. Ver RFC-QE-07. |

## Modelo de dados

Quatro tabelas novas em `prisma/schema.prisma`, com ids UUID em `Char(36)`, como as atuais. A reunião citou os nomes `webhook_outbox` e `webhook_dead_letter`. Os outros nomes e os campos sem origem na reunião são **(proposta)**.

| ID | Tabela | Campos | Observações |
|---|---|---|---|
| FDD-DADOS-01 | `webhook_endpoints` | `id`, `customerId`, `url`, `secret`, `previousSecret`, `previousSecretExpiresAt`, `statuses` (JSON), `active`, `createdAt`, `updatedAt` | Índice por `customerId`. Remoção em cascata com o customer, para não quebrar o `DELETE /customers/:id` atual. A `previousSecret` só vale antes de `previousSecretExpiresAt`. |
| FDD-DADOS-02 | `webhook_outbox` | `id` (é o `event_id`), `webhookId`, `orderId`, `payload` (`MediumText`), `status`, `attempts`, `nextAttemptAt`, `processingStartedAt`, `createdAt`, `deliveredAt` | Índices por `status` e por `createdAt`. |
| FDD-DADOS-03 | `webhook_deliveries` | `id`, `eventId`, `webhookId`, `attempt`, `success`, `responseStatus`, `responseBody`, `durationMs`, `errorCode`, `createdAt` | Uma linha por chamada feita, inclusive a interrompida (linha presa). Índice por `webhookId` e `createdAt`. |
| FDD-DADOS-04 | `webhook_dead_letter` | `id`, `eventId`, `webhookId`, `payload`, `reason`, `attempts`, `failedAt`, `replayedAt`, `replayedById` | Guarda payload, motivo e horário da falha. |

Cuidados na modelagem **(proposta)**:

- **`payload` em `MediumText`, e não em `Json` nem em `Text`.** A assinatura cobre os bytes exatos do corpo, e o tipo JSON do MySQL reordena as chaves. O `Text` guarda até 65.535 bytes, um a menos que 64KB. Um payload grande falharia na gravação e desfaria a mudança de status.
- **`orderId` sem chave estrangeira.** O `OrderService.delete` apaga pedidos cancelados. Uma chave restritiva faria essa rota falhar, e o payload já é autossuficiente.
- **Uma linha de outbox por webhook de destino.** Retry, histórico e DLQ são por destino.
- **`webhookId` com chave estrangeira e `onDelete: Cascade`** na outbox, no histórico e na DLQ. Remover o webhook ou o customer leva junto as linhas dele (FDD-FLUXO-06 e RFC-QE-08).
- **`eventId` sem chave estrangeira** no histórico e na DLQ, para que o arquivamento futuro da outbox não apague essas linhas. O `payload` do histórico, porém, é lido da outbox (FDD-CONTRATO-06): quem arquivar precisa mantê-lo acessível.
- **Tamanho explícito nas colunas de texto.** Sem isso, o Prisma cria `VARCHAR(191)` no MySQL. O `payload` da DLQ também é `MediumText`, o `responseBody` é `Text`, a `url` é `VarChar(2048)` e os códigos de erro são `VarChar(64)`. O tamanho das colunas de secret depende da RFC-QE-02.

**Estados da linha na outbox**

```mermaid
stateDiagram-v2
    [*] --> PENDING: changeStatus grava o evento
    PENDING --> PROCESSING: worker reserva a linha
    PROCESSING --> DELIVERED: resposta 2xx
    PROCESSING --> PENDING: falha, ainda há tentativa
    PROCESSING --> FAILED: tentativas esgotadas, cópia na DLQ
    FAILED --> PENDING: replay por ADMIN
    DELIVERED --> [*]
    PENDING --> [*]: webhook removido
    PROCESSING --> [*]: webhook removido
    FAILED --> [*]: webhook removido
```

Os quatro estados são os citados na reunião: pendente, processando, falhou e entregue. A saída por remoção não é um quinto estado: a linha é apagada. `FAILED` só tira a linha da leitura do worker. A análise e o replay partem da `webhook_dead_letter`.

## Fluxos detalhados

### FDD-FLUXO-01: Criação do evento na outbox

A função `publishWebhookEvent(tx, order, fromStatus, toStatus)` é chamada pelo `changeStatus` logo após a gravação do histórico.

1. Busca, com o `tx`, os webhooks ativos do `order.customerId`.
2. Mantém os que têm `toStatus` na lista `statuses`. Se não sobrar nenhum, retorna sem gravar.
3. Para cada webhook, gera um UUID, monta o payload e grava a linha com `status = PENDING`, `attempts = 0` e `nextAttemptAt` igual ao momento atual. O `createdAt` da linha e o `timestamp` do corpo recebem o mesmo valor, que é o marco inicial da latência **(proposta)**.
4. Qualquer erro sobe para o `changeStatus`, e a transação inteira é desfeita.

A função não faz chamada HTTP nem valida o tamanho do payload. O limite de 64KB é conferido no worker, para que um payload grande não impeça a mudança de status **(proposta)**.

### FDD-FLUXO-02: Processamento pelo worker

```mermaid
sequenceDiagram
    participant W as Worker
    participant DB as MySQL
    participant C as Endpoint do cliente
    loop a cada 2 segundos
        W->>DB: busca PENDING vencidos, por createdAt, em lote
        loop para cada evento do lote
            W->>DB: reserva a linha (PROCESSING, attempts + 1)
            W->>W: confere tamanho e assina o corpo
            W->>C: POST com timeout de 10s
            C-->>W: resposta ou falha
            W->>DB: grava a entrega e o novo estado
        end
    end
```

1. Seleciona linhas `PENDING` com `nextAttemptAt` vencido, da mais antiga para a mais nova, por `createdAt`.
2. Reserva uma linha por vez, com `UPDATE` condicionado a `status = PENDING`, que grava `PROCESSING`, soma 1 em `attempts` e preenche `processingStartedAt`. Se nenhuma linha for alterada, passa à próxima. Isso evita envio duplicado se dois processos coexistirem durante uma publicação **(proposta)**.
3. Confere se o payload tem até 64KB. Acima disso, não envia. A ida direta à DLQ, sem retry, é **(proposta)**: a reunião definiu só que é erro.
4. Lê a URL e a secret atuais do webhook e assina o corpo (FDD-CONTRATO-08).
5. Faz o `POST`. Resposta `2xx` é sucesso. Qualquer outra resposta, erro de rede ou espera acima de 10 segundos é falha. O critério `2xx` é **(proposta)**. O status decide: um erro ao ler o corpo da resposta, depois de um `2xx`, não vira falha.
6. Em uma transação, grava a linha em `webhook_deliveries` e o novo estado da outbox.
7. Se o webhook foi removido durante o processo, a linha não existe mais. O worker descarta o evento e segue para o próximo (FDD-FLUXO-06).

O processamento é sequencial, e três regras completam o ciclo **(proposta)**:

- **Intervalo:** os 2 segundos contam do fim de um ciclo ao início do seguinte, para que ciclos longos não se sobreponham.
- **Erro no ciclo:** uma falha inesperada, como a perda da conexão com o banco, vai para o log, e o próximo ciclo ocorre normalmente.
- **Linha presa:** no início de cada ciclo, linhas em `PROCESSING` há mais de 60 segundos são tratadas como falha comum, com `WEBHOOK_DELIVERY_FAILED`. Voltam a `PENDING` ou, se já foi a sexta chamada, vão para a DLQ. Isso cobre a queda do worker no meio de um envio. O cliente pode receber o evento de novo, o que o at-least-once já prevê.

### FDD-FLUXO-03: Retry

1. Depois da falha da chamada `n`, com `n` de 1 a 5, a linha volta a `PENDING`, e `nextAttemptAt` recebe o momento atual mais a espera `n`.
2. As esperas são 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas, nesta ordem.
3. Depois da falha da sexta chamada, o evento segue para o FDD-FLUXO-04.

A contagem de seis chamadas (a original mais cinco) é a leitura registrada no [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) **(proposta)**, à espera de confirmação na RFC-QE-04. O `X-Event-Id` e o corpo são os mesmos em todas as chamadas.

### FDD-FLUXO-04: DLQ e replay

**Entrada na DLQ.** Em uma transação, o worker grava a linha em `webhook_dead_letter`, com payload, motivo e horário, e marca a outbox como `FAILED`.

**Replay por ADMIN.**

1. Busca a linha da DLQ. Se não existe, responde `404`.
2. Abre uma transação e preenche `replayedAt` e `replayedById`, com `UPDATE` condicionado a `replayedAt` vazio. Se nenhuma linha for alterada, o item já foi reprocessado, e a resposta é `409`. A condição no próprio `UPDATE` evita que dois pedidos simultâneos passem **(proposta)**.
3. Na mesma transação, devolve a linha da outbox a `PENDING`, com `attempts = 0` e `nextAttemptAt` igual ao momento atual. O `X-Event-Id` original é mantido **(proposta)**.
4. Registra em log quem fez o replay.

A linha da DLQ permanece como evidência. Se o evento falhar de novo, uma linha nova é criada.

### FDD-FLUXO-05: Rotação de secret

1. Abre uma transação e reserva a troca com um `UPDATE` que grava o novo vencimento, 24 horas à frente. Ele é condicionado a não haver carência ativa, ou seja, `previousSecretExpiresAt` vazio ou já alcançado. A linha fica bloqueada até o fim da transação, então um pedido simultâneo espera e encontra a carência recém-criada **(proposta)**.
2. Se nenhuma linha foi alterada, encerra sem gerar secret. Responde `404` se o webhook não existe e `409` se há carência ativa **(proposta)**. No `409`, as duas secrets e o vencimento não mudam. Sem essa recusa, a segunda troca encurtaria as 24 horas prometidas à secret anterior.
3. Com a troca reservada, gera a secret nova. Na mesma transação, move a atual para `previousSecret` e grava a nova como atual. O formato, 32 bytes aleatórios em hexadecimal, vale também para o cadastro e é **(proposta)**.
4. Só depois de confirmada a transação, responde `200` com a secret nova e o vencimento. Se a gravação falhar, tudo é desfeito e nenhuma secret é devolvida. A exibição única vale também para o cadastro e é **(proposta)**.
5. Durante a carência, o worker envia as duas assinaturas **(proposta)**.

A carência termina no instante exato de `previousSecretExpiresAt`. O worker confere o prazo ao assinar cada chamada, inclusive nas novas tentativas. Exemplo, com a secret A trocada por B:

| Momento | Pedido de rotação | Assinaturas no envio |
|---|---|---|
| Dia 1, 09:00:00 | `200`. B passa a ser a atual, e A vale até o dia 2, às 09:00:00. | B e A, nesta ordem |
| Dia 1, 10:00:00 | `409`. Nada muda. | B e A |
| Dia 2, 08:59:59 | `409`. Nada muda. | B e A |
| Dia 2, 09:00:00 | `200`, se for pedido. C passa a ser a atual, e começa a carência de B. | Só B. Se houver nova troca, C e B. |

O custo da recusa é que, se a secret B vazar durante a carência, o cliente não consegue trocá-la nesse webhook. A saída é cadastrar outro e desativar ou remover o comprometido. A escolha está na RFC-QE-01.

### FDD-FLUXO-06: Remoção do webhook

A reunião pediu a rota de remoção, mas não disse o que acontece com os eventos na fila. Este fluxo é **(proposta)**, à espera da RFC-QE-08. O `DELETE` apaga o webhook e, em cascata, os eventos, o histórico e a DLQ dele.

| Quando a remoção ocorre | O que acontece com o evento |
|---|---|
| Antes da reserva | A linha some e nada é enviado. |
| Entre a reserva e a leitura da URL e da secret | O worker não encontra o webhook e não envia. |
| Depois dessa leitura ou durante o `POST` | O cliente ainda pode receber o aviso. O worker não consegue gravar o resultado e não cria histórico, DLQ nem nova tentativa. |
| Com o evento já na DLQ | O item some, e o replay responde `404`. |

**Gravação do resultado.** A transação do worker grava primeiro a linha que aponta para o webhook, em `webhook_deliveries` ou na DLQ, e só depois o novo estado da outbox. Sem o webhook, a chave estrangeira recusa a gravação (erro `P2003` do Prisma). Esse erro é esperado: a transação é desfeita, o resultado da chamada fica só no log e o ciclo continua.

**O que se perde.** O histórico de entregas e os dados da DLQ, inclusive `replayedById`. O registro de quem fez um replay continua no log (FDD-LOG-05), e a remoção gera o próprio log, com o total de eventos pendentes descartados (FDD-LOG-06).

**Remoção do customer.** Tem o mesmo efeito, sem o FDD-LOG-06. Só alcança customers sem pedidos, porque a chave estrangeira de `orders` impede a exclusão dos outros.

**Desativar é diferente.** O `PATCH` com `active = false` só interrompe eventos novos. A fila, o histórico e a DLQ continuam.

## Contratos públicos

Todas as rotas ficam sob `/api/v1`, como as atuais, e exigem `Authorization: Bearer <token>`. Os corpos da API usam camelCase, como o resto do projeto. O corpo enviado ao cliente usa snake_case, como definido na reunião. Caminhos e status codes sem origem na reunião seguem as rotas existentes e são **(proposta)**.

Erros têm o formato do error middleware atual:

```json
{ "error": { "code": "WEBHOOK_NOT_FOUND", "message": "Webhook not found" } }
```

Além dos status listados em cada contrato, valem para todos: `400 VALIDATION_ERROR` e `401 UNAUTHORIZED`.

### FDD-CONTRATO-01: Cadastrar webhook

`POST /api/v1/webhooks`, qualquer role autenticada.

O `customerId` vai no corpo e não vem do JWT. A reunião deixou a escolha entre body e path. O corpo segue o precedente do `POST /orders`.

```json
{
  "customerId": "7a2e4c68-1b3d-4e5f-9a0b-c1d2e3f4a5b6",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "statuses": ["SHIPPED", "DELIVERED"]
}
```

Resposta `201`:

```json
{
  "id": "c4d5e6f7-8a9b-4c0d-9e1f-2a3b4c5d6e7f",
  "customerId": "7a2e4c68-1b3d-4e5f-9a0b-c1d2e3f4a5b6",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "statuses": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "<secret gerada, exibida só nesta resposta>",
  "createdAt": "2026-01-15T14:00:00.000Z",
  "updatedAt": "2026-01-15T14:00:00.000Z"
}
```

| Status | Quando |
|---|---|
| `201` | Webhook criado. |
| `400 WEBHOOK_INVALID_URL` | A URL não usa `https`. |
| `404 WEBHOOK_CUSTOMER_NOT_FOUND` | O customer não existe. |

`statuses` precisa ter ao menos um valor e aceita `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED` e `CANCELLED`. `PENDING` é recusado porque nenhuma transição leva a ele **(proposta)**.

### FDD-CONTRATO-02: Listar webhooks de um customer

`GET /api/v1/webhooks`, qualquer role autenticada. O `customerId` é obrigatório na query.

```http
GET /api/v1/webhooks?customerId=7a2e4c68-1b3d-4e5f-9a0b-c1d2e3f4a5b6&page=1&pageSize=20
Authorization: Bearer <token>
```

Resposta `200`, no formato paginado do projeto. A secret nunca aparece:

```json
{
  "data": [
    {
      "id": "c4d5e6f7-8a9b-4c0d-9e1f-2a3b4c5d6e7f",
      "customerId": "7a2e4c68-1b3d-4e5f-9a0b-c1d2e3f4a5b6",
      "url": "https://integracao.cliente.example/webhooks/pedidos",
      "statuses": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-01-15T14:00:00.000Z",
      "updatedAt": "2026-01-15T14:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

### FDD-CONTRATO-03: Editar webhook

`PATCH /api/v1/webhooks/:id`, qualquer role autenticada. Aceita `url`, `statuses` e `active`, todos opcionais.

```json
{ "statuses": ["PAID", "SHIPPED", "DELIVERED"], "active": true }
```

Resposta `200`, com o mesmo formato de um item da listagem:

```json
{
  "id": "c4d5e6f7-8a9b-4c0d-9e1f-2a3b4c5d6e7f",
  "customerId": "7a2e4c68-1b3d-4e5f-9a0b-c1d2e3f4a5b6",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "statuses": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "createdAt": "2026-01-15T14:00:00.000Z",
  "updatedAt": "2026-01-15T15:10:00.000Z"
}
```

| Status | Quando |
|---|---|
| `200` | Webhook alterado. |
| `400 WEBHOOK_INVALID_URL` | A nova URL não usa `https`. |
| `404 WEBHOOK_NOT_FOUND` | O webhook não existe. |

Quando a mudança passa a valer **(proposta)**:

- `statuses` e `active` valem para os próximos eventos, porque o filtro é decidido na inserção. Os que já estão na fila seguem para envio.
- `url` vale também para os eventos na fila, porque o worker lê o endereço no momento do envio.

### FDD-CONTRATO-04: Remover webhook

`DELETE /api/v1/webhooks/:id`, qualquer role autenticada. Sem corpo.

| Status | Quando |
|---|---|
| `204` | Webhook removido, com os eventos pendentes, o histórico e a DLQ dele **(proposta)**. Uma chamada já iniciada ainda pode chegar ao cliente. Ver FDD-FLUXO-06. |
| `404 WEBHOOK_NOT_FOUND` | O webhook não existe. |

Para parar de gerar eventos sem perder o histórico, o caminho é o `PATCH` com `active = false`. Para interromper também os que já estão na fila, só a remoção.

### FDD-CONTRATO-05: Rotacionar secret

`POST /api/v1/webhooks/:id/rotate-secret`, qualquer role autenticada **(proposta)**. A reunião confirmou essa regra só para o CRUD de configuração. Sem corpo.

```http
POST /api/v1/webhooks/c4d5e6f7-8a9b-4c0d-9e1f-2a3b4c5d6e7f/rotate-secret
Authorization: Bearer <token>
```

Resposta `200`:

```json
{
  "id": "c4d5e6f7-8a9b-4c0d-9e1f-2a3b4c5d6e7f",
  "secret": "<nova secret, exibida só nesta resposta>",
  "previousSecretExpiresAt": "2026-01-16T15:20:00.000Z"
}
```

| Status | Quando |
|---|---|
| `200` | Secret trocada. A anterior vale por mais 24 horas. |
| `404 WEBHOOK_NOT_FOUND` | O webhook não existe. |
| `409 WEBHOOK_ROTATION_IN_PROGRESS` | A carência da troca anterior ainda não terminou **(proposta)**. |

O `409` informa quando a troca volta a ser possível:

```json
{
  "error": {
    "code": "WEBHOOK_ROTATION_IN_PROGRESS",
    "message": "Secret rotation already in progress",
    "details": { "previousSecretExpiresAt": "2026-01-16T15:20:00.000Z" }
  }
}
```

### FDD-CONTRATO-06: Consultar histórico de entregas

`GET /api/v1/webhooks/:id/deliveries`, qualquer role autenticada **(proposta)**, pela mesma razão do FDD-CONTRATO-05.

```http
GET /api/v1/webhooks/c4d5e6f7-8a9b-4c0d-9e1f-2a3b4c5d6e7f/deliveries?page=1&pageSize=100
Authorization: Bearer <token>
```

Da entrega mais recente para a mais antiga. O `pageSize` vai até 100, limite que o projeto já usa e que atende ao pedido dos "últimos 100". Sem o parâmetro, valem os 20 do padrão do projeto.

Resposta `200`:

```json
{
  "data": [
    {
      "id": "e1f2a3b4-c5d6-4e7f-8a9b-0c1d2e3f4a5b",
      "eventId": "3f0c1b52-6f0e-4c1e-9d0a-2b7c5a1e8f44",
      "attempt": 1,
      "success": false,
      "payload": { "event_id": "3f0c1b52-6f0e-4c1e-9d0a-2b7c5a1e8f44", "to_status": "SHIPPED" },
      "responseStatus": 503,
      "responseBody": "Service Unavailable",
      "durationMs": 184,
      "errorCode": "WEBHOOK_DELIVERY_REJECTED",
      "createdAt": "2026-01-15T14:32:08.410Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 100, "total": 1, "totalPages": 1 }
}
```

O `payload` aparece resumido no exemplo. A resposta real traz o corpo completo que foi enviado, lido da outbox pelo `eventId` e convertido em objeto. `404 WEBHOOK_NOT_FOUND` quando o webhook não existe.

### FDD-CONTRATO-07: Reprocessar item da DLQ

`POST /api/v1/admin/webhooks/dead-letter/:id/replay`, só role ADMIN. Sem corpo.

```http
POST /api/v1/admin/webhooks/dead-letter/9b8c7d6e-5f4a-4b3c-8d2e-1f0a9b8c7d6e/replay
Authorization: Bearer <token de um ADMIN>
```

Resposta `202`:

```json
{
  "id": "9b8c7d6e-5f4a-4b3c-8d2e-1f0a9b8c7d6e",
  "eventId": "3f0c1b52-6f0e-4c1e-9d0a-2b7c5a1e8f44",
  "status": "PENDING",
  "replayedAt": "2026-01-16T09:00:00.000Z"
}
```

| Status | Quando |
|---|---|
| `202` | Evento devolvido à fila. O envio ocorre no próximo ciclo do worker. |
| `403 FORBIDDEN` | O usuário não é ADMIN. |
| `404 WEBHOOK_DEAD_LETTER_NOT_FOUND` | O item não existe. |
| `409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | O item já foi reprocessado. |

A reunião não pediu uma rota para listar a DLQ. O id sai no log `webhook_dead_lettered`. Se isso não bastar na operação, a listagem precisa entrar no escopo.

### FDD-CONTRATO-08: Requisição enviada ao cliente

`POST` para a URL cadastrada.

| Header | Conteúdo |
|---|---|
| `Content-Type` | `application/json` |
| `X-Event-Id` | UUID do evento. Igual em todas as tentativas, para o cliente descartar repetições. |
| `X-Webhook-Id` | Id do webhook cadastrado, para quem tem mais de um. |
| `X-Timestamp` | Momento do envio. Muda a cada tentativa. O formato ISO 8601 é **(proposta)**. |
| `X-Signature` | `sha256=` seguido do HMAC-SHA256 do corpo, em hexadecimal. O formato do valor é **(proposta)**. |

Corpo, em uma única linha, exatamente como foi gravado na outbox:

```json
{"event_id":"3f0c1b52-6f0e-4c1e-9d0a-2b7c5a1e8f44","event_type":"order.status_changed","timestamp":"2026-01-15T14:32:07.120Z","order_id":"b1d7e9a0-52c4-4f3b-8a67-0e9f1c2d3b45","order_number":"ORD-000123","from_status":"PROCESSING","to_status":"SHIPPED","customer_id":"7a2e4c68-1b3d-4e5f-9a0b-c1d2e3f4a5b6","total_cents":15500}
```

O `timestamp` do corpo é o momento da mudança de status. Os itens do pedido não vão no corpo: o cliente os consulta em `GET /api/v1/orders/:id`.

**Vetor de teste.** Com a secret `segredo-de-exemplo` e o corpo acima, sem quebra de linha no final:

```text
X-Signature: sha256=61f4a06939427778fb93d826f1337199f6e6788e117375ff7eac8e8481ede022
```

A chave do HMAC é a secret como texto em UTF-8, sem decodificar o hexadecimal **(proposta)**.

**Durante a carência (proposta):** o header leva as duas assinaturas, cada uma com o prefixo, separadas por vírgula e sem espaço. A da secret nova vem primeiro. O cliente aceita a requisição se qualquer uma conferir. A partir de `previousSecretExpiresAt`, o header volta a ter só a assinatura da atual.

```text
X-Signature: sha256=<assinatura com a secret nova>,sha256=<assinatura com a anterior>
```

**Resposta esperada:** qualquer `2xx` em até 10 segundos. O worker não segue redirecionamentos, para não enviar o corpo a um endereço diferente do cadastrado **(proposta)**.

## Matriz de erros previstos

Todos os códigos do módulo usam o prefixo `WEBHOOK_`. `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED` foram citados na reunião. Os outros são **(proposta)** no mesmo padrão.

**Erros devolvidos pela API**

| ID | Código | HTTP | Condição | Classe |
|---|---|---|---|---|
| FDD-ERRO-01 | `WEBHOOK_NOT_FOUND` | 404 | Webhook inexistente | Nova, derivada de `AppError` |
| FDD-ERRO-02 | `WEBHOOK_INVALID_URL` | 400 | URL sem `https` | Nova, derivada de `BadRequestError` |
| FDD-ERRO-03 | `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | Customer inexistente no cadastro | Nova, derivada de `AppError` |
| FDD-ERRO-04 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Item da DLQ inexistente | Nova, derivada de `AppError` |
| FDD-ERRO-05 | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | Replay repetido | Nova, derivada de `ConflictError` |
| FDD-ERRO-11 | `WEBHOOK_ROTATION_IN_PROGRESS` | 409 | Nova rotação dentro da carência | Nova, derivada de `ConflictError` |

**Erros do worker.** Não geram resposta HTTP. Os que nascem de uma chamada ficam em `webhook_deliveries.errorCode`. Os que impedem o envio não geram linha no histórico. Em ambos os casos, o código do último erro vai para `webhook_dead_letter.reason` e para o log.

| ID | Código | Condição | Tratamento |
|---|---|---|---|
| FDD-ERRO-06 | `WEBHOOK_DELIVERY_TIMEOUT` | Sem resposta em 10 segundos | Retry |
| FDD-ERRO-07 | `WEBHOOK_DELIVERY_FAILED` | Erro de rede, DNS ou TLS, ou linha presa | Retry |
| FDD-ERRO-08 | `WEBHOOK_DELIVERY_REJECTED` | Resposta fora de `2xx` | Retry |
| FDD-ERRO-09 | `WEBHOOK_PAYLOAD_TOO_LARGE` | Corpo acima de 64KB | Sem envio. DLQ direto **(proposta)** |
| FDD-ERRO-10 | `WEBHOOK_SECRET_REQUIRED` | Webhook sem secret utilizável | Sem envio e DLQ direto **(proposta)** |

**Como conciliar `https` e Zod (proposta).** A reunião pediu a checagem no schema Zod e também citou o código `WEBHOOK_INVALID_URL`. Hoje, todo erro de schema sai como `VALIDATION_ERROR`. O schema valida se o valor é uma URL, e o service confere o protocolo e lança `WEBHOOK_INVALID_URL`. Assim, o cliente recebe um código específico e o `validate` não muda.

## Estratégias de resiliência

| ID | Estratégia | Definição |
|---|---|---|
| FDD-RES-01 | Timeout | 10 segundos por chamada, com `AbortSignal.timeout`. |
| FDD-RES-02 | Retry e backoff | FDD-FLUXO-03. Vale para qualquer falha de envio, sem distinguir `4xx` de `5xx` **(proposta)**. |
| FDD-RES-03 | DLQ | Destino final das falhas, com replay manual. |
| FDD-RES-04 | Fallback do cliente | O `GET /orders` continua disponível para reconciliar eventos perdidos ou fora de ordem **(proposta)**. |
| FDD-RES-05 | Recuperação após queda | Eventos ficam no MySQL. Ao voltar, o worker retoma os pendentes e as linhas presas. |
| FDD-RES-06 | Encerramento | Em `SIGTERM` ou `SIGINT`, o worker para de reservar linhas, espera o envio em curso terminar e só então desconecta o Prisma e encerra **(proposta)**. |

**Parâmetros**

| ID | Parâmetro | Valor | Origem |
|---|---|---|---|
| FDD-PAR-01 | Intervalo do polling | 2 segundos | Reunião |
| FDD-PAR-02 | Timeout da chamada | 10 segundos | Reunião |
| FDD-PAR-03 | Esperas do retry | 1min, 5min, 30min, 2h, 12h | Reunião |
| FDD-PAR-04 | Limite do payload | 64KB (65.536 bytes) | Reunião |
| FDD-PAR-05 | Carência da secret | 24 horas | Reunião |
| FDD-PAR-06 | Tamanho do lote | 10 eventos | Proposta. A reunião disse "batch pequeno". |
| FDD-PAR-07 | Linha presa | 60 segundos em `PROCESSING` | Proposta |
| FDD-PAR-08 | Corpo da resposta guardado | Primeiros 1.000 caracteres | Proposta |

Os valores ficam como constantes do módulo. A reunião não pediu configuração por ambiente.

## Observabilidade

O projeto não tem biblioteca de métricas nem de tracing, e a reunião decidiu não acrescentar ferramentas novas. A observabilidade parte do Pino e das tabelas da feature. Nomes de eventos e de métricas são **(proposta)**.

**Logs.** JSON pelo logger atual, com `logger.child({ component: 'webhook-worker' })` para separar o worker da API, já que o campo `service` é fixo.

| ID | Evento | Nível | Campos |
|---|---|---|---|
| FDD-LOG-01 | `webhook_worker_started` e `webhook_worker_stopped` | info | `pollIntervalMs`, `signal` |
| FDD-LOG-02 | `webhook_delivered` | info | `eventId`, `webhookId`, `orderId`, `attempt`, `responseStatus`, `durationMs` |
| FDD-LOG-03 | `webhook_delivery_failed` | warn | os anteriores, `errorCode` e `nextAttemptAt` |
| FDD-LOG-04 | `webhook_dead_lettered` | error | `deadLetterId`, `eventId`, `webhookId`, `errorCode` |
| FDD-LOG-05 | `webhook_dead_letter_replayed` | info | `deadLetterId`, `eventId`, `userId` de quem fez o replay |
| FDD-LOG-06 | `webhook_deleted` | info | `webhookId`, `customerId`, `pendingEvents`, `userId` de quem removeu |

Secret, assinatura e corpo do evento não vão para o log.

**Métricas.** Calculadas a partir das tabelas e publicadas pelo worker no log `webhook_worker_metrics`, a cada 60 segundos, por um temporizador que não depende do fim do ciclo de envio **(proposta)**.

| ID | Métrica | Cálculo | Para que serve |
|---|---|---|---|
| FDD-MET-01 | Tempo até a primeira confirmação | `createdAt` da primeira entrega com sucesso, menos `createdAt` do evento | Acompanhar o ciclo completo. Inclui a resposta do cliente e as novas tentativas, então não verifica sozinha a meta de 10 segundos |
| FDD-MET-02 | Atraso da fila | Momento atual menos o menor `nextAttemptAt` entre os `PENDING` vencidos. Assim, retry e replay não disparam alerta falso. | Detectar cliente lento ou envio travado, com eventos à espera. Não detecta worker parado, porque é o próprio worker que publica a métrica |
| FDD-MET-03 | Pendentes | Contagem de `PENDING` | Acompanhar acúmulo |
| FDD-MET-04 | Taxa de falha por webhook | Entregas com falha sobre o total | Achar cliente com problema |
| FDD-MET-05 | Itens na DLQ sem replay | Contagem com `replayedAt` vazio | Acionar o reprocessamento |
| FDD-MET-06 | Tempo até o início do primeiro envio | `createdAt` da primeira entrega, com ou sem sucesso, menos `durationMs` e menos `createdAt` do evento. Valor aproximado, por webhook, sem contar chamadas interrompidas | Acompanhar a meta de 10 segundos em produção. Estima o tempo até o início do envio e pode incluir atraso de gravação |

**O que cada medida prova.** A meta é de chegada, e a plataforma não enxerga esse instante em produção. A FDD-MET-06 é uma estimativa, e não um limite: o worker grava a entrega depois da resposta, e o atraso dessa gravação entra na conta. Por isso, ela pode superar o tempo real até a chegada. A FDD-MET-01 vai até o registro da primeira confirmação. A meta é verificada em teste, pelo instante de recebimento em um destino controlado (FDD-CA-04 e FDD-CA-16).

Exemplo:

| Marco | Tempo desde a criação do evento |
|---|---|
| Início do `POST` | 2,0 s |
| Chegada ao destino controlado | 2,1 s |
| Resposta HTTP | 11,0 s |
| Registro da entrega | 11,3 s |

A chegada em 2,1 s cumpre a meta. A chamada durou 9,0 s, dentro do timeout, que é um limite à parte. A FDD-MET-01 marca 11,3 s, e a FDD-MET-06 marca 2,3 s (11,3 menos 9,0), 0,2 s depois da chegada real.

Alertas mínimos **(proposta)**, avaliados fora do worker, por quem coleta os logs:

- **Atraso da fila acima de 10 segundos:** cliente lento ou envio travado, com o processo ainda ativo.
- **Item novo na DLQ.**
- **Nenhum `webhook_worker_metrics` há mais de 3 minutos:** worker parado ou sem acesso ao banco. Vale também com a fila vazia.

O repositório não traz coleta de logs nem ferramenta de alerta. Sem elas, nenhum desses avisos chega a alguém. Definir quem coleta e quem é avisado é condição para publicar **(proposta)**.

**Tracing.**

| ID | Correlação | Uso |
|---|---|---|
| FDD-TRACE-01 | `eventId` | Liga a outbox, cada tentativa, a DLQ, os logs do worker e o `X-Event-Id` que o cliente recebeu. |
| FDD-TRACE-02 | `orderId` | Liga o evento à requisição que mudou o status. O log `http_request` traz o caminho com o id do pedido e o `requestId`. |

Se o projeto adotar tracing distribuído, os pontos naturais de span são a publicação na outbox, o ciclo do worker e a chamada HTTP.

## Integração com o sistema existente

| ID | Arquivo atual | Integração |
|---|---|---|
| FDD-INT-01 | `src/modules/orders/order.service.ts` | O `changeStatus` chama `publishWebhookEvent` depois de `tx.orderStatusHistory.create`, com o mesmo `tx`. O construtor não muda. |
| FDD-INT-02 | `src/modules/orders/order.status.ts` | Fonte das transições. Os status aceitos no filtro são os que alguma transição alcança. |
| FDD-INT-03 | `src/shared/errors/http-errors.ts` | Recebe as classes da matriz de erros, exportadas em `src/shared/errors/index.ts`. `NotFoundError` não serve de base porque fixa o código `NOT_FOUND`. |
| FDD-INT-04 | `src/middlewares/error.middleware.ts` | Sem mudança. Já converte `AppError` no formato de erro da API. |
| FDD-INT-05 | `src/middlewares/auth.middleware.ts` | `authenticate` em todas as rotas do módulo e `requireRole('ADMIN')` na de replay, como já faz `src/modules/users/user.routes.ts`. |
| FDD-INT-06 | `src/middlewares/validate.middleware.ts` | Sem mudança. Aplica os schemas Zod do módulo a body, query e params. |
| FDD-INT-07 | `src/routes/index.ts` | O tipo `Controllers` ganha `webhooks`. Entram os routers `/webhooks` e `/admin/webhooks`. O projeto ainda não tem rotas sob `/admin`. |
| FDD-INT-08 | `src/app.ts` | `buildControllers` monta repository, service e controller do módulo, como faz com os outros. |
| FDD-INT-09 | `src/shared/logger/index.ts` | `redactPaths` ganha `secret`, `previousSecret`, `*.secret` e `*.previousSecret`. O padrão com `*` só cobre um nível abaixo da raiz do log. |
| FDD-INT-10 | `src/config/database.ts` | O worker importa o `prisma` daqui. Por ser outro processo, a instância é outra. |
| FDD-INT-11 | `src/config/env.ts` | Sem variável nova. A validação é única, então o worker também precisa do `JWT_SECRET` no ambiente para iniciar. |
| FDD-INT-12 | `src/server.ts` | Modelo para o `src/worker.ts` (a criar): inicialização, tratamento de sinais e log de falha fatal. O encerramento difere: o servidor desconecta o Prisma sem esperar o trabalho em curso, e o worker precisa esperar (FDD-RES-06). |
| FDD-INT-13 | `prisma/schema.prisma` | Quatro modelos novos e a relação inversa em `Customer`. Migração só com tabelas novas. |
| FDD-INT-14 | `package.json` | Script `worker`, no padrão do `start`: `node --env-file=.env dist/worker.js`. |
| FDD-INT-15 | `tests/setup.ts` | A limpeza entre testes passa a incluir as tabelas novas. |

**Ponto de chamada no `changeStatus`:**

```ts
await tx.orderStatusHistory.create({ /* sem mudança */ });
await publishWebhookEvent(tx, order, from, to);
```

O `order` já está carregado nesse ponto e tem `customerId`, `orderNumber` e `totalCents`. O `status` dele ainda é o anterior, por isso `from` e `to` são passados à parte.

**Arquivos novos em `src/modules/webhooks` (a criar):**

| Arquivo | Responsabilidade |
|---|---|
| `webhook.routes.ts` | Routers do módulo e do replay administrativo |
| `webhook.controller.ts` | Entrada e saída HTTP |
| `webhook.service.ts` | Regras de cadastro, rotação, histórico e replay. Remove a secret das respostas, como o `toPublic` de `src/modules/users/user.service.ts`. |
| `webhook.repository.ts` | Acesso às quatro tabelas |
| `webhook.schemas.ts` | Schemas Zod |
| `webhook.publisher.ts` | `publishWebhookEvent` e montagem do payload |
| `webhook.processor.ts` | Ciclo do worker: reserva, envio, retry e DLQ |
| `webhook.signature.ts` | Geração da secret e cálculo do HMAC |

O `src/worker.ts` só inicia o processo e chama o processor.

## Dependências e compatibilidade

| ID | Dependência | Situação |
|---|---|---|
| FDD-DEP-01 | Node.js 20 ou superior | Já exigido em `package.json`. Traz `fetch`, `AbortSignal.timeout` e `node:crypto`, então não há pacote novo. |
| FDD-DEP-02 | MySQL 8.0 | O mesmo de `docker-compose.yml`. |
| FDD-DEP-03 | Prisma 5.22.0, Zod, Pino e uuid | Versões atuais, sem atualização. |
| FDD-DEP-04 | Revisão de segurança da Sofia | Pelo menos dois dias úteis antes do deploy. |
| FDD-DEP-05 | Definição de como guardar a secret | Pré-requisito do FDD-CONTRATO-01. Ver RFC-QE-02 no [RFC](RFC.md#questões-em-aberto). |

**Compatibilidade.** Nenhuma rota atual muda de contrato. O `PATCH /orders/:id/status` só passa a falhar em um caso novo: erro ao gravar na outbox. Sem webhooks cadastrados, nenhum evento é gerado.

**Ordem de publicação (proposta):** migração, worker e, por último, API. Assim, nenhum evento é criado antes de haver quem o envie.

## Critérios de aceite técnicos

| ID | Critério |
|---|---|
| FDD-CA-01 | Mudança de status com webhook inscrito grava uma linha por webhook, na mesma transação. |
| FDD-CA-02 | Falha forçada na gravação da outbox mantém o pedido, o estoque e o histórico como estavam. |
| FDD-CA-03 | Mudança para um status que nenhum webhook ativo quer não grava linha. |
| FDD-CA-04 | Com cliente disponível e fila vazia, o destino de teste recebe o aviso em menos de 10 segundos, contados do `createdAt` do evento e ligados a ele pelo `X-Event-Id`. |
| FDD-CA-05 | A assinatura do FDD-CONTRATO-08 confere com o vetor de teste. |
| FDD-CA-06 | Cliente que não responde em 10 segundos gera falha e nova tentativa em 1 minuto. |
| FDD-CA-07 | Depois da falha da última chamada, a sexta na leitura proposta (RFC-QE-04), o evento está na DLQ, com motivo, e não é mais lido pelo worker. |
| FDD-CA-08 | Todas as tentativas de um evento têm o mesmo `X-Event-Id` e o mesmo corpo, mesmo que o pedido mude no intervalo. |
| FDD-CA-09 | Replay sem role ADMIN responde `403`. Com ADMIN, devolve o evento à fila e registra o usuário no log. |
| FDD-CA-10 | URL `http` é recusada com `WEBHOOK_INVALID_URL`, no cadastro e na edição. |
| FDD-CA-11 | A secret aparece só na criação e na rotação, e nunca nos logs **(proposta)**. |
| FDD-CA-12 | Payload acima de 64KB não é enviado. Ele vai para a DLQ e não impede a mudança de status **(proposta)**. |
| FDD-CA-13 | Encerrar o worker no meio de um envio não perde o evento. |
| FDD-CA-14 | Os testes atuais de `tests/orders.test.ts` continuam passando sem alteração. |
| FDD-CA-15 | Pedir nova rotação dentro da carência responde `409` e não altera secrets nem vencimento. No instante do vencimento, só a secret atual assina, e uma nova rotação é aceita. De dois pedidos simultâneos, um recebe `200` e o outro `409`. Se a gravação falhar, nenhuma secret é devolvida e os valores anteriores permanecem **(proposta)**. |
| FDD-CA-16 | Com um destino lento à frente de um saudável na fila, o teste mede a chegada ao saudável. A partir de 10 segundos, conta como violação da meta, mesmo que o `POST` tenha começado antes, e o resultado vai para a decisão da RFC-QE-05 **(proposta)**. |
| FDD-CA-17 | Remover o webhook antes da reserva impede o envio. Remover durante o `POST` não gera histórico, DLQ nem nova tentativa, e o worker segue para o próximo evento **(proposta)**. |

Os testes seguem a estrutura atual, em `tests/`, com Vitest e MySQL real. O envio HTTP entra no processor como dependência, para que o teste simule respostas sem precisar de um servidor `https`. Nos testes de latência, esse destino simulado registra o instante em que recebe a chamada, no mesmo relógio do evento, e o processor roda com o intervalo real de 2 segundos. O processor expõe a execução de um único ciclo. Para testar retry e linha presa sem esperar, o teste altera `nextAttemptAt` e `processingStartedAt` no banco.

## Riscos e mitigação

Probabilidade, impacto, mitigação e contingência são avaliação e proposta deste documento, não decisões da reunião.

| ID | Risco | Probabilidade | Impacto | Mitigação | Contingência |
|---|---|---|---|---|---|
| FDD-RISK-01 | Cliente lento segura o worker e atrasa os outros além de 10 segundos | Alta | Alto | Medir o atraso da fila desde o primeiro dia e testar o caso antes de publicar (FDD-CA-16) | Envio em paralelo por destino, mantendo a sequência de cada webhook |
| FDD-RISK-02 | Evento em retry é ultrapassado pelo seguinte do mesmo pedido | Média | Médio | Documentar que o cliente deve comparar o `timestamp` do corpo | O cliente consulta `GET /orders/:id` para o estado atual |
| FDD-RISK-03 | Erro na outbox bloqueia a mudança de status | Baixa | Alto | Publicação só com leitura e gravação simples. Payload grande não falha na inserção | Desativar os webhooks do customer afetado |
| FDD-RISK-04 | A transação do `changeStatus` fica mais longa e estoura o tempo limite do Prisma, que o código não configura | Baixa | Alto | Índice por `customerId` e uma única consulta de webhooks | Ajustar o tempo limite da transação |
| FDD-RISK-05 | Duas mudanças simultâneas do mesmo pedido geram dois eventos, porque a leitura inicial não bloqueia a linha | Baixa | Médio | Comportamento herdado do `changeStatus`. Registrar e tratar à parte | O cliente reconcilia pelo `GET /orders/:id` |
| FDD-RISK-06 | Usuário altera ou lê webhook de outro customer | Alta | Alto | Resolver RFC-QE-06 antes de abrir a API a clientes | Restringir o módulo a ADMIN até lá, o que só protege depois de fechado o cadastro público (FDD-RISK-07) |
| FDD-RISK-07 | Usuário criado como ADMIN pelo cadastro público faz replay | Média | Alto | Fechar o cadastro público antes de publicar | Bloquear `/admin` na borda |
| FDD-RISK-08 | URL cadastrada aponta para endereço interno da infraestrutura | Média | Alto | Levar o ponto à revisão de segurança. Não seguir redirecionamentos | Remover o webhook, o que também descarta a fila dele |
| FDD-RISK-09 | A tabela `webhook_outbox` cresce sem arquivamento | Média | Médio | Índices por status e data | Priorizar o arquivamento, previsto para depois desta entrega, sem perder o `payload` do histórico (FDD-CONTRATO-06) |
