---
title: Defaulting Collections
context: defaulting-collections
database: defaulting_customer
tags: [domain, bounded-context]
last_reviewed: 2026-12-30
---

# Bounded Context: Defaulting Collections

## Responsabilidade

Inadimplência, agências de cobrança, fila de cobrança automática.

## Agregados

| Agregado | Raiz |
|----------|------|
| DefaultingCustomer | DefaultingCustomer |
| BillingQueue | BillingQueueItem |

## Entrada na fila de cobrança

| Regra | Efeito |
|-------|--------|
| Título colocado em uma fila de inadimplência | Vai para a gestão de inadimplentes e, se houver, para a assessoria conectada |
| Título pago | Não entra em fila |
| Fila preventiva | Só aceita título que ainda não venceu |

Contrato: [[Alteração em massa]].

## DbContext

- `DefaultingCustomerDbContext` — database `defaulting_customer`
- `IdentityDebtCollectionAgencyDbContext`

## Serviços

- [[Letmesee]] — DefaultingCustomerController, BillingQueue
- [[letmesee-automatic-billing-queue-worker]]

## Relacionado

- [[Customer]]
- Eventos: `sms_sender`, `email_sender`
