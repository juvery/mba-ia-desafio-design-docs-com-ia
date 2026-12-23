# Da Reunião ao Documento: Design Docs Gerados por IA

Entrega do desafio do módulo Design Docs com IA, do MBA em Engenharia de Software com IA da Full Cycle. O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Sobre o desafio

Uma empresa opera um sistema de gestão de pedidos (OMS) e decidiu, em uma reunião de 55 minutos, como avisar os clientes por webhook quando o status de um pedido muda. O único registro é a [transcrição](TRANSCRICAO.md). A tarefa é transformar essa conversa, somada ao código existente, em documentação que o time consiga usar para começar a implementar: PRD, RFC, FDD, ADRs e um tracker que mostra de onde veio cada item.

A dificuldade não está em gerar texto, e sim em não inventar. A conversa mistura decisões, ideias descartadas, falas corrigidas no minuto seguinte e pontos que ninguém percebeu que ficaram soltos. O trabalho foi separar uma coisa da outra e deixar claro, em cada documento, o que foi decidido e o que é proposta minha.

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
|---|---|
| Claude Code com o modelo Opus 5.6 | Leitura da transcrição e do código, inventário de fatos, redação dos documentos e dos scripts de conferência |
| Subagentes do Claude Code com o modelo Sonnet | Três revisões independentes, só de leitura: revisor de ADRs, auditor de fidelidade e "desenvolvedor que vai implementar" |
| Outro agente de IA | Parecer independente sobre o pacote já publicado |
| Claude in Chrome | Leitura do enunciado, das aulas e dos prompts do curso na plataforma e no Notion |

Do material do curso, usei como ponto de partida os prompts de entrevista para PRD e FDD e o plugin `adrs-management`. Eles foram adaptados: o plugin de ADRs usa seções em inglês e proíbe citar classes do código, e o enunciado pede o contrário.

Também usei scripts em Python, sem IA, para conferir o que não deve depender de opinião: horários e nomes da transcrição, caminhos de arquivo, links, seções obrigatórias e cobertura do tracker.

## Workflow adotado

1. **Contextualização.** A IA leu a transcrição inteira e o código antes de propor qualquer documento.
2. **Inventário de fatos.** Cada fala relevante foi classificada como decisão, requisito, restrição, item descartado, questão em aberto ou fato do código, sempre com a origem. Foram 91 itens, incluindo 13 lacunas que a reunião não percebeu.
3. **Decisão sobre as lacunas.** Antes da redação, aprovei como tratar as cinco que mais mudavam o resultado, como a contagem das tentativas e o destino de um payload grande demais.
4. **Documentos, na ordem do enunciado.** ADRs, RFC, FDD, PRD, tracker e este README. Cada um partiu dos anteriores e do inventário.
5. **Revisão.** Conferência automática depois de cada documento e revisões independentes, uma para os ADRs e duas para o restante. Com o pacote pronto, mais uma, externa.
6. **Correção.** Cada apontamento foi verificado na fonte antes de ser aplicado.

Duas regras valeram para todos os documentos:

- O que a reunião não decidiu entra rotulado como **proposta**, questão levantada na escrita ou avaliação do documento.
- Cada item com ID em um documento precisa de uma linha no tracker, e cada linha do tracker precisa existir em um documento. O script falha nos dois casos.

## Prompts customizados

Os prompts abaixo foram usados nas revisões, escritos com o Claude Code durante o trabalho. Os subagentes não receberam a minha opinião sobre os documentos, para não repetirem o meu viés.

### Auditor de fidelidade

Aplicado ao RFC, ao FDD, ao PRD e ao tracker.

```text
Você é auditor de fidelidade de documentação técnica. Trabalhe só em leitura: não altere arquivos.

- Fontes: TRANSCRICAO.md (leia inteira) e o código em src/, prisma/ e tests/.
- Objeto: docs/RFC.md, docs/FDD.md, docs/PRD.md e docs/TRACKER.md. Os ADRs em docs/adrs/ servem de comparação.
- Critérios: README.md da raiz, requisitos 1, 2, 3 e 5, "Critérios de Aceite" e "Dicas Finais".

Regra do pacote: o que não foi decidido na reunião nem existe no código só pode aparecer rotulado como
"proposta", como questão levantada na escrita ou como avaliação do documento.

Procure:
1. Afirmação apresentada como decisão, requisito ou fato, sem rótulo, que a transcrição não sustenta ou que o código contradiz.
2. Linha do tracker cuja localização existe, mas não sustenta o resumo. Confira todas, não uma amostra.
3. Contradição entre documentos, incluindo números, nomes de tabela, códigos de erro, rotas e quem decide o quê.
4. Item descartado ou adiado na reunião que aparece como requisito.
5. Decisão, requisito ou restrição da reunião que nenhum documento registra.
6. Conteúdo no documento errado: detalhe de implementação no RFC ou no PRD, ou o mesmo conteúdo repetido em dois documentos na mesma altura.
7. Critério de aceite do README não atendido.

Não aponte estilo nem sugestões genéricas. Para cada problema: arquivo e ID ou frase exata, o que a fonte diz
(horário e nome, ou arquivo:linha), gravidade (alta, média, baixa) e a correção em uma frase.
Se uma categoria estiver limpa, diga em uma linha. Português, no máximo 900 palavras.
```

