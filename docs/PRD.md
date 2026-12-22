# PRD: Sistema de Webhooks de Notificação de Pedidos

- **Versão:** 1.0
- **Data:** 22/12/2026
- **Responsável:** Juvery Teixeira de Assunção
- **Documentos:** [RFC](RFC.md), [FDD](FDD.md), [ADRs](adrs/README.md), [Tracker](TRACKER.md)

## Resumo e contexto da feature

O OMS vai avisar os clientes B2B quando o status de um pedido deles mudar. O cliente cadastra um endereço `https`, escolhe os status que interessam e passa a receber uma chamada assinada a cada mudança, em vez de consultar a API repetidamente.

A feature entra no sistema existente, como mais um módulo. O fluxo é só de saída: o cliente recebe avisos e não envia nada por esse canal.

## Problema e motivação

| ID | Problema | Impacto |
|---|---|---|
| PRD-PROB-01 | Para saber se um pedido mudou, o cliente consulta `GET /orders` de tempos em tempos. | A integração fica lenta e cara para ele. |
| PRD-PROB-02 | Três clientes B2B pediram a notificação formalmente: Atlas Comercial, MaxDistribuição e Nova Cargo. | A demanda é concreta e tem prazo. |
| PRD-PROB-03 | A Atlas indicou que pode migrar para um concorrente se a entrega não sair até o fim do trimestre. | Risco de perda de receita. |

## Público-alvo e cenários de uso

**Público-alvo**

| ID | Público | Necessidade |
|---|---|---|
| PRD-PUB-01 | Clientes B2B que integram os sistemas deles com o OMS. Usam a API com usuários do OMS que os representam. | Saber da mudança de status sem consultar a API. |
| PRD-PUB-02 | Usuários ADMIN do OMS | Reprocessar avisos que não puderam ser entregues. |

**Cenários**

| ID | Cenário |
|---|---|
| PRD-CEN-01 | **Acompanhar a expedição.** O cliente quer saber só quando o pedido vira `SHIPPED` ou `DELIVERED`. Cadastra o webhook com esses dois status e não recebe os outros avisos. |
| PRD-CEN-02 | **Manutenção planejada.** O sistema do cliente fica duas horas fora do ar. Os avisos do período são repetidos e chegam depois que ele volta. |
| PRD-CEN-03 | **Secret vazada.** A secret do cliente aparece em um log dele. Ele pede uma nova pela API e tem 24 horas para atualizar os sistemas. |
| PRD-CEN-04 | **Investigar um aviso que não chegou.** O cliente consulta o histórico e vê as últimas entregas, com resultado, resposta e tempo. |
| PRD-CEN-05 | **Falha definitiva.** As tentativas se esgotaram. Com o cliente de volta, um ADMIN reenvia o aviso. |

## Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta |
|---|---|---|---|
| PRD-OBJ-01 | Avisar em tempo real, na definição dos próprios clientes | Tempo entre a mudança de status e a chegada do aviso ao cliente, com ele disponível | Menos de 10 segundos |
| PRD-OBJ-02 | Não perder avisos | Mudanças de status com webhook inscrito que geraram evento | 100% |
| PRD-OBJ-03 | Atender quem pediu | Clientes solicitantes com webhook ativo | 3 de 3 (proposta) |

A redução de consultas ao `GET /orders` é um efeito esperado, mas a reunião não trouxe o volume atual. Sem essa linha de base, não há meta honesta a propor. A sugestão é medir o volume antes da publicação.

## Escopo

**Incluso**

- Cadastro, edição, remoção e listagem de webhooks por API.
- Escolha dos status que cada webhook recebe.
- Envio assinado, com repetição automática em caso de falha.
- Troca de secret com carência.
- Histórico de entregas por webhook.
- Reprocessamento manual das falhas definitivas, por ADMIN.

### Fora de escopo

| ID | Item | Situação na reunião |
|---|---|---|
| PRD-FORA-01 | E-mail ao cliente quando o webhook dele falha | Adiado. Talvez na próxima fase, depois de medir o impacto. |
| PRD-FORA-02 | Painel visual para o cliente | Descartado agora. É projeto separado do time de frontend. |
| PRD-FORA-03 | Limite de ritmo de envio por cliente | Em aberto. Observar e decidir depois. |
| PRD-FORA-04 | Receber webhooks dos clientes | Fora. O fluxo é só de saída. |
| PRD-FORA-05 | Garantia de ordem entre pedidos diferentes | Fora. Os clientes nunca pediram. |
| PRD-FORA-06 | Arquivamento dos avisos entregues | Fora desta entrega. |
| PRD-FORA-07 | Itens do pedido no aviso | Fora. O cliente consulta o pedido quando precisar do detalhe. |

## Requisitos funcionais

