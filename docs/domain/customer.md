---
title: Customer
context: customer
database: customer
tags: [domain, bounded-context]
last_reviewed: 2026-12-30
---

# Bounded Context: Customer

## Responsabilidade

Cadastro de clientes, faturas, DRE, balanço patrimonial.

## Agregados

| Agregado | Raiz |
|----------|------|
| Customer | Customer |
| CustomerInvoice | Invoice |
| BalanceSheet | BalanceSheet |

## Saúde financeira

Calculada no [[Letmesee]] (`CustomerFinancialHealthCalculator`) com os títulos ativos do
cliente. Contrato: [[Saúde financeira do cliente]].

| Conceito | Regra |
|----------|-------|
| Saldo em aberto | Valor − valor pago, por título não quitado, nunca negativo. Também é o que consome o limite de crédito |
| Vencido | Vencimento antes de hoje (Brasília). Vence hoje ainda é a vencer |
| Prazo médio de venda | Vencimento − emissão |
| Prazo médio de recebimento | Pagamento − emissão, só títulos pagos |
| Atraso médio | Pagamento − vencimento, só títulos pagos; adiantado conta zero |
| Médias de prazo | Ponderadas pelo valor do título, com todo o histórico |
| Compra | A nota: soma das parcelas de mesmo credor, prefixo, número e emissão |
| Faturado no ano | Valor pela data de emissão |
| Recebido no ano | Valor pago pela data de pagamento, só títulos quitados |
| Recebido sem data | Baixa parcial ou título quitado sem data de pagamento: mostrado à parte |
| Média anual | Ano atual + 2 anteriores, dividido por 3 |
| À vista | Vencimento igual à emissão e pago sem atraso; pago depois, entra na faixa do atraso |

Título sem uma data sai só dos cálculos que dependem dela.

## DbContext

- `CustomerDbContext` — database `customer`

## Serviços

- [[Letmesee]] — CustomerController, CustomerInvoiceController
- [[TaskManager]] — CustomerService (SMS, pagamentos)

## Relacionado

- [[ERP Billing]]
- [[Banking]]
