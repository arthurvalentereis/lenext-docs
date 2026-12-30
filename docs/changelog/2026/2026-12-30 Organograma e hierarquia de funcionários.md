---
title: "Organograma e hierarquia de funcionários"
implemented_at: 2026-12-30
change_type: novidade
audience: cliente
services: [lms-web-lovable, letmesee]
card: "AB#442"
pr: "https://github.com/arthurvalentereis/lms-web-lovable/pull/282"
tags: [changelog]
last_reviewed: 2026-12-30
---

# Organograma e hierarquia de funcionários

**Implementado em:** 30/12/2026

## Resumo

Agora dá para definir o responsável e os liderados de cada funcionário e ver o organograma da empresa.

## O que mudou

- O cadastro e a edição de funcionário têm os campos **Responsável** e **Liderados**.
- A aba **Organograma** mostra a árvore da empresa. Quem não tem vínculo aparece em "Sem responsável".
- O sistema impede vínculos em círculo e registra a troca de responsável no histórico do funcionário.

## Como usar

Em Minha Organização > Funcionários e beneficiários, edite um funcionário ou abra a aba Organograma.

## Relacionado

- [[CHANGELOG|Changelog]]
- Regras: [[identity-and-access|Identity and Access]]
- Tela: [[LMS Web]]