### Desenvolvedor que vai implementar

Aplicado ao FDD. A restrição de não ler a transcrição é proposital: o documento precisa bastar para quem não estava na reunião.

```text
Você é desenvolvedor pleno e vai implementar a feature de webhooks amanhã. Trabalhe só em leitura:
não altere arquivos e não escreva a implementação.

Leia docs/FDD.md inteiro, os ADRs em docs/adrs/ e o código que o FDD cita. Não leia TRANSCRICAO.md:
você não estava na reunião e só tem os documentos.

Simule a implementação passo a passo: migração, publicação no changeStatus, ciclo do worker, retry, DLQ,
replay, rotação, cada endpoint e os testes. Em cada passo, pergunte se o FDD diz o suficiente para
codificar sem adivinhar.

Relate:
1. Ponto em que você teria de adivinhar algo que muda o comportamento. Diga as duas leituras possíveis.
2. Instrução que não funciona no código real (tipo, assinatura, ordem das operações, comportamento do
   Prisma 5.22, do MySQL 8, do Express 4 ou do Node 20). Cite arquivo:linha.
3. Fluxo com falha lógica: estado sem saída, corrida, evento perdido ou duplicado além do previsto,
   contagem de tentativas errada.
4. Exemplo de contrato que não bate com a descrição.

Não aponte estilo, nem peça funcionalidade nova. Se algo estiver marcado como proposta ou questão em aberto,
só relate se impedir o começo do trabalho. Para cada item: trecho do FDD (ID), o problema, a gravidade
(bloqueia, atrapalha, detalhe) e a menor correção no texto. Português, no máximo 800 palavras.
```

### Revisor de ADRs

Trecho central do prompt.

```text
Confira, afirmação por afirmação:
1. Cada citação "[hh:mm] Nome" sustenta exatamente a frase em que aparece? Aponte citação que existe mas diz
   outra coisa, foi dita por outra pessoa, ou diz menos do que o ADR afirma.
2. Cada afirmação sobre o código é verdadeira no arquivo citado?
3. Alguma frase fora da seção "Pontos levantados na escrita" apresenta como decisão ou fato algo que a reunião
   não disse e o código não mostra? Consequências deduzidas são aceitáveis se a dedução for correta.
4. Alguma decisão da reunião ligada ao tema do ADR ficou de fora, ou algum item descartado aparece como requisito?
5. Contradições entre ADRs.
```

## Iterações e ajustes

Foram quatro ciclos principais de geração, revisão e correção.

### Iteração 1: ADRs

O revisor apontou 9 problemas, nenhum grave. Os mais instrutivos:

- **Interpretação vendida como decisão.** A reunião fechou "5 tentativas" com cinco intervalos. O texto tratava como fato que são cinco novas tentativas depois do envio original. A leitura foi mantida, porque só ela soma as "quase 15 horas" citadas, mas agora aparece como leitura do autor.
- **Palavras na boca de alguém.** O ADR-003 dizia que o Bruno defendeu três tentativas para "liberar a fila mais cedo". Ele só disse que era "mais agressivo".
- **Exagero sobre o código.** O ADR-006 afirmava que todo código `WEBHOOK_*` pedia uma classe nova. Entre as classes com código fixo estão `NotFoundError`, `ValidationError`, `UnauthorizedError` e `ForbiddenError`. Outras, como `BadRequestError` e `ConflictError`, recebem o código no construtor.

Depois dessa rodada, ao desenhar o FDD, apareceu mais um erro no ADR-003: ele dizia que a outbox guardava só a fila ativa, mas as linhas entregues também ficam lá.

### Iteração 2: FDD lido por quem vai implementar

Este ciclo achou o que uma revisão de texto não acharia:

