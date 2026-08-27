---
title: Export Report Worker
type: worker
status: active
repo: letmesee-export-report-analysis-request-worker
tags: [service]
last_reviewed: 2026-08-11
---

# letmesee-export-report-analysis-request-worker

## Objetivo

Consome `analysis_request.processed` — gera relatório de análise e envia e-mail.

Publicado por [[Letmesee]] `MessageBus` (TTL 5min) e pelo [Export Report Job](Export%20Report%20Job.md) (direto).

## Repositório

`c:\Git\Lenext\03-workers\letmesee-export-report-analysis-request-worker`

## Fila

[analysis_request.processed](../../docs/events/analysis_request-processed.md)

## Idempotência

O relatório agendado é **at most once**. Antes de enviar, o worker assume o par
(funcionário, período) via `begin-analysis-request-report-send` na API [[Letmesee]] e descarta a
mensagem se outro consumidor já assumiu. Mensagem cujo período encerrou há mais de
`ReportSettings:MaxReportAgeHours` (padrão 48h) é descartada sem envio.

Detalhes e histórico do incidente que motivou o desenho:
[ADR-005](../../docs/adr/ADR-005-idempotencia-relatorio-agendado.md).

## Relacionado

- [[Análise de Crédito]]
- [ADR-005](../../docs/adr/ADR-005-idempotencia-relatorio-agendado.md) — Idempotência do relatório agendado
