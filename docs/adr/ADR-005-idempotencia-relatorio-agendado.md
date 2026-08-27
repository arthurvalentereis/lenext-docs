---
title: "ADR-005 — Idempotência do relatório agendado de pedidos de crédito"
status: accepted
date: 2026-08-11
deciders: [Arthur Reis]
tags: [adr, mensageria, idempotencia, relatorios]
last_reviewed: 2026-08-11
---

# ADR-005: Idempotência do relatório agendado de pedidos de crédito

## Status

`accepted`

## Contexto

O relatório agendado de pedidos de crédito é produzido pelo [[Export Report Job]] e consumido
pelo [[Export Report Worker]] através da fila `analysis_request.processed` no [[RabbitMQ]].

Em produção, funcionários receberam o mesmo relatório semanal várias vezes. A investigação
mostrou três envios do período de 06/07 a 12/07 gravados em 03/08 às 14:16:40, 14:16:40 e
14:16:42 — ou seja, mensagens publicadas em julho ficaram semanas na fila e foram drenadas de
uma vez quando o worker voltou a consumir.

A cadeia de causas era:

1. O job publicava a cada 15 minutos enquanto o funcionário permanecesse "pendente". O critério
   de pendência era a **ausência de registro de envio**, que só era criado pelo worker ao final
   do processamento. Com o worker parado, cada funcionário acumulava dezenas de mensagens
   idênticas por dia.
2. O worker consumia **sem `BasicQos`**, então ao reiniciar recebia todo o backlog de uma vez e
   o processava concorrentemente.
3. O worker **não verificava** se o relatório já havia sido enviado antes de enviar. A
   deduplicação existia apenas no momento da publicação.
4. A lista de `BasicDeliverEventArgs` do fluxo de tempo real nunca era esvaziada, provocando
   `PRECONDITION_FAILED` ao reconfirmar delivery tags, fechamento do canal e reentrega das
   mensagens em processamento.
5. A comparação de período usava igualdade exata de `DateTime` convertido para UTC, sensível ao
   fuso do servidor e à precisão de ticks perdida na serialização.

A deduplicação apoiava-se em `employee_activity`, uma tabela de auditoria cuja chave lógica
vivia dentro de um campo JSON — sem índice, sem constraint e com verificação N+1.

## Decisão

Separar **despacho** de **envio** em uma tabela de controle dedicada, `employee_report_dispatch`,
com índice único em `(employee_id, report_period, period_start)`, e adotar semântica
**at most once** para o relatório agendado.

A linha percorre a máquina de estados `Dispatched` → `Sending` → `Sent` | `Failed`, com três
barreiras:

1. **Reserva na publicação** — o job chama `claim-analysis-request-report-dispatch` e publica
   apenas os funcionários efetivamente reservados. A violação do índice único é o mecanismo de
   exclusão mútua. Falha de publicação libera a reserva via
   `release-analysis-request-report-dispatch`.
2. **Guarda de obsolescência** — o worker descarta mensagem cujo `PeriodEnd` seja mais antigo que
   `ReportSettings:MaxReportAgeHours` (padrão 48h).
3. **Reserva no consumo** — o worker chama `begin-analysis-request-report-send`, transição
   atômica `Dispatched`/`Failed` → `Sending`. Se outro consumidor já assumiu, a mensagem é
   descartada sem envio.

`employee_activity` permanece como auditoria exibida no modal do funcionário e deixa de ser
usada como controle de duplicidade.

Limites de período passam a ser tratados como **datas de calendário**: gravados sem conversão de
fuso e truncados ao segundo por `EmployeeReportPeriodHelper.NormalizeBoundary`.

## Consequências

### Positivas

- Duplicidade deixa de depender de código: o índice único no banco é a fonte de verdade, válida
  mesmo com múltiplas instâncias do job ou do worker.
- O backlog na fila deixa de crescer, porque a reserva fecha na publicação e não no envio.
- A verificação de pendência vira uma consulta indexada em vez de varredura com parse de JSON.
- Relatório atrasado não é mais entregue fora de contexto.
- A tabela de controle dá visibilidade operacional: linhas em `Sending` ou `Failed` são
  diagnóstico direto.

### Negativas

- Duas chamadas HTTP adicionais por ciclo (reserva na publicação e no consumo). Aceitável no
  volume atual, de dezenas de despachos por dia.
- Um worker que morra durante o envio deixa a linha em `Sending` e o relatório daquele período
  não é reenviado automaticamente — exige intervenção manual.
- Nova tabela e nova migration para operar.

### Neutras

- O contrato da mensagem `AnalysisRequestReport` não muda; job e worker antigos continuam
  interoperando, apenas sem a proteção.

## Alternativas consideradas

| Alternativa | Prós | Contras |
|-------------|------|---------|
| Índice único sobre coluna computada em `employee_activity` | Sem tabela nova | Sobrecarrega tabela de auditoria com responsabilidade de controle; coluna computada sobre JSON é frágil |
| Apenas checagem no consumo, sem reserva na publicação | Menor mudança, sem migration | Não impede o crescimento do backlog: a fila continuaria recebendo dezenas de mensagens por funcionário por dia |
| TTL de mensagem na fila (`x-message-ttl`) | Simples, resolve obsolescência | Não resolve duplicidade dentro da janela do TTL; alterar argumentos exige recriar a fila |
| Deduplicação por `message_id` em cache distribuído | Desacoplado do banco | Nova dependência de infraestrutura; janela de expiração não cobre períodos mensais |

## Referências

- [[Export Report Worker]]
- [[Export Report Job]]
- [[RabbitMQ]]
- [[ADR-002]] — RabbitMQ direto vs MassTransit
- Migration `20260811233000_AddEmployeeReportDispatch` em `Letmesee/server/Leader.Infrasctruture/Migrations`
- Endpoints em `WorkerIntegrationController`: `claim-analysis-request-report-dispatch`,
  `release-analysis-request-report-dispatch`, `begin-analysis-request-report-send`
