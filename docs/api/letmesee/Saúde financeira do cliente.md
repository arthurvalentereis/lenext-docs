---
title: "API — Letmesee / Saúde financeira do cliente"
service: letmesee
method: GET
path: /api/CreditEngine/analysis-requests/{analysisRequestId}/customer-financial-health
version: v1
tags: [api, credito, cliente, titulos]
last_reviewed: 2026-12-30
---

# API: Saúde financeira do cliente

Resume os títulos do cliente de um pedido de crédito: prazos, atraso, compras, saldo em
aberto e destaques. É usada pela seção **Cliente** do pedido no [[LMS Web]]. O cálculo é
feito no [[Letmesee]]; o front só exibe. As regras estão em
[[customer|Bounded Context: Customer]], seção "Saúde financeira".

É separada de `GET …/customer-information` (cadastro, limite e histórico) para que uma
falha aqui não derrube o restante da seção.

## Autenticação

- Tipo: JWT Bearer (cookie da sessão Leader)
- O pedido precisa ser do `UserGroupId` autenticado e de uma empresa visível para ele.
  Sem `UniqueVisibility`, só a empresa de `companyId` conta; com ela, as empresas do grupo.
- Os títulos seguem a mesma regra: grupo do usuário e CNPJ credor das empresas visíveis.

## Request

| Parâmetro | Em | Tipo | Descrição |
|-----------|----|------|-----------|
| analysisRequestId | path | long | Pedido de crédito |
| companyId | query | long | Empresa em uso |

## Response 200

Indicador sem dado vem `null`, nunca zero. Cliente sem título: `invoiceCount` igual a 0.

| Campo | Descrição |
|-------|-----------|
| `referenceDate` | "Hoje" usado no cálculo, no fuso de Brasília |
| `invoiceCount` | Títulos ativos considerados |
| `openAmount`, `openWithoutDueDateAmount` | Saldo em aberto e a parte sem vencimento |
| `overdueAmount`, `overdueCount`, `oldestOverdueDays` | Vencido hoje |
| `averageSaleTermDays`, `averageReceiptTermDays`, `averageDelayDays` | Médias em dias |
| `lastPurchase`, `largestPurchase` | `issueDate` e `amount` |
| `averageStartYear`, `averageYearlyBilled`, `averageYearlyReceived` | Médias de 3 anos |
| `aging[]` | `upToDays` (30 a 180; `null` = mais de 180), `overdue`, `amount`, `count` |
| `dueBeforeMonthsAmount`, `dueMonths[]`, `dueAfterMonthsAmount` | Vencimentos: mês atual e 5 seguintes |
| `years[]`, `receivedWithoutDateAmount` | Faturado e recebido nos últimos 10 anos |
| `paymentBehavior[]` | `range`, `amount`, `count`, `percentage` do valor pago |
| `highlights[]` | Até 4, alertas primeiro: `code`, `isAlert`, `value` |

`range`: `cash`, `onTime`, `upTo10`, `upTo30`, `upTo60`, `upTo90`, `over90`.

| `highlights[].code` | `value` |
|---------------------|---------|
| `requestAboveHistory` | Quantas vezes o pedido é a maior compra |
| `overdueInvoices` | % do saldo em aberto que está vencido |
| `paymentBehavior` | % do valor pago à vista ou em dia; alerta abaixo de 70% |
| `billingVariation` | Variação % do faturamento contra o mesmo período do ano anterior |

Pedido inexistente ou fora da visibilidade: erro "Pedido de análise não encontrado."

## Relacionado

- [[Letmesee API Index]]
- [[Análise de Crédito]]
