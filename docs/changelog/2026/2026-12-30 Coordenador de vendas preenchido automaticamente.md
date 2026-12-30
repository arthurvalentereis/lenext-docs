---
title: "Coordenador de vendas preenchido automaticamente"
implemented_at: 2026-12-30
change_type: melhoria
audience: cliente
services: [lms-web-lovable]
card: "AB#442"
pr: "https://github.com/arthurvalentereis/lms-web-lovable/pull/285"
tags: [changelog]
last_reviewed: 2026-12-30
---

# Coordenador de vendas preenchido automaticamente

**Implementado em:** 30/12/2026

## Resumo

No pedido de crédito, o coordenador de vendas é preenchido com o responsável do vendedor.

## O que mudou

- O preenchimento acontece ao escolher ou trocar o vendedor, e ao abrir um pedido com vendedor e sem coordenador.
- O campo continua editável, e o valor só é gravado quando a pessoa salva.
- Se o novo vendedor não tem responsável, o coordenador escolhido à mão é mantido.

## Como usar

Defina o responsável do vendedor no cadastro de funcionários e escolha o vendedor no pedido de crédito.

## Relacionado

- [[CHANGELOG|Changelog]]
- Tela: [[LMS Web]]
- Depende de: [[2026-12-30 Organograma e hierarquia de funcionários]]
