# Tracker de Rastreabilidade

Liga cada item dos documentos à sua origem na [transcrição](../TRANSCRICAO.md) ou no código.

**Resumo:** 254 itens, 218 com origem na transcrição (86%) e 36 no código (14%). Todos os itens identificados do PRD, do RFC e do FDD e todos os ADRs têm linha.

**Como ler**

- **ID:** o mesmo que aparece no documento. Nos ADRs, `ALT` são as alternativas, na ordem do texto, e `SUB` são as decisões, restrições e fatos que acompanham a principal.
- **Tipo `Proposta` ou `Questão levantada na escrita`:** o conteúdo não foi decidido na reunião. A localização aponta a fala ou o arquivo que motivou o item, e não uma decisão.
- **"dedução" no resumo:** consequência tirada da fala citada, que não foi dita com essas palavras.
- **Quando há mais de uma origem:** a linha traz a principal. Os ADRs citam as demais no texto.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-PROB-01 | `docs/PRD.md` | Problema | Cliente consulta GET /orders repetidamente; integração lenta e cara | TRANSCRICAO | [09:00] Marcos |
| PRD-PROB-02 | `docs/PRD.md` | Problema | Pedido formal de Atlas Comercial, MaxDistribuição e Nova Cargo | TRANSCRICAO | [09:00] Marcos |
| PRD-PROB-03 | `docs/PRD.md` | Problema | Atlas pode migrar para concorrente sem a entrega até o fim do trimestre | TRANSCRICAO | [09:00] Marcos |
| PRD-PUB-01 | `docs/PRD.md` | Público | Clientes B2B, com usuários do OMS que os representam | TRANSCRICAO | [09:32] Marcos |
| PRD-PUB-02 | `docs/PRD.md` | Público | Usuários ADMIN que reprocessam avisos | TRANSCRICAO | [09:36] Sofia |
| PRD-CEN-01 | `docs/PRD.md` | Cenário | Receber só SHIPPED e DELIVERED | TRANSCRICAO | [09:33] Marcos |
| PRD-CEN-02 | `docs/PRD.md` | Cenário | Cliente fora do ar por duas horas em manutenção planejada | TRANSCRICAO | [09:16] Diego |
| PRD-CEN-03 | `docs/PRD.md` | Cenário | Secret vazada em log do cliente | TRANSCRICAO | [09:22] Diego |
| PRD-CEN-04 | `docs/PRD.md` | Cenário | Consultar o histórico para investigar um aviso | TRANSCRICAO | [09:34] Marcos |
| PRD-CEN-05 | `docs/PRD.md` | Cenário | Reenvio manual depois da falha definitiva | TRANSCRICAO | [09:18] Diego |
| PRD-OBJ-01 | `docs/PRD.md` | Métrica | Chegada do aviso em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | `docs/PRD.md` | Métrica | 100% das mudanças com webhook inscrito geram evento | TRANSCRICAO | [09:40] Bruno |
| PRD-OBJ-03 | `docs/PRD.md` | Proposta | Meta de 3 de 3 clientes solicitantes com webhook ativo | TRANSCRICAO | [09:00] Marcos |
| PRD-FORA-01 | `docs/PRD.md` | Fora de escopo | E-mail de aviso ao cliente | TRANSCRICAO | [09:37] Larissa |
| PRD-FORA-02 | `docs/PRD.md` | Fora de escopo | Painel visual | TRANSCRICAO | [09:40] Larissa |
| PRD-FORA-03 | `docs/PRD.md` | Fora de escopo | Limite de ritmo de envio | TRANSCRICAO | [09:39] Larissa |
| PRD-FORA-04 | `docs/PRD.md` | Fora de escopo | Webhooks de entrada | TRANSCRICAO | [09:02] Marcos |
| PRD-FORA-05 | `docs/PRD.md` | Fora de escopo | Ordem entre pedidos diferentes | TRANSCRICAO | [09:14] Marcos |
| PRD-FORA-06 | `docs/PRD.md` | Fora de escopo | Arquivamento dos avisos entregues | TRANSCRICAO | [09:08] Diego |
| PRD-FORA-07 | `docs/PRD.md` | Fora de escopo | Itens do pedido no aviso | TRANSCRICAO | [09:43] Diego |
| PRD-FR-01 | `docs/PRD.md` | Requisito Funcional | Avisar quando o status do pedido muda | TRANSCRICAO | [09:00] Marcos |
| PRD-FR-02 | `docs/PRD.md` | Requisito Funcional | Cadastrar webhook com URL e status | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-03 | `docs/PRD.md` | Requisito Funcional | Secret gerada pelo sistema e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-04 | `docs/PRD.md` | Requisito Funcional | Listar, editar e remover webhooks | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | `docs/PRD.md` | Requisito Funcional | Filtro por lista de status | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-06 | `docs/PRD.md` | Requisito Funcional | Trocar a secret, com a anterior válida por 24 horas | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-07 | `docs/PRD.md` | Requisito Funcional | Histórico de entregas por webhook | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-08 | `docs/PRD.md` | Requisito Funcional | Repetição automática, até 5 tentativas | TRANSCRICAO | [09:17] Larissa |
| PRD-FR-09 | `docs/PRD.md` | Requisito Funcional | Falha definitiva guardada à parte, com motivo | TRANSCRICAO | [09:18] Diego |
| PRD-FR-10 | `docs/PRD.md` | Requisito Funcional | Reenvio manual por ADMIN, com registro de quem fez | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-11 | `docs/PRD.md` | Requisito Funcional | Identificador único para descartar repetições | TRANSCRICAO | [09:25] Diego |
| PRD-FR-12 | `docs/PRD.md` | Requisito Funcional | Aviso assinado | TRANSCRICAO | [09:20] Sofia |
| PRD-FR-13 | `docs/PRD.md` | Requisito Funcional | Conteúdo do aviso | TRANSCRICAO | [09:43] Diego |
| PRD-FR-14 | `docs/PRD.md` | Requisito Funcional | Recusar URL sem https | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-01 | `docs/PRD.md` | Requisito Não Funcional | Chegada do aviso em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-NFR-02 | `docs/PRD.md` | Requisito Não Funcional | Status e aviso registrados de forma atômica | TRANSCRICAO | [09:06] Diego |
| PRD-NFR-03 | `docs/PRD.md` | Requisito Não Funcional | Entrega at-least-once; a exceção por remoção do webhook é proposta | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-04 | `docs/PRD.md` | Requisito Não Funcional | Cliente lento não afeta a operação de pedidos | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-05 | `docs/PRD.md` | Requisito Não Funcional | Timeout de 10 segundos | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-06 | `docs/PRD.md` | Requisito Não Funcional | Secret exclusiva por webhook | TRANSCRICAO | [09:21] Sofia |
| PRD-NFR-07 | `docs/PRD.md` | Requisito Não Funcional | CRUD com qualquer role autenticada, por enquanto; a extensão à troca de secret e às entregas é proposta | TRANSCRICAO | [09:37] Sofia |
| PRD-NFR-08 | `docs/PRD.md` | Restrição | Limite de 64KB, com erro acima disso | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-09 | `docs/PRD.md` | Restrição | Ordem só por pedido e com um único worker | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-10 | `docs/PRD.md` | Restrição | Reuso dos padrões, sem ferramentas novas | TRANSCRICAO | [09:29] Bruno |
| PRD-DEC-01 | `docs/PRD.md` | Trade-off | Registrar junto e enviar depois | TRANSCRICAO | [09:06] Diego |
| PRD-DEC-02 | `docs/PRD.md` | Trade-off | Desistir após cerca de 15 horas | TRANSCRICAO | [09:17] Marcos |
| PRD-DEC-03 | `docs/PRD.md` | Trade-off | Uma secret por webhook, com carência na troca | TRANSCRICAO | [09:22] Sofia |
| PRD-DEC-04 | `docs/PRD.md` | Trade-off | At-least-once, com descarte de repetição no cliente | TRANSCRICAO | [09:26] Larissa |
| PRD-DEC-05 | `docs/PRD.md` | Trade-off | Aviso como retrato do momento da mudança | TRANSCRICAO | [09:52] Larissa |
| PRD-DEP-01 | `docs/PRD.md` | Dependência | Revisão de segurança com dois dias úteis | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-02 | `docs/PRD.md` | Dependência | Documentação no portal do desenvolvedor | TRANSCRICAO | [09:40] Marcos |
| PRD-DEP-03 | `docs/PRD.md` | Dependência | Revisão do design por Larissa, Bruno e Diego | TRANSCRICAO | [09:50] Larissa |
| PRD-DEP-04 | `docs/PRD.md` | Dependência | Cliente confere a assinatura do lado dele | TRANSCRICAO | [09:20] Sofia |
| PRD-DEP-05 | `docs/PRD.md` | Dependência | Mudança no método changeStatus | TRANSCRICAO | [09:40] Bruno |
| PRD-PRAZO-01 | `docs/PRD.md` | Restrição | Três sprints, com a revisão da Sofia | TRANSCRICAO | [09:47] Larissa |
| PRD-PRAZO-02 | `docs/PRD.md` | Restrição | Atlas espera a entrega para o fim de novembro | TRANSCRICAO | [09:45] Marcos |
| PRD-PRAZO-03 | `docs/PRD.md` | Restrição | Divisão das três sprints por bloco de trabalho | TRANSCRICAO | [09:46] Larissa |
| PRD-RISK-01 | `docs/PRD.md` | Risco | Atraso leva a Atlas a um concorrente | TRANSCRICAO | [09:00] Marcos |
| PRD-RISK-02 | `docs/PRD.md` | Risco | Cliente lento atrasa os outros; dedução a partir do timeout de 10s e do worker único | TRANSCRICAO | [09:42] Diego |
| PRD-RISK-03 | `docs/PRD.md` | Risco | Cliente não descarta repetições | TRANSCRICAO | [09:25] Sofia |
| PRD-RISK-04 | `docs/PRD.md` | Risco | Sem vínculo entre usuário e customer | CODIGO | `prisma/schema.prisma` |
| PRD-RISK-05 | `docs/PRD.md` | Risco | Rajada de chamadas ao cliente | TRANSCRICAO | [09:38] Diego |
| PRD-RISK-06 | `docs/PRD.md` | Risco | Cliente não percebe a falha do webhook | TRANSCRICAO | [09:37] Marcos |
| PRD-CA-01 | `docs/PRD.md` | Critério de aceite | Cadastro, secret e aviso funcionando | TRANSCRICAO | [09:31] Marcos |
| PRD-CA-02 | `docs/PRD.md` | Critério de aceite | Chegada do aviso em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-CA-03 | `docs/PRD.md` | Critério de aceite | Status não escolhido não gera aviso | TRANSCRICAO | [09:34] Bruno |
| PRD-CA-04 | `docs/PRD.md` | Critério de aceite | Avisos entregues após duas horas de indisponibilidade | TRANSCRICAO | [09:16] Diego |
| PRD-CA-05 | `docs/PRD.md` | Critério de aceite | Assinatura confere, inclusive durante a troca | TRANSCRICAO | [09:21] Sofia |
| PRD-CA-06 | `docs/PRD.md` | Critério de aceite | Histórico com as últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-07 | `docs/PRD.md` | Critério de aceite | Reenvio só por ADMIN e registrado | TRANSCRICAO | [09:36] Sofia |
| PRD-CA-08 | `docs/PRD.md` | Critério de aceite | Pedidos funcionam com o cliente fora do ar | TRANSCRICAO | [09:04] Bruno |
| PRD-CA-09 | `docs/PRD.md` | Critério de aceite | Revisão de segurança aprovada | TRANSCRICAO | [09:49] Sofia |
| PRD-TST-01 | `docs/PRD.md` | Teste | Integração, com falha forçada no registro | TRANSCRICAO | [09:40] Bruno |
| PRD-TST-02 | `docs/PRD.md` | Teste | Ponta a ponta, do cadastro ao recebimento | TRANSCRICAO | [09:46] Larissa |
| PRD-TST-03 | `docs/PRD.md` | Teste | Cliente lento, fora do ar e com erro | TRANSCRICAO | [09:15] Diego |
| PRD-TST-04 | `docs/PRD.md` | Teste | Segurança e revisão do código | TRANSCRICAO | [09:46] Sofia |
| PRD-TST-05 | `docs/PRD.md` | Teste | Regressão dos testes de pedidos | CODIGO | `tests/orders.test.ts` |
| RFC-PROP-01 | `docs/RFC.md` | Decisão | Evento gravado na transação do status | TRANSCRICAO | [09:06] Diego |
| RFC-PROP-02 | `docs/RFC.md` | Decisão | Filtro resolvido na inserção, assim como o conteúdo | TRANSCRICAO | [09:34] Bruno |
| RFC-PROP-03 | `docs/RFC.md` | Decisão | Worker único, separado, em polling | TRANSCRICAO | [09:10] Larissa |
| RFC-PROP-04 | `docs/RFC.md` | Decisão | Tentativas limitadas e DLQ | TRANSCRICAO | [09:17] Larissa |
| RFC-PROP-05 | `docs/RFC.md` | Decisão | At-least-once com identificador | TRANSCRICAO | [09:26] Larissa |
| RFC-PROP-06 | `docs/RFC.md` | Decisão | HMAC, secret por endpoint e rotação | TRANSCRICAO | [09:22] Sofia |
| RFC-PROP-07 | `docs/RFC.md` | Decisão | Reuso máximo do que já existe | TRANSCRICAO | [09:30] Larissa |
| RFC-ALT-01 | `docs/RFC.md` | Alternativa descartada | Chamada HTTP síncrona | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | `docs/RFC.md` | Alternativa descartada | Redis Streams | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | `docs/RFC.md` | Alternativa descartada | Trigger do MySQL | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | `docs/RFC.md` | Alternativa descartada | Retry sem limite | TRANSCRICAO | [09:15] Diego |
| RFC-ALT-05 | `docs/RFC.md` | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-QA-01 | `docs/RFC.md` | Questão em aberto | Limite de ritmo de envio | TRANSCRICAO | [09:39] Diego |
| RFC-QA-02 | `docs/RFC.md` | Questão em aberto | Endurecer as roles do cadastro | TRANSCRICAO | [09:37] Sofia |
| RFC-QA-03 | `docs/RFC.md` | Questão em aberto | Ordem com vários workers | TRANSCRICAO | [09:13] Diego |
| RFC-QA-04 | `docs/RFC.md` | Questão em aberto | E-mail de aviso em fase futura | TRANSCRICAO | [09:37] Larissa |
| RFC-QE-01 | `docs/RFC.md` | Proposta | Duas assinaturas na carência e recusa de nova troca nela; a reunião definiu só a validade de 24h | TRANSCRICAO | [09:21] Sofia |
| RFC-QE-02 | `docs/RFC.md` | Questão levantada na escrita | Como guardar a secret; hash de mão única não serve | CODIGO | `src/modules/auth/auth.service.ts` |
| RFC-QE-03 | `docs/RFC.md` | Questão levantada na escrita | Horário do envio fora da assinatura | TRANSCRICAO | [09:44] Diego |
| RFC-QE-04 | `docs/RFC.md` | Questão levantada na escrita | Contagem das 5 tentativas com cinco intervalos | TRANSCRICAO | [09:17] Diego |
| RFC-QE-05 | `docs/RFC.md` | Proposta | Começar com envio sequencial, medir o atraso e validar a condição da meta | TRANSCRICAO | [09:12] Diego |
| RFC-QE-06 | `docs/RFC.md` | Questão levantada na escrita | Usuário sem vínculo com customer | CODIGO | `prisma/schema.prisma` |
| RFC-QE-07 | `docs/RFC.md` | Questão levantada na escrita | Cadastro público aceita role ADMIN | CODIGO | `src/modules/auth/auth.routes.ts` |
| RFC-QE-08 | `docs/RFC.md` | Proposta | Remover o webhook apaga pendentes, histórico e DLQ; a reunião definiu só o DELETE | TRANSCRICAO | [09:33] Bruno |
| RFC-IMP-01 | `docs/RFC.md` | Impacto | Mais trabalho na transação do status | CODIGO | `src/modules/orders/order.service.ts` |
| RFC-IMP-02 | `docs/RFC.md` | Impacto | Segundo processo Node para operar | TRANSCRICAO | [09:11] Diego |
| RFC-IMP-03 | `docs/RFC.md` | Impacto | Rotas atuais sem mudança de contrato | CODIGO | `src/routes/index.ts` |
| RFC-IMP-04 | `docs/RFC.md` | Impacto | Três sprints e revisão de segurança | TRANSCRICAO | [09:46] Larissa |
| RFC-RISK-01 | `docs/RFC.md` | Risco | Falha na outbox impede a mudança de status | TRANSCRICAO | [09:40] Bruno |
| RFC-RISK-02 | `docs/RFC.md` | Risco | Clientes lentos atrasam a fila única; dedução | TRANSCRICAO | [09:42] Diego |
| RFC-RISK-03 | `docs/RFC.md` | Risco | Evento em retry é ultrapassado pelo seguinte; dedução | TRANSCRICAO | [09:12] Diego |
| RFC-RISK-04 | `docs/RFC.md` | Risco | Lacunas de autorização herdadas | CODIGO | `src/modules/auth/auth.schemas.ts` |
| FDD-OBJ-01 | `docs/FDD.md` | Objetivo técnico | Atomicidade entre status e evento | TRANSCRICAO | [09:06] Diego |
| FDD-OBJ-02 | `docs/FDD.md` | Objetivo técnico | Chegada em menos de 10 segundos; a condição de fila é hipótese a validar | TRANSCRICAO | [09:02] Marcos |
| FDD-OBJ-03 | `docs/FDD.md` | Objetivo técnico | Nenhuma chamada HTTP na transação | TRANSCRICAO | [09:04] Bruno |
| FDD-OBJ-04 | `docs/FDD.md` | Objetivo técnico | Todo evento termina entregue ou na DLQ; a exceção por remoção é proposta | TRANSCRICAO | [09:15] Diego |
| FDD-OBJ-05 | `docs/FDD.md` | Objetivo técnico | Toda requisição assinada | TRANSCRICAO | [09:19] Sofia |
| FDD-OBJ-06 | `docs/FDD.md` | Objetivo técnico | Ordem por pedido com um worker | TRANSCRICAO | [09:12] Diego |
| FDD-EXC-01 | `docs/FDD.md` | Fora de escopo | Limite de ritmo de envio | TRANSCRICAO | [09:39] Diego |
| FDD-EXC-02 | `docs/FDD.md` | Fora de escopo | Vários workers em paralelo | TRANSCRICAO | [09:13] Diego |
| FDD-EXC-03 | `docs/FDD.md` | Fora de escopo | Arquivamento das linhas entregues | TRANSCRICAO | [09:08] Diego |
| FDD-EXC-04 | `docs/FDD.md` | Fora de escopo | E-mail e painel visual | TRANSCRICAO | [09:48] Larissa |
| FDD-EXC-05 | `docs/FDD.md` | Proposta | Fora de escopo: evento na criação do pedido; a reunião só tratou do changeStatus | TRANSCRICAO | [09:40] Bruno |
| FDD-EXC-06 | `docs/FDD.md` | Proposta | Fora de escopo: correção do cadastro público de usuários | CODIGO | `src/modules/auth/auth.routes.ts` |
| FDD-DADOS-01 | `docs/FDD.md` | Modelo de dados | Configuração com url, secret, customer_id e estado ativo | TRANSCRICAO | [09:21] Bruno |
| FDD-DADOS-02 | `docs/FDD.md` | Modelo de dados | Outbox com índices por status e created_at | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-03 | `docs/FDD.md` | Modelo de dados | Histórico com resultado, resposta e tempo; o payload vem da outbox, e o nome da tabela é proposta | TRANSCRICAO | [09:34] Marcos |
| FDD-DADOS-04 | `docs/FDD.md` | Modelo de dados | DLQ com payload, motivo e horário | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-01 | `docs/FDD.md` | Fluxo | Publicação com o tx da transação atual | TRANSCRICAO | [09:41] Bruno |
| FDD-FLUXO-02 | `docs/FDD.md` | Fluxo | Polling, processamento e marcação | TRANSCRICAO | [09:09] Diego |
| FDD-FLUXO-03 | `docs/FDD.md` | Fluxo | Retry com 1m, 5m, 30m, 2h e 12h | TRANSCRICAO | [09:17] Larissa |
| FDD-FLUXO-04 | `docs/FDD.md` | Fluxo | DLQ e replay como pendente | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-05 | `docs/FDD.md` | Fluxo | Rotação de secret com carência de 24h; a recusa de nova troca nela e a reserva antes de gerar a secret são proposta | TRANSCRICAO | [09:21] Sofia |
| FDD-FLUXO-06 | `docs/FDD.md` | Proposta | Remoção do webhook durante o processamento; a reunião definiu só o DELETE | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-01 | `docs/FDD.md` | Contrato | POST de cadastro, com customer_id no corpo | TRANSCRICAO | [09:32] Larissa |
| FDD-CONTRATO-02 | `docs/FDD.md` | Contrato | GET dos webhooks de um customer | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | `docs/FDD.md` | Contrato | PATCH para editar | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | `docs/FDD.md` | Contrato | DELETE para remover; o efeito em cascata é proposta | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | `docs/FDD.md` | Contrato | Nova secret pela API; caminho da rota, role e 409 são proposta | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | `docs/FDD.md` | Contrato | GET /webhooks/:id/deliveries; a role é proposta | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | `docs/FDD.md` | Contrato | POST /admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-08 | `docs/FDD.md` | Contrato | Headers e corpo enviados ao cliente | TRANSCRICAO | [09:44] Diego |
| FDD-ERRO-01 | `docs/FDD.md` | Erro | WEBHOOK_NOT_FOUND | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | `docs/FDD.md` | Erro | WEBHOOK_INVALID_URL | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-03 | `docs/FDD.md` | Proposta | WEBHOOK_CUSTOMER_NOT_FOUND, pela regra do prefixo | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-04 | `docs/FDD.md` | Proposta | WEBHOOK_DEAD_LETTER_NOT_FOUND, pela regra do prefixo | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-05 | `docs/FDD.md` | Proposta | WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED, pela regra do prefixo | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-06 | `docs/FDD.md` | Erro | Sem resposta em 10 segundos; nome do código é proposta | TRANSCRICAO | [09:42] Diego |
| FDD-ERRO-07 | `docs/FDD.md` | Proposta | WEBHOOK_DELIVERY_FAILED para cliente fora do ar | TRANSCRICAO | [09:15] Diego |
| FDD-ERRO-08 | `docs/FDD.md` | Proposta | WEBHOOK_DELIVERY_REJECTED para resposta fora de 2xx | TRANSCRICAO | [09:15] Diego |
| FDD-ERRO-09 | `docs/FDD.md` | Erro | Payload acima de 64KB; nome do código e ida direta à DLQ são proposta | TRANSCRICAO | [09:24] Larissa |
| FDD-ERRO-10 | `docs/FDD.md` | Erro | WEBHOOK_SECRET_REQUIRED; o uso no worker é proposta | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-11 | `docs/FDD.md` | Proposta | WEBHOOK_ROTATION_IN_PROGRESS, para preservar as 24h da secret anterior | TRANSCRICAO | [09:21] Sofia |
| FDD-RES-01 | `docs/FDD.md` | Resiliência | Timeout de 10 segundos | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | `docs/FDD.md` | Resiliência | Retry com backoff | TRANSCRICAO | [09:15] Diego |
| FDD-RES-03 | `docs/FDD.md` | Resiliência | DLQ em tabela separada | TRANSCRICAO | [09:18] Diego |
| FDD-RES-04 | `docs/FDD.md` | Proposta | Consulta ao GET /orders como reconciliação | TRANSCRICAO | [09:00] Marcos |
| FDD-RES-05 | `docs/FDD.md` | Resiliência | Eventos persistidos sobrevivem à queda do worker; dedução | TRANSCRICAO | [09:06] Diego |
| FDD-RES-06 | `docs/FDD.md` | Proposta | Encerrar esperando o envio em curso; o servidor atual não espera | CODIGO | `src/server.ts` |
| FDD-PAR-01 | `docs/FDD.md` | Parâmetro | Polling de 2 segundos | TRANSCRICAO | [09:10] Larissa |
| FDD-PAR-02 | `docs/FDD.md` | Parâmetro | Timeout de 10 segundos | TRANSCRICAO | [09:42] Diego |
| FDD-PAR-03 | `docs/FDD.md` | Parâmetro | Esperas do retry | TRANSCRICAO | [09:17] Larissa |
| FDD-PAR-04 | `docs/FDD.md` | Parâmetro | 64KB | TRANSCRICAO | [09:24] Larissa |
| FDD-PAR-05 | `docs/FDD.md` | Parâmetro | Carência de 24 horas | TRANSCRICAO | [09:22] Sofia |
| FDD-PAR-06 | `docs/FDD.md` | Proposta | Lote de 10 eventos; a reunião disse "batch pequeno" | TRANSCRICAO | [09:08] Diego |
| FDD-PAR-07 | `docs/FDD.md` | Proposta | 60 segundos para linha presa, acima do timeout de 10 | TRANSCRICAO | [09:42] Diego |
| FDD-PAR-08 | `docs/FDD.md` | Proposta | Guardar os primeiros 1.000 caracteres da resposta | TRANSCRICAO | [09:34] Marcos |
| FDD-LOG-01 | `docs/FDD.md` | Proposta | Início e fim do worker, no padrão do servidor | CODIGO | `src/server.ts` |
| FDD-LOG-02 | `docs/FDD.md` | Proposta | Entrega com sucesso, com tempo de resposta | TRANSCRICAO | [09:34] Marcos |
| FDD-LOG-03 | `docs/FDD.md` | Proposta | Falha de entrega | TRANSCRICAO | [09:15] Diego |
| FDD-LOG-04 | `docs/FDD.md` | Proposta | Evento movido para a DLQ | TRANSCRICAO | [09:18] Diego |
| FDD-LOG-05 | `docs/FDD.md` | Requisito Não Funcional | Log de quem fez o replay | TRANSCRICAO | [09:36] Sofia |
| FDD-LOG-06 | `docs/FDD.md` | Proposta | Log da remoção, com o total de pendentes descartados | TRANSCRICAO | [09:33] Bruno |
| FDD-MET-01 | `docs/FDD.md` | Proposta | Tempo até a primeira confirmação do cliente | TRANSCRICAO | [09:34] Marcos |
| FDD-MET-02 | `docs/FDD.md` | Proposta | Atraso da fila | TRANSCRICAO | [09:07] Bruno |
| FDD-MET-03 | `docs/FDD.md` | Proposta | Eventos pendentes | TRANSCRICAO | [09:07] Bruno |
| FDD-MET-04 | `docs/FDD.md` | Proposta | Taxa de falha por webhook | TRANSCRICAO | [09:37] Marcos |
| FDD-MET-05 | `docs/FDD.md` | Proposta | Itens na DLQ sem replay | TRANSCRICAO | [09:18] Diego |
| FDD-MET-06 | `docs/FDD.md` | Proposta | Estimativa do tempo até o início do primeiro envio, para acompanhar a meta de 10s | TRANSCRICAO | [09:02] Marcos |
| FDD-TRACE-01 | `docs/FDD.md` | Proposta | Correlação pelo id do evento | TRANSCRICAO | [09:25] Diego |
| FDD-TRACE-02 | `docs/FDD.md` | Proposta | Correlação com a requisição pelo log http_request | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-INT-01 | `docs/FDD.md` | Integração | Chamada no changeStatus, com o mesmo tx | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-INT-02 | `docs/FDD.md` | Integração | Status aceitos no filtro | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-INT-03 | `docs/FDD.md` | Integração | Classes de erro do módulo | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-INT-04 | `docs/FDD.md` | Integração | Error middleware sem mudança | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-INT-05 | `docs/FDD.md` | Integração | authenticate e requireRole | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-INT-06 | `docs/FDD.md` | Integração | Validação com Zod | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-INT-07 | `docs/FDD.md` | Integração | Registro das rotas | CODIGO | `src/routes/index.ts` |
| FDD-INT-08 | `docs/FDD.md` | Integração | Montagem do módulo | CODIGO | `src/app.ts` |
| FDD-INT-09 | `docs/FDD.md` | Integração | Ocultar a secret nos logs | CODIGO | `src/shared/logger/index.ts` |
| FDD-INT-10 | `docs/FDD.md` | Integração | Prisma no processo do worker | CODIGO | `src/config/database.ts` |
| FDD-INT-11 | `docs/FDD.md` | Integração | Validação de ambiente única | CODIGO | `src/config/env.ts` |
| FDD-INT-12 | `docs/FDD.md` | Integração | Modelo de processo para o worker | CODIGO | `src/server.ts` |
| FDD-INT-13 | `docs/FDD.md` | Integração | Modelos novos no schema | CODIGO | `prisma/schema.prisma` |
| FDD-INT-14 | `docs/FDD.md` | Integração | Script worker | TRANSCRICAO | [09:11] Larissa |
| FDD-INT-15 | `docs/FDD.md` | Integração | Limpeza das tabelas novas nos testes | CODIGO | `tests/setup.ts` |
| FDD-DEP-01 | `docs/FDD.md` | Dependência | Node.js 20 ou superior | CODIGO | `package.json` |
| FDD-DEP-02 | `docs/FDD.md` | Dependência | MySQL 8.0 | CODIGO | `docker-compose.yml` |
| FDD-DEP-03 | `docs/FDD.md` | Dependência | Versões atuais de Prisma, Zod, Pino e uuid | CODIGO | `package.json` |
| FDD-DEP-04 | `docs/FDD.md` | Dependência | Revisão de segurança da Sofia | TRANSCRICAO | [09:46] Sofia |
| FDD-DEP-05 | `docs/FDD.md` | Dependência | Definição de como guardar a secret | CODIGO | `src/modules/auth/auth.service.ts` |
| FDD-CA-01 | `docs/FDD.md` | Critério de aceite | Evento gravado na mesma transação | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-02 | `docs/FDD.md` | Critério de aceite | Falha na outbox desfaz tudo | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-03 | `docs/FDD.md` | Critério de aceite | Sem webhook interessado, sem linha | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-04 | `docs/FDD.md` | Critério de aceite | Chegada em menos de 10 segundos, medida em destino de teste | TRANSCRICAO | [09:02] Marcos |
| FDD-CA-05 | `docs/FDD.md` | Critério de aceite | Assinatura confere com o vetor de teste | TRANSCRICAO | [09:20] Sofia |
| FDD-CA-06 | `docs/FDD.md` | Critério de aceite | Timeout gera falha e retry | TRANSCRICAO | [09:42] Diego |
| FDD-CA-07 | `docs/FDD.md` | Critério de aceite | Evento na DLQ após a última tentativa | TRANSCRICAO | [09:18] Diego |
| FDD-CA-08 | `docs/FDD.md` | Critério de aceite | Mesmo id e mesmo corpo em todas as tentativas | TRANSCRICAO | [09:52] Larissa |
| FDD-CA-09 | `docs/FDD.md` | Critério de aceite | Replay só por ADMIN e auditado | TRANSCRICAO | [09:36] Sofia |
| FDD-CA-10 | `docs/FDD.md` | Critério de aceite | URL http recusada | TRANSCRICAO | [09:23] Sofia |
| FDD-CA-11 | `docs/FDD.md` | Proposta | Secret fora dos logs, motivada por um vazamento em log de cliente | TRANSCRICAO | [09:22] Diego |
| FDD-CA-12 | `docs/FDD.md` | Critério de aceite | Payload acima de 64KB não é enviado; o destino na DLQ é proposta | TRANSCRICAO | [09:24] Larissa |
| FDD-CA-13 | `docs/FDD.md` | Critério de aceite | Encerrar o worker não perde evento; dedução do registro na outbox | TRANSCRICAO | [09:06] Diego |
| FDD-CA-14 | `docs/FDD.md` | Critério de aceite | Testes atuais de pedidos passam | CODIGO | `tests/orders.test.ts` |
| FDD-CA-15 | `docs/FDD.md` | Proposta | Segunda rotação recusada na carência, inclusive em pedidos simultâneos | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-16 | `docs/FDD.md` | Proposta | Chegada ao destino saudável atrás de um lento | TRANSCRICAO | [09:02] Marcos |
| FDD-CA-17 | `docs/FDD.md` | Proposta | Remoção antes da reserva e durante o envio | TRANSCRICAO | [09:33] Bruno |
| FDD-RISK-01 | `docs/FDD.md` | Risco | Cliente lento segura o worker; dedução | TRANSCRICAO | [09:42] Diego |
| FDD-RISK-02 | `docs/FDD.md` | Risco | Retry ultrapassado pelo evento seguinte; dedução | TRANSCRICAO | [09:12] Diego |
| FDD-RISK-03 | `docs/FDD.md` | Risco | Erro na outbox bloqueia a mudança de status | TRANSCRICAO | [09:40] Bruno |
| FDD-RISK-04 | `docs/FDD.md` | Risco | Transação mais longa, sem tempo limite configurado | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-RISK-05 | `docs/FDD.md` | Risco | Mudanças simultâneas do mesmo pedido | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-RISK-06 | `docs/FDD.md` | Risco | Acesso a webhook de outro customer | CODIGO | `prisma/schema.prisma` |
| FDD-RISK-07 | `docs/FDD.md` | Risco | ADMIN criado pelo cadastro público | CODIGO | `src/modules/auth/auth.schemas.ts` |
| FDD-RISK-08 | `docs/FDD.md` | Risco | URL apontando para endereço interno; levantado na escrita | TRANSCRICAO | [09:19] Sofia |
| FDD-RISK-09 | `docs/FDD.md` | Risco | Crescimento da outbox | TRANSCRICAO | [09:07] Bruno |
| ADR-001 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Outbox no MySQL, na transação do pedido | TRANSCRICAO | [09:08] Larissa |
| ADR-001-ALT-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa descartada | Chamada síncrona no changeStatus | TRANSCRICAO | [09:06] Diego |
| ADR-001-ALT-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa descartada | Redis Streams ou fila dedicada | TRANSCRICAO | [09:07] Larissa |
| ADR-002 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Decisão | Worker em polling de 2 segundos | TRANSCRICAO | [09:10] Larissa |
| ADR-002-SUB-01 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Decisão | Processo separado da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-SUB-02 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Restrição | Ordem por pedido, só com um worker | TRANSCRICAO | [09:13] Larissa |
| ADR-002-ALT-01 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Alternativa descartada | Trigger no banco | TRANSCRICAO | [09:09] Diego |
| ADR-002-ALT-02 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Alternativa descartada | Worker dentro da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-ALT-03 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Alternativa adiada | Vários workers em paralelo | TRANSCRICAO | [09:13] Diego |
| ADR-003 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | 5 tentativas, com 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| ADR-003-SUB-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | DLQ em tabela separada, com replay manual | TRANSCRICAO | [09:18] Diego |
| ADR-003-SUB-02 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Replay só por ADMIN | TRANSCRICAO | [09:36] Larissa |
| ADR-003-ALT-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa descartada | Três tentativas | TRANSCRICAO | [09:16] Diego |
| ADR-003-ALT-02 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa descartada | Retry sem limite | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-03 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa descartada | Marcar a falha na própria outbox | TRANSCRICAO | [09:17] Larissa |
| ADR-004 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Decisão | HMAC-SHA256, secret por endpoint e rotação com 24h | TRANSCRICAO | [09:22] Sofia |
| ADR-004-SUB-01 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Restrição | URL só com https | TRANSCRICAO | [09:23] Sofia |
| ADR-004-ALT-01 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Alternativa descartada | Secret única da plataforma | TRANSCRICAO | [09:21] Sofia |
| ADR-004-ALT-02 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Contraste | Corte imediato na rotação, não proposto na reunião | TRANSCRICAO | [09:21] Sofia |
| ADR-005 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | At-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| ADR-005-ALT-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| ADR-006 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Reuso máximo dos padrões do projeto | TRANSCRICAO | [09:30] Larissa |
| ADR-006-SUB-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Função publishWebhookEvent com o tx | TRANSCRICAO | [09:41] Bruno |
| ADR-006-SUB-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Fato do código | Códigos fixos em NotFoundError e ValidationError | CODIGO | `src/shared/errors/http-errors.ts` |
| ADR-006-ALT-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Alternativa descartada | Injetar o repository no OrderService | TRANSCRICAO | [09:41] Diego |
| ADR-006-ALT-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Alternativa descartada | Compartilhar o PrismaClient | TRANSCRICAO | [09:30] Bruno |
| ADR-007 | `docs/adrs/ADR-007-filtro-e-payload-resolvidos-na-insercao.md` | Decisão | Payload em snapshot na inserção | TRANSCRICAO | [09:52] Bruno |
| ADR-007-SUB-01 | `docs/adrs/ADR-007-filtro-e-payload-resolvidos-na-insercao.md` | Decisão | Filtro de status na inserção | TRANSCRICAO | [09:34] Bruno |
| ADR-007-ALT-01 | `docs/adrs/ADR-007-filtro-e-payload-resolvidos-na-insercao.md` | Alternativa descartada | Guardar só o order_id | TRANSCRICAO | [09:51] Bruno |
| ADR-007-ALT-02 | `docs/adrs/ADR-007-filtro-e-payload-resolvidos-na-insercao.md` | Alternativa descartada | Filtrar na hora do envio | TRANSCRICAO | [09:34] Diego |
