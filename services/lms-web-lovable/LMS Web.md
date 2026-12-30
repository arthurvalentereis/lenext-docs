---
title: LMS Web
type: frontend
status: active
repo: lms-web-lovable
tags: [service]
last_reviewed: 2026-12-30
---

# lms-web-lovable

## Objetivo

SPA operacional principal do LMS para operadores — análise, CRM, cobrança, localização.

## Stack

| Camada | Tecnologia |
|--------|------------|
| UI | React 18, TypeScript, Vite 5 |
| Componentes | shadcn/ui, Radix, MUI, PrimeReact |
| Estado | Redux, TanStack Query |
| Real-time | SignalR |
| Deploy | Netlify |

## Repositório

`c:\Git\Lenext\04-web\lms-web-lovable`

## API

Proxy → `production.letmesee.com.br/api`

## Módulos

Análise de crédito, Localização, CRM, Cobrança, Configurações, **Inbox**

### Inbox

Rota `/Inbox`, role `Inbox`. Pastas Recebidos e Enviados via
[GET /api/UserCompany/{id}/email-messages/inbound|sent](../../docs/api/letmesee/Inbox.md).
Sem domínio conectado, atalho para `/emailDomainConfig`. WhatsApp permanece "Em breve".
Sem responder nesta fase. Leitura de enviados usa o corpo persistido na [[API Email]].
Imagens `cid:` (assinatura) viram `data:` no HTML do iframe; "Exibir imagens" só libera `http(s)` remoto.

Isolamento: [[ADR-006 Isolamento de mailbox por UserGroup]] (UserGroup + UserCompany).

### Análise de crédito: esteira do motor

O modal "Avaliação do motor de crédito" (PJ e PF) mostra o resultado em etapas, com pin por métrica. A tabela de métricas e as faixas ficam recolhidas em "Ver política completa".
Regra em `src/components/CreditAnalytics/CreditEngineExecutionSummary/metricPipeline.ts`; critérios de cor em [[Motor de Crédito]].

### Painel de cobrança: visão da situação

Na visão geral (`/defaultingManagment`), a engrenagem do card de situação escolhe o que os gráficos contam. A escolha fica no `localStorage`, por usuário e empresa, e usa os dados já carregados na página, sem consulta nova.

| Visão | Situação usada |
|-------|----------------|
| Cliente (padrão) | A do cliente |
| Título | A do próprio título |
| Contrato | A do título vencido há mais tempo que tenha situação; o contrato não tem situação própria |

Na visão por contrato, títulos sem contrato ficam fora da conta e o card mostra quantos são.
Regra em `src/pages/Defaulting/DefaultingManagment/components/OverviewSummaryPanel/situationRecords.ts`; domínio em [[defaulting-collections|Defaulting Collections]].

## Relacionado

- [[Letmesee]]
- [[Análise de Crédito]]
- [[API Email]]