Todos fazem parte da entrega. A reunião não definiu prioridade entre eles.

| ID | Requisito |
|---|---|
| PRD-FR-01 | O sistema avisa o cliente quando o status de um pedido dele muda. |
| PRD-FR-02 | O cliente cadastra um webhook informando a URL e os status que quer receber. |
| PRD-FR-03 | O sistema gera a secret do webhook e a devolve na criação. |
| PRD-FR-04 | O cliente lista, edita e remove webhooks. |
| PRD-FR-05 | O webhook só recebe avisos dos status que escolheu. |
| PRD-FR-06 | O cliente troca a secret pela API. A anterior vale por mais 24 horas. |
| PRD-FR-07 | O cliente consulta as últimas entregas de um webhook, com resultado, conteúdo, resposta e tempo de resposta. |
| PRD-FR-08 | O sistema repete automaticamente os envios que falham, com espera crescente, por até 5 tentativas. Falta confirmar se o envio original entra na conta (RFC-QE-04, no [RFC](RFC.md#questões-em-aberto)). |
| PRD-FR-09 | O aviso que esgota as tentativas é guardado à parte, com o motivo da falha. |
| PRD-FR-10 | Um ADMIN reenvia manualmente um aviso com falha definitiva, e o sistema registra quem fez isso. |
| PRD-FR-11 | Cada aviso tem um identificador único, que permite ao cliente descartar repetições. |
| PRD-FR-12 | Cada aviso é assinado, para que o cliente confirme a origem e a integridade. |
| PRD-FR-13 | O aviso traz a identificação do pedido e do cliente, o status anterior, o novo e o valor total. |
| PRD-FR-14 | O sistema recusa URL que não use `https`. |

## Requisitos não funcionais

| ID | Categoria | Requisito |
|---|---|---|
| PRD-NFR-01 | Desempenho | O aviso chega em menos de 10 segundos depois da mudança de status, com o cliente disponível. |
| PRD-NFR-02 | Confiabilidade | Mudança de status e registro do aviso acontecem juntos ou não acontecem. |
| PRD-NFR-03 | Confiabilidade | Entrega pelo menos uma vez, dentro da política de repetição. O cliente pode receber o mesmo aviso mais de uma vez. Remover o webhook cancela os avisos pendentes dele (proposta, RFC-QE-08). |
| PRD-NFR-04 | Isolamento | Cliente lento ou fora do ar não afeta a mudança de status dos pedidos. |
| PRD-NFR-05 | Desempenho | O cliente tem 10 segundos para responder. Depois disso, conta como falha. |
| PRD-NFR-06 | Segurança | Secret exclusiva por webhook. |
| PRD-NFR-07 | Segurança | Reenvio manual restrito a ADMIN. Criar, listar, editar e remover webhooks aceita qualquer usuário autenticado, por enquanto. A mesma regra para trocar a secret e consultar entregas é proposta. |
| PRD-NFR-08 | Limite | Aviso de até 64KB. Acima disso, é erro e não há envio. |
| PRD-NFR-09 | Ordem | Avisos de um mesmo pedido saem em ordem enquanto houver um único processo de envio e nenhum deles estiver à espera de nova tentativa. Não há ordem entre pedidos. |
| PRD-NFR-10 | Manutenção | O módulo segue os padrões do projeto, sem ferramentas novas. |

## Decisões e trade-offs principais

| ID | Decisão | O que ganhamos | O que aceitamos | Detalhe |
|---|---|---|---|---|
| PRD-DEC-01 | Registrar o aviso junto com a mudança de status e enviar depois | Nenhum aviso perdido, operação de pedidos isolada | Pequeno atraso até o envio | [ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md) |
| PRD-DEC-02 | Desistir após cerca de 15 horas de tentativas | A fila sempre termina | Depois disso, o reenvio é manual | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| PRD-DEC-03 | Uma secret por webhook, com troca em 24 horas | O vazamento de uma não afeta as outras | Mais secrets para guardar | [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) |
| PRD-DEC-04 | Entregar pelo menos uma vez | Solução simples, no modelo do mercado | O cliente precisa descartar repetições | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| PRD-DEC-05 | O aviso retrata o pedido no momento da mudança | Aviso fiel, mesmo entregue horas depois | O pedido pode já estar em outro status | [ADR-007](adrs/ADR-007-filtro-e-payload-resolvidos-na-insercao.md) |

## Dependências

| ID | Tipo | Dependência |
|---|---|---|
| PRD-DEP-01 | Organizacional | Revisão de segurança da Sofia, com pelo menos dois dias úteis antes do deploy. |
| PRD-DEP-02 | Organizacional | Documentação da integração no portal do desenvolvedor, com o Marcos. |
| PRD-DEP-03 | Organizacional | Revisão deste pacote por Larissa, Bruno e Diego antes de codificar. |
| PRD-DEP-04 | Externa | O cliente precisa publicar um endpoint `https`, conferir a assinatura e descartar repetições. |
| PRD-DEP-05 | Técnica | Mudança no ponto do sistema que altera o status dos pedidos. |

**Prazo.** A estimativa é de três sprints, com a revisão da Sofia incluída (PRD-PRAZO-01): uma para outbox e DLQ, uma para worker e retry, meia para cadastro e histórico, meia para integração e testes de ponta a ponta, e o restante para assinatura e validações (PRD-PRAZO-03). O Marcos citou o fim de novembro como a data que a Atlas espera e ficou de confirmar com o cliente (PRD-PRAZO-02). A transcrição não traz a data da reunião nem a duração da sprint, então este PRD não converte o prazo em datas.

## Riscos e mitigação

Probabilidade, impacto, mitigação e contingência são avaliação e proposta deste documento, não decisões da reunião.

| ID | Risco | Probabilidade | Impacto | Mitigação | Contingência |
|---|---|---|---|---|---|
| PRD-RISK-01 | A entrega atrasa e a Atlas migra para um concorrente | Média | Alto | Manter fora do escopo o que a reunião adiou. Reservar a revisão da Sofia com antecedência | Liberar primeiro para a Atlas |
| PRD-RISK-02 | A promessa de tempo real falha para clientes saudáveis por causa de um cliente lento | Alta | Alto | Testar o caso antes de publicar e acompanhar, por cliente, o tempo até o envio e até a confirmação | Aplicar o plano técnico do FDD-RISK-01, no [FDD](FDD.md#riscos-e-mitigação) |
| PRD-RISK-03 | O cliente não descarta repetições e processa o mesmo aviso duas vezes | Média | Médio | Destaque no portal do desenvolvedor | Apoiar o cliente com o histórico de entregas |
| PRD-RISK-04 | Dados de pedidos de um cliente chegam a outro, porque o sistema não liga usuário a cliente | Alta | Alto | Decidir a regra de acesso (RFC-QE-06) antes de abrir a API aos clientes | Manter o cadastro de webhooks com a equipe interna até a definição |
| PRD-RISK-05 | Rajada de mudanças sobrecarrega o sistema do cliente | Média | Médio | Observar o volume por cliente | Priorizar o limite de ritmo de envio |
| PRD-RISK-06 | O webhook falha por horas e o cliente não percebe, porque não há aviso por e-mail | Média | Médio | Histórico de entregas disponível por API | ADMIN reenvia os avisos com falha definitiva |

## Critérios de aceitação

| ID | Critério |
|---|---|
| PRD-CA-01 | Um cliente cadastra um webhook pela API, recebe a secret e passa a ser avisado das mudanças que escolheu. |
| PRD-CA-02 | Com o cliente disponível, o aviso chega em menos de 10 segundos depois da mudança de status, medidos em um endpoint de teste. |
| PRD-CA-03 | Uma mudança para status não escolhido não gera aviso. |
| PRD-CA-04 | Um cliente que fica duas horas fora do ar recebe os avisos do período depois que volta. |
| PRD-CA-05 | O cliente confirma a assinatura com a secret dele e continua recebendo avisos durante a troca. |
| PRD-CA-06 | O histórico mostra as últimas 100 entregas, com resultado, conteúdo, resposta e tempo. |
| PRD-CA-07 | Só um ADMIN reenvia um aviso com falha definitiva, e o registro mostra quem fez. |
| PRD-CA-08 | Com o endpoint do cliente fora do ar, a mudança de status dos pedidos funciona normalmente. |
| PRD-CA-09 | A Sofia aprovou a revisão de segurança. |

Os critérios técnicos, um a um, estão no [FDD](FDD.md#critérios-de-aceite-técnicos).

## Estratégia de testes e validação

| ID | Tipo | O que valida |
|---|---|---|
| PRD-TST-01 | Integração | Mudança de status e registro do aviso, inclusive com falha forçada no registro. |
| PRD-TST-02 | Ponta a ponta | Do cadastro do webhook ao recebimento assinado em um endpoint de teste. |
| PRD-TST-03 | Falha | Cliente lento, fora do ar e com erro. Efeito do cliente lento sobre os outros, repetição, falha definitiva e reenvio. |
| PRD-TST-04 | Segurança | Assinatura, troca de secret, recusa de `http` e restrição do reenvio. Revisão do código pela Sofia. |
| PRD-TST-05 | Regressão | Os testes atuais de pedidos continuam passando. |

**Validação com clientes (proposta).** Publicar primeiro para um dos três solicitantes, medir a latência e a taxa de falha e só então abrir para os outros dois.
