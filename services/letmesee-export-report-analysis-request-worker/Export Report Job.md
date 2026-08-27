---
title: Export Report Job
type: job
status: active
repo: letmesee-export-report-analysis-request-worker
tags: [service, rabbitmq, producer]
last_reviewed: 2026-08-11
---

# export-report-job

## Objetivo

Job agendado (Windows Service) que publica mensagens na fila `analysis_request.processed` para processamento pelo [Export Report Worker](Export%20Report%20Worker.md).

## Repositório

`c:\Git\Lenext\03-workers\letmesee-export-report-analysis-request-worker\export-report-job`

## Mensageria

| Papel | Fila | Componente |
|-------|------|------------|
| **Producer** | `analysis_request.processed` | `AnalysisRequestPublisher` |

> Publicação **direta** na fila (sem passar pelo TTL do `MessageBus` em [[Letmesee]]). Ver [[Mapa Lenext]].

## Reserva antes de publicar

O job roda a cada 15 minutos, mas **não republica** um relatório já despachado. Antes de publicar
ele reserva o par (funcionário, período) via `claim-analysis-request-report-dispatch` na API
[[Letmesee]] e monta a mensagem apenas com os funcionários efetivamente reservados. Se a
publicação falhar, a reserva é liberada para nova tentativa no ciclo seguinte.

Sem essa reserva o job enfileirava uma mensagem idêntica a cada ciclo enquanto o worker não
concluísse o envio — a causa do incidente descrito na
[ADR-005](../../docs/adr/ADR-005-idempotencia-relatorio-agendado.md).

## Relacionado

- [Export Report Worker](Export%20Report%20Worker.md)
- [analysis_request.processed](../../docs/events/analysis_request-processed.md)
- [[Análise de Crédito]]
- [ADR-005](../../docs/adr/ADR-005-idempotencia-relatorio-agendado.md) — Idempotência do relatório agendado
