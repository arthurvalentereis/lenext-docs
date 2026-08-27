---
title: API Email Index
tags: [index, api, email]
aliases: [API Email Index]
last_reviewed: 2026-08-16
---

# API Email — catálogo de endpoints

Contratos da [API Email](../../../services/api-email/API Email.md). Base: `/api/v1`,
autenticação por `X-Api-Key` (exceto o webhook de inbound, autenticado por HMAC).

| Recurso | Doc | Fase |
|---------|-----|------|
| Domínios de envio | [Domínios](Domínios.md) | 1 |
| Envio de mensagens | [Envio de Mensagens](Envio de Mensagens.md) | 2 |
| Recebimento de mensagens | [Recebimento de Mensagens](Recebimento de Mensagens.md) | 3 |

## Provider

Todo endpoint é servido pela abstração `IEmailProvider`. Contrato do provider da fase 1 em
[Integração Mailgun](../../../services/api-email/Integração Mailgun.md).

## Relacionado

- [API Index](../API Index.md)
- [[API Email]]
