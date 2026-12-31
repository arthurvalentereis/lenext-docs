---
title: Nomus ERP Synchronizer Job
type: job
status: active
repo: lms-nomus-erp-synchronizer-job
tags: [service, job]
last_reviewed: 2026-12-30
---

# Job: Nomus ERP Synchronizer

## Objetivo

Trazer do ERP Nomus para o [[Letmesee]] clientes, fornecedores, contas a receber e contas a pagar.

## Stack

| Camada | Tecnologia |
|--------|------------|
| Runtime | .NET 8 |
| Scheduling | Hangfire |
| Deploy | Windows Service |

## Fluxo

```mermaid
flowchart LR
    Hangfire --> Job[Nomus ERP Synchronizer]
    Nomus[Nomus ERP] -->|pessoas, contas e baixas| Job
    Job -->|lotes| API[Letmesee]
    API --> DB[(supplier / customer)]
```

## O que é enviado

- Contas em aberto e pagas, com o id do Nomus e o valor pago.
- Como fornecedor, só pessoas das categorias configuradas. Se o Nomus não informar as categorias, a pessoa é enviada.
- Pessoa inativa também é enviada, para atualizar o cadastro que já existe.

## Configuração

| Variável | Uso | Padrão |
|----------|-----|--------|
| `Nomus__CategoriasFornecedor` | Categorias que entram como fornecedor, separadas por vírgula | `fornecedor` |

## Idempotência

A API reconhece o título pelo id do Nomus. Repetir a carga atualiza os mesmos registros.

## Observabilidade

Ao terminar as contas a pagar sem erro, o job registra a data no Letmesee, e a tela Fornecedores mostra essa data. Se a sincronização falhar, a data não muda.

## Deploy

Publique a API do Letmesee antes do job. Uma API que não conhece o id do ERP pode duplicar títulos.

## Relacionado

- [[Letmesee]]
- [[supplier|Supplier]]
- [Documentação da API do Nomus](https://documenter.getpostman.com/view/22813773/2s93JutNgM)
