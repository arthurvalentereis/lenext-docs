---
title: "Variáveis no assunto do e-mail de cobrança"
implemented_at: 2026-12-30
change_type: novidade
audience: cliente
services: [lms-web-lovable, letmesee]
card: "AB#449"
pr: "https://github.com/arthurvalentereis/lms-web-lovable/pull/283"
tags: [changelog]
last_reviewed: 2026-12-30
---

# Variáveis no assunto do e-mail de cobrança

**Implementado em:** 30/12/2026

## Resumo

Agora o assunto do e-mail de cobrança pode levar dados do cliente e do título, como o número do contrato.

## O que mudou

- O modelo de e-mail tem um campo **Assunto** separado do nome. Se ficar vazio, o assunto continua sendo o nome do modelo.
- Digitar "/" no assunto ou na mensagem abre a lista de variáveis. Também dá para clicar nelas ou arrastá-las.
- **Visualizar prévia** mostra o e-mail com dados de exemplo enquanto você edita.
- A nova variável de número do contrato mostra o contrato de locação ligado ao título.
- O contrato pode ser escolhido ao adicionar ou editar um título, e a locação mostra os títulos vinculados a ela.

## Como usar

Em Configurações de Notificações > Modelo Email, crie ou edite um modelo e digite "/" no campo Assunto.

## Relacionado

- [[CHANGELOG|Changelog]]
- Regras e variáveis: [[Modelo de E-mail]]
- Tela: [[LMS Web]]
