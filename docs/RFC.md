# RFC: Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
|---|---|
| Autor | Juvery Teixeira de Assunção |
| Status | Em revisão |
| Data | 22/12/2026 |
| Revisores | Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança) |
| Documentos | [PRD](PRD.md), [FDD](FDD.md), [ADRs](adrs/README.md), [Tracker](TRACKER.md) |

## Resumo executivo (TL;DR)

Propomos avisar os clientes B2B por webhook quando o status de um pedido muda. O evento é gravado em uma tabela outbox no MySQL, na mesma transação que muda o status. Um worker em processo separado lê essa tabela a cada 2 segundos e chama o endereço do cliente, com assinatura HMAC-SHA256. Falhas são repetidas com espera crescente e, esgotadas as tentativas, vão para uma DLQ com reprocessamento manual.

A arquitetura foi fechada na reunião técnica. Esta revisão serve para confirmar o conjunto e, principalmente, para resolver as [questões em aberto](#questões-em-aberto). Cinco delas dependem da Sofia, e uma, a de como guardar a secret, bloqueia o cadastro de webhooks.

## Contexto e problema

Atlas Comercial, MaxDistribuição e Nova Cargo pediram para ser notificadas em tempo real. Hoje elas consultam `GET /orders` de tempos em tempos, o que deixa a integração lenta e cara. A Atlas sinalizou que pode ir para um concorrente se a entrega não sair até o fim do trimestre. Para os clientes, um aviso em menos de 10 segundos já é tempo real.

O OMS não tem hoje nenhum mecanismo de evento, fila ou notificação externa. A mudança de status acontece em uma transação que atualiza o pedido, grava o histórico e movimenta estoque. Qualquer solução precisa se ligar a esse ponto sem deixá-lo refém do sistema do cliente.

## Proposta técnica

```mermaid
flowchart LR
    OP[Usuário autenticado] -->|muda status| API[API do OMS]
    API -->|mesma transação| DB[(MySQL: pedido, histórico e outbox)]
    W[Worker, processo separado] -->|polling de 2s| DB
    W -->|HTTPS com HMAC| CLI[Endpoint do cliente]
    W -->|tentativas esgotadas| DLQ[(DLQ no MySQL)]
    ADM[ADMIN] -->|replay| DLQ
```

| ID | Elemento da proposta | Por que assim |
|---|---|---|
| RFC-PROP-01 | **Registro atômico.** O evento entra na outbox junto com a mudança de status. Se um falha, os dois são desfeitos. | Nenhuma mudança de status com webhook inscrito fica sem evento. |
| RFC-PROP-02 | **Decisão na inserção.** O filtro por status e o conteúdo do aviso são resolvidos ao gravar. | O aviso reflete o momento da mudança, mesmo horas depois. |
| RFC-PROP-03 | **Envio desacoplado.** Um único worker, fora do processo da API, lê os eventos por polling. | A lentidão do cliente não chega à operação de pedidos. |
| RFC-PROP-04 | **Falha com fim definido.** Cinco tentativas com espera crescente, por cerca de 15 horas, e depois DLQ com replay por ADMIN. A contagem está na RFC-QE-04. | Cobre manutenções longas sem deixar eventos pendurados. |
| RFC-PROP-05 | **Entrega at-least-once.** Cada evento leva um identificador para o cliente descartar repetições. | É o modelo de mercado, muito mais simples que exactly-once. |
| RFC-PROP-06 | **Origem verificável.** Corpo assinado, uma secret por endpoint, rotação com carência de 24 horas e só `https`. | O cliente confirma a origem, e o vazamento de uma secret não afeta as outras. |
| RFC-PROP-07 | **Sem peças novas.** Módulo no padrão dos atuais, com os mesmos erros, logger, validação e autorização. | Time pequeno, menos infraestrutura para operar. |

O cliente gerencia os webhooks pela própria API: cadastro, edição, remoção, listagem, troca de secret e histórico de entregas. Contratos, modelo de dados e fluxos passo a passo estão no [FDD](FDD.md).

## Alternativas consideradas

| ID | Alternativa | Ganho | Trade-off que levou ao descarte |
|---|---|---|---|
| RFC-ALT-01 | Chamada HTTP síncrona na mudança de status | Aviso imediato, sem tabela nem worker | Um cliente lento travaria a mudança de status de outros pedidos. Com o cliente fora do ar, restaria desfazer a mudança. |
| RFC-ALT-02 | Redis Streams ou fila dedicada | Separa a fila do banco transacional | Mais infraestrutura para um time pequeno, sem necessidade no cenário atual. |
| RFC-ALT-03 | Trigger do MySQL para acionar o worker | Reação imediata, sem polling | A trigger só executa SQL e não avisa processo externo. O polling de 2 segundos já atende ao limite. |
| RFC-ALT-04 | Retry sem limite | Nunca desiste | Evento preso para sempre quando o cliente some. |
| RFC-ALT-05 | Entrega exactly-once | O cliente não trata repetição | Exige coordenação dos dois lados e complexidade muito maior. |

O detalhe de cada escolha, com as alternativas menores, está nos [ADRs](adrs/README.md).

## Questões em aberto

### Deixadas em aberto na reunião

| ID | Questão | Situação |
|---|---|---|
| RFC-QA-01 | Limitar o ritmo de envio por cliente? Cinquenta pedidos mudando em um minuto geram cinquenta chamadas. | Observar em produção e decidir depois. |
| RFC-QA-02 | Endurecer as roles do cadastro de webhooks? Hoje qualquer usuário autenticado serve. | Aceito por enquanto, com revisão futura. |
| RFC-QA-03 | Como manter a ordem por pedido com mais de um worker? Partição por pedido e lock pessimista foram citados. | Adiado até haver necessidade de escala. |
| RFC-QA-04 | Avisar o cliente por e-mail quando o webhook dele falha em sequência? | Fora desta fase. Reavaliar depois de medir o impacto. |

### Levantadas na escrita deste RFC

A reunião não tratou destes pontos. A coluna "Proposta" traz a sugestão do autor, à espera de confirmação.

| ID | Questão | Proposta | Quem decide |
|---|---|---|---|
| RFC-QE-01 | Durante a carência de 24 horas, com qual secret assinamos? E se o cliente pedir outra troca nesse período? | Enviar as duas assinaturas no mesmo header. Recusar a segunda troca, para a anterior valer as 24 horas prometidas. O custo: se a secret nova vazar na carência, o cliente precisa cadastrar outro webhook. A alternativa é aceitar trocas sobrepostas e guardar cada secret com o próprio prazo. | Sofia |
| RFC-QE-02 | Como guardar a secret? Ela precisa ser recuperável, então hash não serve. | Sem proposta fechada. Bloqueia o cadastro de webhooks. | Sofia |
| RFC-QE-03 | O horário do envio fica fora da assinatura e pode ser adulterado. Deve entrar nela? | Manter só o corpo, como decidido, e reavaliar na revisão de segurança. | Sofia |
| RFC-QE-04 | "5 tentativas" inclui o envio original? Se sim, são 5 chamadas e 2h36 de espera. Se não, 6 chamadas e 14h36. | Não inclui: envio original mais cinco novas tentativas. É a leitura que usa os cinco intervalos e chega às "quase 15 horas" do Diego. | Larissa e Diego |
| RFC-QE-05 | Um cliente lento segura o worker por até 10 segundos por evento e atrasa os demais. A meta de 10 segundos, então, só se sustenta sem fila acumulada. Começamos com envio sequencial? | Sequencial na primeira versão, com medição do atraso. Se passar do limite, envio em paralelo por destino. | Diego, e Marcos para a condição da meta |
| RFC-QE-06 | O Marcos disse que há usuários que representam o cliente, mas o banco não tem esse vínculo. Qualquer usuário autenticado altera o webhook de qualquer cliente. Aceitamos na primeira versão? | Tratar junto com a RFC-QA-02, antes de abrir para clientes. | Larissa e Sofia |
| RFC-QE-07 | O cadastro de usuários é público e aceita a role ADMIN, o que anula a proteção do replay. Quem corrige? | Correção à parte, como pré-requisito da publicação. | Larissa |
| RFC-QE-08 | Remover um webhook apaga também os eventos pendentes, o histórico e a DLQ dele? | Sim, com o total descartado em log. Quem quiser preservar tudo desativa o webhook em vez de remover. | Larissa e Sofia |

## Impacto e riscos

**Impacto**

| ID | Impacto |
|---|---|
| RFC-IMP-01 | A transação da mudança de status ganha uma consulta e uma gravação por webhook inscrito. |
| RFC-IMP-02 | A operação passa a ter um segundo processo Node para publicar e monitorar. |
| RFC-IMP-03 | As rotas atuais não mudam de contrato. O `GET /orders` continua disponível para quem faz polling. |
| RFC-IMP-04 | A estimativa é de três sprints, com pelo menos dois dias úteis de revisão da Sofia antes do deploy. |

**Riscos**

| ID | Risco | Consequência |
|---|---|---|
| RFC-RISK-01 | Falha na outbox impede a mudança de status | A operação de pedidos passa a depender da tabela de eventos. |
| RFC-RISK-02 | Clientes lentos atrasam a fila única | Avisos acima de 10 segundos para clientes saudáveis. |
| RFC-RISK-03 | Evento em nova tentativa é ultrapassado pelo seguinte do mesmo pedido | O cliente recebe a sequência fora de ordem. |
| RFC-RISK-04 | Lacunas de autorização herdadas do sistema atual | Configuração e replay de webhooks expostos a quem não deveria acessá-los. |

Probabilidade, mitigação e contingência estão no [FDD](FDD.md#riscos-e-mitigação), para os riscos técnicos, e no [PRD](PRD.md#riscos-e-mitigação), para os de produto.

## Decisões relacionadas

- [ADR-001: Outbox no MySQL](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker único em processo separado, com polling](adrs/ADR-002-worker-em-processo-separado-com-polling.md)
- [ADR-003: Retry com backoff e DLQ](adrs/ADR-003-retry-com-backoff-e-dlq.md)
- [ADR-004: HMAC-SHA256 com secret por endpoint](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005: Entrega at-least-once com X-Event-Id](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006: Reuso dos padrões do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007: Filtro e payload resolvidos na inserção](adrs/ADR-007-filtro-e-payload-resolvidos-na-insercao.md)
