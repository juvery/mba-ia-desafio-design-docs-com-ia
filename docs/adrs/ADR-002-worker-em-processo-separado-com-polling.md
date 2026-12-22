# ADR-002: Worker único em processo separado, com polling de 2 segundos

- **Data do registro:** 22/12/2026
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (Produto)
- **ADRs relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-e-dlq.md)

## Status

Aceito. Decidido na reunião técnica ([09:10] Larissa).

## Contexto

Com os eventos gravados na outbox ([ADR-001](ADR-001-outbox-no-mysql.md)), faltava definir quem os lê, onde esse código roda e com que frequência.

O limite vem do negócio: para os clientes, qualquer aviso em menos de 10 segundos já conta como tempo real ([09:02] Marcos). O MySQL não tem um mecanismo nativo para avisar um processo externo, como o `NOTIFY/LISTEN` do Postgres ([09:09] Diego).

## Decisão

Rodar **um único worker**, em **processo Node separado da API**, que consulta a outbox **a cada 2 segundos**.

- Em cada ciclo, o worker busca os eventos pendentes mais antigos, processa e marca o resultado ([09:09] Diego).
- O processo é separado para que reiniciar a API não derrube o worker ([09:11] Diego).
- O ponto de entrada será `src/worker.ts` (a criar), nos moldes de `src/server.ts`, com um script `npm run worker` ([09:11] Larissa).
- O worker usa o mesmo banco e a mesma `DATABASE_URL`, com uma instância própria do `PrismaClient` ([09:30] Bruno).
- A ordem de entrega vale por pedido e só enquanto houver um único worker. Não há garantia de ordem global ([09:13] Larissa).
- A lógica de processamento fica dentro do módulo de webhooks, em um arquivo próprio, separada do ponto de entrada. O Bruno sugeriu os nomes `webhook.worker.ts` ou `webhook.processor.ts` ([09:28] Bruno).

## Alternativas Consideradas

### Trigger no banco para acionar o worker

- **A favor:** reagiria na hora, sem consultas repetidas ([09:09] Bruno).
- **Contra:** no MySQL, a trigger só executa SQL e não avisa um processo externo. Seria preciso improvisar com arquivo ou chamada a um endpoint ([09:09] Diego).
- **Resultado:** descartada. O polling já atende ao limite de 10 segundos.

### Worker dentro do processo da API

- **A favor:** um processo a menos para publicar e monitorar.
- **Contra:** quando a API reinicia, o worker cai junto ([09:11] Diego).
- **Resultado:** descartada.

### Vários workers em paralelo

- **A favor:** maior capacidade de envio.
- **Contra:** perde a garantia de ordem ([09:12] Diego).
- **Resultado:** adiada. Particionar por `order_id` ou usar lock pessimista são os caminhos citados, sem decisão ([09:13] Diego).

## Consequências

**Positivas**

- Sem fila acumulada, o polling acrescenta no máximo cerca de 2 segundos até a leitura do evento, dentro do limite de 10 segundos.
- API e worker podem ser reiniciados de forma independente.
- Com um só worker, não há disputa pela mesma linha da outbox.

**Negativas**

- A capacidade de envio fica limitada a um processo. Clientes lentos, que podem segurar a chamada por até 10 segundos ([09:42] Diego), atrasam os eventos seguintes.
- O banco recebe consultas a cada 2 segundos, mesmo sem eventos.
- Há mais um processo para publicar e monitorar. Se ele parar, os eventos se acumulam, mas não se perdem.

**Trade-off assumido:** aceitamos a espera do polling e um teto de capacidade em troca de simplicidade e de ordem por pedido.

## Pontos levantados na escrita

Não foram tratados na reunião e precisam de confirmação do time:

- **Ordem durante o retry:** um evento à espera de nova tentativa pode ser ultrapassado pelo evento seguinte do mesmo pedido, mesmo com um só worker.
- **Queda no meio do envio:** uma linha marcada como "processando" precisa voltar a "pendente" se o worker cair. O mecanismo é assunto do FDD.

## Referências

- `src/server.ts`: modelo de inicialização e de encerramento do processo
- `src/config/database.ts`: função `createPrismaClient`, reutilizável no processo do worker
- `package.json`: scripts atuais, onde entra o `worker`