- **Corrida no replay.** A checagem de "já reprocessado" ficava fora da transação. Dois pedidos simultâneos devolveriam o mesmo evento à fila duas vezes.
- **Evento sem saída.** Sem tamanho explícito, o Prisma criaria a coluna do payload da DLQ com 191 caracteres. A gravação falharia, e o evento voltaria a "processando" para sempre.
- **Contrato ambíguo com o cliente.** O formato das duas assinaturas durante a troca de secret permitia duas leituras. Agora há um exemplo literal.
- **Regra contraditória.** O texto dizia que editar o webhook só valia para eventos novos, mas o worker lia a URL no momento do envio.

### Iteração 3: auditoria de fidelidade

O auditor conferiu as linhas do tracker e apontou 15 problemas, nenhum grave:

- **Fala esquecida.** O Marcos disse que há "usuários que representam o cliente", e nenhum documento registrava isso. A premissa pesa, porque o banco não tem esse vínculo e qualquer usuário consegue alterar o webhook de qualquer cliente.
- **Propostas sem rótulo.** Mandar o payload grande direto para a DLQ e esperar o envio em curso antes de encerrar o worker apareciam como fatos.
- **Mitigação que não protegia.** Restringir o cadastro a ADMIN não adianta enquanto o cadastro público de usuários aceitar a role ADMIN.

### Iteração 4: revisão externa do pacote pronto

Com a entrega já publicada, pedi a outro agente um parecer independente. Ele apontou sete problemas, e todos se confirmaram nas fontes:

- **Prazo prometido e não cumprido.** O FDD descartava a secret mais antiga se o cliente fizesse duas trocas seguidas, o que encurtava as 24 horas garantidas pela Sofia. Agora a segunda troca é recusada durante a carência.
- **Mesma meta, três medidas.** O PRD falava em chegada, o FDD em envio, e a métrica contava até a resposta do cliente. Agora a meta é sempre a chegada.
- **Evento sem destino.** "Todo evento termina entregue ou na DLQ" ignorava a remoção do webhook. O novo FDD-FLUXO-06 cobre o caso.
- **Ajustes menores.** Contagem das tentativas, fonte do limite de 64KB, alcance das permissões e um erro neste README sobre as classes com código fixo.

Nem toda sugestão entrou como veio. Recusar a segunda troca tem um custo que o parecer não citava, e ele está registrado no FDD e no ADR-004. O parecer também tratava as duas contagens de tentativas como equivalentes, mas duas falas do Diego favorecem uma delas, e o ADR-003 agora mostra isso.

Duas leituras posteriores trouxeram ajustes menores:

- **Na primeira**, a troca de secret passou a gerar a nova só depois de reservada a troca, e a métrica de início do envio passou a ser descrita como estimativa.
- **Na segunda**, apareceu um alerta que nunca dispararia: o aviso de worker parado dependia de uma métrica publicada pelo próprio worker. Agora o sinal é a falta do log periódico do worker. O FDD também ganhou um cuidado com o arquivamento da outbox, e o RFC foi encurtado para caber em quatro páginas A4, com fonte 10.

### O que a leitura crítica encontrou além da reunião

- **Cadastro público de ADMIN.** `POST /auth/register` não exige autenticação e aceita `role: ADMIN`, o que anula a proteção pedida para o replay.
- **Fala corrigida.** Às 09:31, o Marcos diz que o `customer_id` vem do JWT. Às 09:32, a Larissa corrige: vem no body ou no path. Vale a correção.
- **Decisões depois do resumo.** O id em UUID e o payload em snapshot foram decididos depois que a Larissa resumiu a reunião. Quem parte só do resumo perde as duas.

## Como navegar a entrega

| Ordem | Arquivo | O que responde |
|---|---|---|
| 1 | [docs/PRD.md](docs/PRD.md) | Por que e o quê |
| 2 | [docs/RFC.md](docs/RFC.md) | Como pretendemos resolver e o que ainda está em aberto |
| 3 | [docs/adrs/](docs/adrs/README.md) | Por que cada decisão foi tomada (7 ADRs) |
| 4 | [docs/FDD.md](docs/FDD.md) | Como construir, em detalhe |
| 5 | [docs/TRACKER.md](docs/TRACKER.md) | De onde veio cada item |

Com pouco tempo, comece pelo resumo executivo do RFC e pelas questões em aberto dele. Para implementar, vá direto ao FDD.

A entrega é só documental: `src/`, `prisma/`, `tests/`, as configurações e a transcrição estão como no repositório base.
