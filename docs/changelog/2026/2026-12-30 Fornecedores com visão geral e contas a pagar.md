---
title: "Fornecedores com visão geral e contas a pagar"
implemented_at: 2026-12-30
change_type: melhoria
audience: cliente
services: [letmesee, lms-web-lovable, lms-nomus-erp-synchronizer-job]
card: "AB#441"
pr: "https://github.com/lenext/leader/pull/309"
tags: [changelog]
last_reviewed: 2026-12-30
---

# Fornecedores com visão geral e contas a pagar

**Implementado em:** 30/12/2026

## Resumo

A tela Fornecedores agora mostra o que está vencido, o que vence nos próximos dias e para quem a empresa mais paga.

## O que mudou

- A tela tem três abas: Visão geral, Fornecedores e Contas a pagar.
- A Visão geral destaca as contas vencidas, as que vencem hoje e os possíveis títulos duplicados, além dos gastos por fornecedor, mês e categoria.
- Pessoa física e jurídica ficam na mesma lista, com filtros e busca.
- Contas a pagar reúne os títulos em aberto e pagos de todos os fornecedores, com exportação para Excel.
- Para quem usa o Nomus, contas em aberto e mudanças de vencimento, valor e cadastro passam a chegar. A tela mostra a data da última sincronização.

## Como usar

No menu, abra Fornecedores.

## Relacionado

- [[CHANGELOG|Changelog]]
- Regras: [[supplier|Supplier]]
- Tela: [[LMS Web]]
- PRs: [tela](https://github.com/arthurvalentereis/lms-web-lovable/pull/293) e [sincronizador](https://github.com/arthurvalentereis/lms-nomus-erp-synchronizer-job/pull/3)
