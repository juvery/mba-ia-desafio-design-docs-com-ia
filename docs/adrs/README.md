# Architectural Decision Records

Decisões de arquitetura do Sistema de Webhooks de Notificação de Pedidos. Cada decisão fica em um arquivo próprio, no formato `ADR-NNN-titulo-em-kebab-case.md`.

| ADR | Decisão | Status |
|---|---|---|
| [ADR-001](ADR-001-outbox-no-mysql.md) | Outbox no MySQL, gravada na transação do pedido | Aceito |
| [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md) | Worker único em processo separado, com polling de 2 segundos | Aceito |
| [ADR-003](ADR-003-retry-com-backoff-e-dlq.md) | Retry com backoff e DLQ em tabela separada | Aceito |
| [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md) | Assinatura HMAC-SHA256 com secret por endpoint | Aceito |
| [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) | Entrega at-least-once com `X-Event-Id` | Aceito |
| [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões existentes do projeto | Aceito |
| [ADR-007](ADR-007-filtro-e-payload-resolvidos-na-insercao.md) | Filtro de status e payload resolvidos na inserção | Aceito |

## Como ler as fontes

- `[hh:mm] Nome` aponta para a fala em [TRANSCRICAO.md](../../TRANSCRICAO.md). A transcrição informa apenas "quinta-feira", então cada ADR traz a data do registro, e não a da reunião.
- Caminhos como `src/server.ts` apontam para arquivos do repositório. Os marcados com "(a criar)" ainda não existem.
- A seção "Pontos levantados na escrita" reúne o que a reunião não tratou. São propostas ou dúvidas, não decisões.
