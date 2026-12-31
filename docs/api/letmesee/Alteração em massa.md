---
title: "API — Letmesee / Alteração em massa de clientes e títulos"
service: letmesee
method: PUT
path: /api/customer/update-customers-bulk
version: v1
tags: [api, cliente, titulos, cobranca]
last_reviewed: 2026-12-30
---

# API: Alteração em massa de clientes e títulos

Rotas do [[Letmesee]] usadas pela janela **Alterar dados** e pelo **Enviar notificação** por cliente do
[[LMS Web]].

## Endpoints

| Método | Caminho | Descrição |
|--------|---------|-----------|
| PUT | `/api/customer/update-customers-bulk` | Altera dados de vários clientes, PF e PJ juntos |
| PUT | `/api/customerInvoice/update-invoices-bulk` | Altera situação, natureza e/ou fila de vários títulos |
| POST | `/api/customerInvoice/open-invoices-by-customers` | Lista os títulos em aberto de vários clientes |

A rota antiga `/api/customerInvoice/send-invoice-to-defaulting-customer` continua valendo e faz o mesmo que
`update-invoices-bulk`.

## Autenticação

- Tipo: JWT Bearer (cookie da sessão Leader)
- Clientes, títulos e valores escolhidos precisam ser do `UserGroupId` autenticado.

## Regras comuns às duas alterações

- Só muda o campo que vier preenchido. Campo ausente ou nulo mantém o valor atual.
- Para deixar um campo vazio, envie o `clear…` dele como `true`. Valor e `clear…` do mesmo campo juntos: 400.
- Tudo é conferido antes de gravar. Se um item for inválido, nada é gravado.

## Clientes

| Campo | Limpar | Descrição |
|-------|--------|-----------|
| `personIds`, `enterpriseIds` | | Ids de PF e PJ; ao menos um |
| `customerStatusId` | `clearCustomerStatus` | Situação do cliente |
| `defaultingCustomerStatusId` | `clearDefaultingCustomerStatus` | Situação de cobrança |
| `customerTypeId` | `clearCustomerType` | Tipo de cliente |
| `accountManagerId` | `clearAccountManager` | Responsável comercial (funcionário) |
| `billingOfficerId` | `clearBillingOfficer` | Analista de cobrança (funcionário) |
| `creditLimit` | `clearCreditLimit` | Limite de crédito, zero ou mais; cada mudança entra no histórico de limite |

Resposta 200: `{ "persons": 1, "enterprises": 2 }`, a quantidade alterada de cada tipo.

## Títulos

| Campo | Limpar | Descrição |
|-------|--------|-----------|
| `invoiceIds` | | Ids dos títulos; ao menos um |
| `invoiceStatusId` | `clearInvoiceStatus` | Situação do título |
| `invoiceNatureId` | `clearInvoiceNature` | Natureza do título |
| `billingQueueId` | | Fila de cobrança; não pode ser limpa por aqui |

- Com fila, os títulos vão para a gestão de inadimplentes. Se a fila tiver assessoria conectada, também são
  enviados a ela.
- Título pago não aceita fila. Situação e natureza podem mudar em título pago.
- Fila preventiva só aceita título que ainda não venceu.

Resposta 200: os títulos alterados.

## Títulos em aberto por clientes

Corpo: `companyId`, `personIds` e `enterpriseIds`. Devolve os títulos não pagos dos clientes, só das empresas
que o usuário enxerga. Cliente sem título em aberto não gera erro: apenas não aparece na lista.

## Erros

| Status | Quando |
|--------|--------|
| 400 | Nenhum item, nenhum dado para alterar, valor de outro grupo ou inativo, ou item não encontrado |
| 401 | Sem autenticação |

## Relacionado

- [Letmesee API Index](Letmesee%20API%20Index.md)
- [[customer|Bounded Context: Customer]]
- [[defaulting-collections|Defaulting Collections]]
- [[LMS Web]]
