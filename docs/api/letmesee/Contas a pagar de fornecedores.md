---
title: "API — Letmesee / Contas a pagar de fornecedores"
service: letmesee
method: GET
path: /api/supplierPayables
version: v1
tags: [api, supplier]
last_reviewed: 2026-12-30
---

# API: Contas a pagar de fornecedores

Consultas da tela Fornecedores do [[LMS Web]]. Regras em [[supplier|Supplier]].

## Autenticação

- Tipo: JWT Bearer
- A empresa (`companyId`) precisa pertencer ao grupo do usuário. Se não pertencer, a resposta é `404`.

## Endpoints

| Método | Caminho | Descrição |
|--------|---------|-----------|
| GET | `/api/supplierPayables/overview` | Totais, prazos, saída de caixa, a vencer por semana (12 semanas a partir de amanhã), contas que pedem ação e gastos |
| GET | `/api/supplierPayables/suppliers` | Fornecedores PF e PJ, com saldos e contagem por filtro |
| GET | `/api/supplierPayables/suppliers/excel` | Mesma lista em Excel, com os filtros aplicados |
| GET | `/api/supplierPayables/titles` | Títulos em aberto ou pagos, com o total do filtro |
| GET | `/api/supplierPayables/titles/excel` | Mesma lista em Excel, com os filtros aplicados |

### Query parameters

| Parâmetro | Onde | Default | Descrição |
|-----------|------|---------|-----------|
| companyId | todos | obrigatório | Empresa selecionada |
| search | listas | omitido | Nome, documento, código ou categoria; nos títulos, também o número |
| page, pageSize | listas | 1, 10 | Até 100 por página |
| filter | suppliers | `all` | `pj`, `pf`, `overdue`, `inactive-open`, `no-document` |
| sort, descending | listas | ordem da lista, `false` | Nome da coluna na resposta, como `openAmount`, e o sentido. Vale também no Excel |
| paid | titles | `false` | `true` para os pagos |
| filter | titles em aberto | `all` | `overdue`, `today`, `next7`, `duplicate` |
| from, to | titles pagos | mês atual | Período do pagamento |

### Erros

| Status | Quando |
|--------|--------|
| 400 | Parâmetro inválido ou sem `companyId` |
| 401 | Sem login |
| 404 | Empresa de outro grupo ou inexistente |

## Dependências

- Banco: `supplier`; data da última sincronização em `identity_user_erp_provider`

## Swagger

Swagger de desenvolvimento do Leader.Web.

## Relacionado

- [Letmesee API Index](<Letmesee API Index.md>)
- [[Nomus ERP Synchronizer Job]]
