# ADR-003: Retry com backoff e DLQ em tabela separada

- **Data do registro:** 22/12/2026
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (Produto), Sofia (Segurança)
- **ADRs relacionados:** [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md)

## Status

Aceito. Decidido na reunião técnica ([09:17] Larissa).

## Contexto

O destino das chamadas é o sistema do cliente, que pode estar lento ou fora do ar. A equipe já viu um cliente ficar duas horas indisponível em manutenção planejada ([09:16] Diego). Desistir cedo demais perde avisos legítimos. Insistir para sempre deixa eventos pendurados quando o cliente some ([09:15] Diego).

## Decisão

Repetir o envio com intervalos crescentes, até **5 tentativas**, e depois mover o evento para uma **tabela de DLQ separada**. A tabela abaixo conta as 5 tentativas a partir da primeira falha. Essa contagem é a nossa leitura da reunião e está em "Pontos levantados na escrita".

| Nova tentativa | Espera | Tempo desde a primeira falha |
|---|---|---|
| 1ª | 1 minuto | 1min |
| 2ª | 5 minutos | 6min |
| 3ª | 30 minutos | 36min |
| 4ª | 2 horas | 2h36 |
| 5ª | 12 horas | 14h36 |

- A progressão foi fechada em 1m, 5m, 30m, 2h e 12h ([09:17] Larissa).
- Resposta que não chega em 10 segundos conta como falha e entra no retry ([09:42] Diego).
- Esgotadas as tentativas, o evento vai para `webhook_dead_letter`, com payload, motivo da falha e horário ([09:18] Diego).
- O reprocessamento é manual, por `POST /admin/webhooks/dead-letter/:id/replay`, que devolve o evento à outbox como pendente ([09:18] Diego).
- O replay exige role ADMIN ([09:36] Larissa) e registra em log quem o fez ([09:36] Sofia).

## Alternativas Consideradas

### Três tentativas

- **A favor:** é uma política mais agressiva, que desiste antes ([09:16] Bruno).
- **Contra:** esgotaria as tentativas em cerca de 30 minutos, menos que uma manutenção planejada de duas horas ([09:16] Diego).
- **Resultado:** descartada.

### Retry sem limite

- **A favor:** nunca desiste de entregar.
- **Contra:** o evento fica pendurado para sempre se o cliente sumiu ([09:15] Diego).
- **Resultado:** descartada.

### Marcar a falha na própria outbox

- **A favor:** dispensa uma tabela nova. Foi a opção que a Larissa levantou ([09:17] Larissa).
- **Contra:** mistura falhas definitivas com a fila ativa. A tabela separada deixa a leitura da outbox mais limpa e guarda evidência para análise e reprocessamento ([09:18] Diego).
- **Resultado:** descartada.

## Consequências

**Positivas**

- Uma indisponibilidade de várias horas do cliente não causa perda de aviso.
- As falhas definitivas ficam em tabela própria, com o motivo, e saem da leitura do worker.
- O replay recupera eventos sem mexer direto no banco.

**Negativas**

- Um evento pode chegar quase 15 horas depois da mudança de status. O Marcos considerou aceitável para um cliente fora do ar por tanto tempo ([09:17] Marcos).
- Quem vai para a DLQ depende de ação manual para ser entregue. O aviso por e-mail ao cliente ficou para uma próxima fase ([09:37] Larissa).
- São duas tabelas para manter e uma rota administrativa para proteger.

**Trade-off assumido:** aceitamos entregas muito atrasadas e reprocessamento manual em troca de uma fila que sempre termina.

## Pontos levantados na escrita

Precisam de confirmação do time:

- **Contagem das tentativas:** a reunião fechou "5 tentativas" com cinco intervalos. Este ADR interpreta como o envio original mais 5 novas tentativas, até 6 chamadas. É a proposta usada também no FDD. As duas leituras possíveis, somando só as esperas:

  | Leitura | Chamadas | Espera até a última chamada |
  |---|---|---|
  | O envio original é uma das 5 | 5 | 2h36. O intervalo de 12 horas não seria usado. |
  | As 5 vêm depois do envio original | 6 | 14h36 |

  A favor da primeira há o resumo final, "total 5 tentativas" ([09:48] Larissa). A favor da segunda há "quase 15 horas entre primeira falha e última tentativa" ([09:17] Diego) e a previsão de cobrir "uma janela de até 12 ou 24 horas" ([09:15] Diego).
- **Proteção do replay:** hoje o cadastro de usuário é público e aceita `role: ADMIN` no corpo. Enquanto isso valer, exigir ADMIN não protege a rota. Veja o [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md).

## Referências

- `src/middlewares/auth.middleware.ts`: `requireRole`, usado na rota de replay
- `src/modules/auth/auth.routes.ts` e `src/modules/auth/auth.schemas.ts`: cadastro público que aceita a role
