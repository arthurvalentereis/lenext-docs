---
title: "Painel de cobrança por cliente, título ou contrato"
implemented_at: 2026-12-30
change_type: novidade
audience: cliente
services: [lms-web-lovable]
card: ""
pr: "https://github.com/arthurvalentereis/lms-web-lovable/pull/290"
tags: [changelog]
last_reviewed: 2026-12-30
---

# Painel de cobrança por cliente, título ou contrato

**Implementado em:** 30/12/2026

## Resumo

No painel de cobrança, os gráficos de situação agora podem contar clientes, títulos ou contratos.

## O que mudou

- Uma engrenagem no card de situação escolhe a visão, e a escolha fica salva no navegador.
- A visão vale para os gráficos por situação e por analista.
- Por título, vale a situação do próprio título. Por contrato, vale a do título vencido há mais tempo que tenha situação.
- Títulos sem contrato ficam fora da visão por contrato, e o card mostra quantos são.

## Como usar

No Painel de Cobrança, aba Visão geral, clique na engrenagem do card de situação.

## Relacionado

- [[CHANGELOG|Changelog]]
- Tela e regra: [[LMS Web]]
