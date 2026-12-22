# ADR-001: Outbox no MySQL para registrar os eventos de webhook

- **Data do registro:** 22/12/2026
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)
- **ADRs relacionados:** [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-007](ADR-007-filtro-e-payload-resolvidos-na-insercao.md)

## Status

Aceito. Decidido na reunião técnica ([09:08] Larissa).

## Contexto

Três clientes B2B pediram para ser avisados quando o status dos pedidos deles muda ([09:00] Marcos). O ponto de partida é o método `changeStatus`, em `src/modules/orders/order.service.ts`. Ele abre uma transação que atualiza o pedido, grava o histórico e, conforme a transição, debita ou devolve estoque.

A equipe precisava escolher como sair dessa transação para uma chamada HTTP a um sistema de terceiros. Dois problemas estavam na mesa:

- Uma chamada HTTP dentro da transação faria um cliente lento travar a mudança de status de outros pedidos ([09:04] Bruno).
- Com o cliente fora do ar, restaria desfazer a mudança de status, o que não é aceitável ([09:04] Bruno).

## Decisão

Gravar o evento em uma tabela `webhook_outbox`, no MySQL que o sistema já usa, **dentro da mesma transação** que muda o status do pedido. Um worker separado lê a tabela e faz as chamadas HTTP ([09:06] Diego).

- Se a transação confirma, o evento está registrado. Se ela é desfeita, o evento some junto ([09:06] Diego).
- Se a gravação na outbox falha, a mudança de status também é desfeita. Não pode haver status alterado sem o evento correspondente ([09:40] Bruno). Quando nenhum webhook do customer quer aquele status, não há evento a gravar, como registra o [ADR-007](ADR-007-filtro-e-payload-resolvidos-na-insercao.md).
- A tabela tem índice por status de processamento e por `created_at`, e o worker lê só os pendentes, em lotes pequenos ([09:08] Diego).
- Os ids seguem o padrão UUID do projeto ([09:51] Larissa).

## Alternativas Consideradas

### Chamada HTTP síncrona dentro do `changeStatus`

- **A favor:** é o caminho mais curto e não cria tabela nem processo novo.
- **Contra:** prende a transação ao tempo de resposta do cliente e obriga a escolher entre perder o aviso e desfazer a mudança de status.
- **Resultado:** descartada ([09:06] Diego).

### Redis Streams ou outra fila dedicada

- **A favor:** separa a fila do banco transacional.
- **Contra:** exige subir e operar mais infraestrutura ([09:07] Larissa). Para um time pequeno, é excesso de engenharia ([09:07] Diego).
- **Resultado:** descartada.

## Consequências

**Positivas**

- A mudança de status e o registro do evento são atômicos.
- A lentidão ou a queda de um cliente não afeta a operação de pedidos.
- Nenhum componente novo de infraestrutura para operar.

**Negativas**

- A transação do `changeStatus`, que já é pesada ([09:04] Bruno), ganha mais trabalho. Um erro na outbox passa a impedir a mudança de status.
- A tabela cresce a cada evento. O arquivamento das linhas entregues, após cerca de 30 dias, ficou fora desta entrega ([09:08] Diego).
- O aviso deixa de ser imediato e passa a depender do ciclo do worker, tratado no [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md).

**Trade-off assumido:** aceitamos mais carga no MySQL e um pequeno atraso no aviso para que nenhuma mudança de status com webhook inscrito fique sem evento registrado.

## Referências

- `src/modules/orders/order.service.ts`: transação do `changeStatus`, onde o evento passa a ser gravado
- `prisma/schema.prisma`: modelos atuais e padrão de ids em UUID
