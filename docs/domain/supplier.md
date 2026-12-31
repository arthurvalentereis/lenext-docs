---
title: Supplier
context: supplier
database: supplier
tags: [domain, bounded-context]
last_reviewed: 2026-12-30
---

# Bounded Context: Supplier

## Responsabilidade

Fornecedores, patrocinadores, contas a pagar e faturas associadas.

## Origem dos dados

Fornecedores e títulos podem ser cadastrados na tela ou vir do ERP pelo [[Nomus ERP Synchronizer Job]]. O título guarda o id do ERP: uma nova carga atualiza o mesmo título, sem criar outro.

| Situação | Regra |
|----------|-------|
| Dado diferente no ERP e no Letmesee | Vale o do ERP. Campo vazio no ERP não apaga o que existe |
| Limite de crédito e categoria | A carga não altera |
| Fornecedor sem documento | É cadastrado, e a tela mostra "Sem documento". Quando o CNPJ chega, o mesmo cadastro é completado e mantém os títulos |
| Fornecedor inativo no ERP | Fica inativo com o histórico. Se ainda não existe, só é cadastrado quando tem conta a pagar |
| Título marcado como pago no Letmesee | Continua pago, mesmo que o ERP ainda o mostre em aberto |
| Título que não pode ser importado | Volta na resposta da carga com o motivo |

Cadastros antigos com o mesmo documento não são unificados.

## Contas a pagar

- **Em aberto:** soma todos os títulos não pagos, sem limite de mês.
- **Vencido:** vencimento antes de hoje. **Próximos 7 dias:** de amanhã ao sétimo dia; não inclui hoje.
- **Pago:** usa o valor pago. Sem ele, o valor do título. A data é a do pagamento.
- **Possível duplicado:** mesmo fornecedor, valor e vencimento. O sistema só avisa.
- As datas são comparadas sem horário, no fuso de Brasília.
- Para fornecedor, a tela usa "Em dia" e "Com conta vencida". Quem deve é a empresa.

## DbContext

- `SupplierDbContext` — database `supplier`
- `SponsorDbContext` — database `sponsor`

## Serviços

- [[Letmesee]] — SupplierController, SupplierInvoiceController, SupplierPayablesController, SponsorController

## Relacionado

- [Contas a pagar — API](<../api/letmesee/Contas a pagar de fornecedores.md>)
- [[Nomus ERP Synchronizer Job]]
- [[Vendor Portal]]
