---
title: "Envio de notificação em massa por contrato"
implemented_at: 2026-12-30
change_type: novidade
audience: cliente
services: [lms-web-lovable]
card: "AB#450"
pr: "https://github.com/arthurvalentereis/lms-web-lovable/pull/291"
tags: [changelog]
last_reviewed: 2026-12-30
---

# Envio de notificação em massa por contrato

**Implementado em:** 30/12/2026

## Resumo

Agora dá para marcar vários contratos na Gestão de inadimplentes e enviar a notificação de cobrança de todos de uma vez.

## O que mudou

- A visão por contrato tem caixa de seleção em cada linha e no cabeçalho, que marca todas as páginas do resultado.
- A barra mostra quantos contratos e títulos foram marcados e tem a ação **Enviar notificação**.
- Só entram os títulos dos contratos marcados que passam nos filtros da tela.
- Acima de 500 títulos, a tela mostra os totais e pede confirmação antes de continuar.
- Contratos do mesmo cliente e credor vão juntos em um só e-mail.

## Como usar

Em Inadimplência > Gestão de inadimplentes, na aba Inadimplentes, escolha a visão por contrato, marque os contratos e clique em Enviar notificação.

## Relacionado

- [[CHANGELOG|Changelog]]
- Regras e tela: [[LMS Web]]
