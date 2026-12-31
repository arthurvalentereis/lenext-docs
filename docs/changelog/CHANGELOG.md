---
title: Changelog
tags: [index, changelog]
aliases: [Changelog, Changelog Index]
last_reviewed: 2026-12-30
---

# Changelog

Índice das mudanças, da mais recente para a mais antiga. Cada linha é uma entrega; os detalhes ficam no documento dela.

- **Data:** dia em que a mudança foi implementada, ou seja, em que o PR do código foi aberto. Não é a data de publicação em produção.
- **Público:** `cliente` é o que o usuário do sistema percebe e pode virar comunicação; `interno` é só para o time.

- Plataforma Living Documentation inicial (`lenext-docs`)
- 19 serviços documentados em `services/`
- 14 bounded contexts em `docs/domain/`
- 10 filas RabbitMQ em `docs/events/`
- C4 Context, Containers, Components
- ADRs 000–004
- 13 templates, 6 regras Cursor
- 15+ conceitos em `concepts/`
- Regra de cor do resultado por métrica em `concepts/Motor de Crédito.md`
- Hierarquia de funcionários (responsável, liderados e organograma) em `docs/domain/identity-and-access.md` e `services/lms-web-lovable/LMS Web.md`
- Visão da situação por cliente, título ou contrato no painel de cobrança, em `services/lms-web-lovable/LMS Web.md`
- Envio de notificação em massa por contrato no painel de cobrança, em `services/lms-web-lovable/LMS Web.md`
Como registrar: [regra de changelog](../../.cursor/rules/changelog.mdc) e [modelo](../../templates/changelog-template.md).

## 2026

| Data | Mudança | Tipo | Público |
|------|---------|------|---------|
| 2026-12-30 | [Variáveis no assunto do e-mail de cobrança](2026/2026-12-30%20Vari%C3%A1veis%20no%20assunto%20do%20e-mail%20de%20cobran%C3%A7a.md) | novidade | cliente |
| 2026-12-30 | [Painel de cobrança por cliente, título ou contrato](2026/2026-12-30%20Painel%20de%20cobran%C3%A7a%20por%20cliente%2C%20t%C3%ADtulo%20ou%20contrato.md) | novidade | cliente |
| 2026-12-30 | [Coordenador de vendas preenchido automaticamente](2026/2026-12-30%20Coordenador%20de%20vendas%20preenchido%20automaticamente.md) | melhoria | cliente |
| 2026-12-30 | [Organograma e hierarquia de funcionários](2026/2026-12-30%20Organograma%20e%20hierarquia%20de%20funcion%C3%A1rios.md) | novidade | cliente |
| 2026-12-30 | [Saúde financeira do cliente no pedido de crédito](2026/2026-12-30%20Sa%C3%BAde%20financeira%20do%20cliente%20no%20pedido%20de%20cr%C3%A9dito.md) | novidade | cliente |
| 2026-12-29 | [Resultado do motor de crédito em etapas](2026/2026-12-29%20Resultado%20do%20motor%20de%20cr%C3%A9dito%20em%20etapas.md) | melhoria | cliente |
| 2026-06-28 | [Plataforma de documentação](2026/2026-06-28%20Plataforma%20de%20documenta%C3%A7%C3%A3o.md) | interno | interno |
