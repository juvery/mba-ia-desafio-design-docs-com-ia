# ADR-005: Entrega at-least-once com X-Event-Id

- **Data do registro:** 22/12/2026
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Sofia (Segurança), Marcos (Produto)
- **ADRs relacionados:** [ADR-003](ADR-003-retry-com-backoff-e-dlq.md), [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md)

## Status

Aceito. Decidido na reunião técnica ([09:26] Larissa).

## Contexto

O retry ([ADR-003](ADR-003-retry-com-backoff-e-dlq.md)) traz uma ambiguidade: quando a resposta do cliente não chega, não dá para saber se ele processou o aviso. Repetir pode duplicar, e não repetir pode perder. A equipe precisava dizer ao cliente qual das duas situações ele deve esperar.

## Decisão

Garantir entrega **at-least-once**. O mesmo evento pode chegar mais de uma vez, e o cliente precisa estar preparado ([09:24] Diego).

- Cada evento recebe um UUID quando entra na outbox, enviado no header `X-Event-Id` ([09:25] Diego). O mesmo valor vai no corpo, no campo `event_id` ([09:43] Diego).
- O valor é único por evento e se repete em todas as tentativas de envio. O cliente o usa para descartar repetições ([09:25] Diego).
- O comportamento será destacado no portal do desenvolvedor ([09:26] Marcos).

## Alternativas Consideradas

### Entrega exactly-once

- **A favor:** o cliente não precisaria tratar repetição. A Sofia notou que a escolha feita passa essa responsabilidade para ele ([09:25] Sofia).
- **Contra:** exige coordenação dos dois lados e é muito mais complexa ([09:25] Diego).
- **Resultado:** descartada. Stripe e GitHub foram citados como referência do modelo adotado ([09:25] Diego).

## Consequências

**Positivas**

- O retry é seguro para nós: na dúvida, repetimos.
- O contrato é simples de explicar e segue a prática do mercado.

**Negativas**

- Cada cliente precisa guardar os ids já processados. Quem não fizer isso pode tratar o mesmo aviso duas vezes.
- A garantia vale dentro da política de retry. Depois da última tentativa, a entrega depende do replay manual.

**Trade-off assumido:** passamos ao cliente o trabalho de descartar repetições para não perder avisos nem coordenar estado entre dois sistemas.

## Pontos levantados na escrita

Precisam de confirmação do time:

- **Cliente com vários webhooks:** a proposta é gravar uma linha na outbox por webhook de destino, cada uma com o próprio `X-Event-Id`, porque o retry e a DLQ são por destino. A mesma mudança de status chega, então, com ids diferentes em endpoints diferentes.
- **Replay da DLQ:** a proposta é manter o `X-Event-Id` original, para o cliente reconhecer um evento que já tenha processado.
- **Remoção do webhook:** a proposta é que o `DELETE` cancele os eventos pendentes, que ficam fora da garantia. Uma chamada já iniciada ainda pode chegar ao cliente. O efeito sobre histórico e DLQ está na RFC-QE-08, no [RFC](../RFC.md#questões-em-aberto).

## Referências

- `prisma/schema.prisma`: padrão de ids em UUID, seguido pelo id do evento
