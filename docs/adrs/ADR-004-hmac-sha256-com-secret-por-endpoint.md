# ADR-004: Assinatura HMAC-SHA256 com secret por endpoint

- **Data do registro:** 22/12/2026
- **Decisores:** Sofia (Segurança), Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)
- **ADRs relacionados:** [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md)

## Status

Aceito. Decidido na reunião técnica ([09:22] Sofia). A implementação passa por revisão da Sofia antes do deploy, com pelo menos dois dias úteis reservados ([09:46] Sofia).

## Contexto

Os webhooks levam dados de pedidos para um endereço fora da nossa infraestrutura. O cliente precisa confirmar que a requisição partiu de nós e que ninguém alterou o conteúdo no caminho ([09:19] Sofia).

O vazamento de secret é um risco conhecido: um cliente já expôs a dele em log de aplicação ([09:22] Diego).

## Decisão

Assinar o corpo de cada requisição com **HMAC-SHA256**, usando uma **secret exclusiva de cada endpoint** de webhook.

- A assinatura vai no header `X-Signature`, e o cliente a confere do lado dele ([09:20] Sofia).
- A plataforma gera a secret e a devolve na criação do webhook ([09:31] Marcos).
- O cliente pode pedir uma nova secret pela API. A anterior continua válida por 24 horas, para dar tempo de migrar os sistemas dele ([09:21] Sofia).
- A URL precisa ser `https`. Cadastro com `http` é recusado ([09:23] Sofia).

## Alternativas Consideradas

### Secret única para toda a plataforma

- **A favor:** uma só credencial para gerar, guardar e trocar.
- **Contra:** se vaza uma, vaza tudo ([09:21] Sofia).
- **Resultado:** descartada.

### Rotação com corte imediato

- **A favor:** a secret antiga deixa de valer na hora, e não há período com duas secrets.
- **Contra:** o cliente rejeitaria avisos legítimos até atualizar os sistemas dele.
- **Resultado:** não foi proposta na reunião. Fica registrada como contraste, porque é o que a carência de 24 horas evita ([09:21] Sofia).

## Consequências

**Positivas**

- O cliente valida a origem e a integridade com um padrão de mercado, disponível em bibliotecas comuns ([09:20] Sofia).
- O vazamento da secret de um endpoint não compromete os outros.
- O cliente ganha 24 horas para trocar a secret sem deixar de receber avisos, desde que se confirme como assinar nesse período (veja "Pontos levantados na escrita").

**Negativas**

- A plataforma passa a guardar uma secret por endpoint, e duas durante a rotação.
- A secret precisa ser recuperável para assinar. O hash de mão única que o projeto usa para senhas, com bcrypt, não serve aqui.
- A validação depende de o cliente implementar a conferência.

**Trade-off assumido:** aceitamos guardar e rotacionar muitas secrets para que o vazamento de uma delas não comprometa os outros endpoints.

## Pontos levantados na escrita

Ficam para a revisão da Sofia:

- **Assinatura na carência:** quem assina somos nós, então manter a secret antiga "válida" não basta. A proposta é enviar as duas assinaturas durante as 24 horas.
- **Segunda rotação na carência:** a reunião não tratou do caso. Descartar a secret mais antiga encurtaria as 24 horas garantidas ([09:21] Sofia). A proposta é recusar a nova troca até a carência acabar. O custo é que uma secret nova que vaze nesse período não pode ser trocada no mesmo webhook. A alternativa é aceitar trocas sobrepostas, com um prazo para cada secret.
- **Armazenamento da secret:** a reunião não definiu como protegê-la no banco.
- **`X-Timestamp` fora da assinatura:** o HMAC cobre só o corpo ([09:22] Sofia). O horário enviado no header pode ser alterado sem invalidar a assinatura, o que enfraquece o uso contra replay sugerido pelo Diego ([09:44] Diego).
- **Secret em log:** a lista de campos ocultados pelo logger ainda não inclui a secret.

## Referências

- `src/modules/auth/auth.service.ts`: uso atual de bcrypt, que não atende a este caso
- `src/shared/logger/index.ts`: lista de campos ocultados nos logs
