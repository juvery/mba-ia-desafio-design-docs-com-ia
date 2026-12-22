# ADR-007: Filtro de status e payload resolvidos na inserção

- **Data do registro:** 22/12/2026
- **Decisores:** Larissa (Tech Lead), Bruno (Pedidos), Diego (Plataforma)
- **ADRs relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-e-dlq.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)

## Status

Aceito. O filtro foi decidido durante a reunião ([09:34] Bruno). O payload em snapshot foi decidido no fim da call, depois do resumo da Larissa ([09:52] Bruno).

## Contexto

Entre a mudança de status e o envio pode passar de alguns segundos a quase 15 horas, por causa do retry ([ADR-003](ADR-003-retry-com-backoff-e-dlq.md)). Nesse intervalo, o pedido pode mudar de novo. Faltava definir em que momento o sistema decide duas coisas: se alguém quer receber o evento e qual é o conteúdo do aviso.

## Decisão

Resolver as duas coisas **no momento da inserção na outbox**.

- **Filtro:** cada webhook informa os status que quer receber ([09:33] Marcos). Se nenhum webhook do customer quer aquele status, nada é gravado ([09:34] Bruno).
- **Payload:** o JSON é gravado já pronto na outbox, como retrato do pedido naquele momento ([09:52] Larissa).
- **Conteúdo enxuto:** o payload leva os dados da mudança e campos básicos do pedido, sem os itens. O `event_id` também vai no corpo. Quem precisar de detalhes consulta `GET /orders/:id` ([09:43] Diego).

## Alternativas Consideradas

### Guardar só o `order_id` e montar o payload no envio

- **A favor:** linhas menores na outbox. Foi a opção que o Bruno levantou ([09:51] Bruno).
- **Contra:** se o pedido mudar antes do envio, o aviso deixa de refletir o momento da mudança de status ([09:52] Larissa).
- **Resultado:** descartada.

### Filtrar na hora do envio

- **A favor:** usaria a configuração mais recente do webhook. O Diego perguntou qual seria o momento do filtro ([09:34] Diego).
- **Contra:** grava linhas que ninguém quer receber. Filtrar antes economiza espaço na tabela ([09:34] Bruno).
- **Resultado:** descartada.

## Consequências

**Positivas**

- O aviso descreve sempre o estado do pedido quando o status mudou, mesmo após horas de retry.
- A outbox só recebe eventos com destino.
- O worker não precisa consultar o pedido para enviar.

**Negativas**

- A transação do `changeStatus` ganha uma consulta aos webhooks do customer.
- Um webhook criado depois da mudança de status, ou que só depois passe a aceitar aquele status, não recebe os eventos anteriores.
- Uma mudança no formato do payload não alcança os eventos que já estão na fila.

**Trade-off assumido:** aceitamos linhas maiores e mais trabalho na transação em troca de avisos fiéis ao momento do evento.

## Pontos levantados na escrita

Precisam de confirmação do time:

- **Payload acima de 64KB:** a reunião definiu erro acima desse limite ([09:24] Larissa), sem dizer em que ponto. Falhar na inserção desfaria a mudança de status. A proposta é o worker recusar o envio e mover o evento para a DLQ, sem retry.
- **Criação do pedido:** a reunião tratou só de mudança de status. A criação grava histórico, mas fora do `changeStatus`, e não gera evento.

## Referências

- `src/modules/orders/order.service.ts`: métodos `create` e `changeStatus`
- `src/modules/orders/order.status.ts`: status e transições que alimentam o filtro
