---
title: "Alteração em massa de clientes e títulos"
implemented_at: 2026-12-30
change_type: novidade
audience: cliente
services: [letmesee, lms-web-lovable]
card: "AB#451"
pr: "https://github.com/arthurvalentereis/lms-web-lovable/pull/294"
tags: [changelog]
last_reviewed: 2026-12-30
---

# Alteração em massa de clientes e títulos

**Implementado em:** 30/12/2026

## Resumo

Agora dá para marcar vários clientes ou títulos e mudar vários dados de uma vez, em uma só janela. As ações em massa também chegaram aos títulos dentro da ficha do cliente.

## O que mudou

- O botão **Alterar dados** reúne o que antes ficava em botões separados. Você preenche só o que quer mudar e confere o resumo antes de confirmar.
- Em clientes, é possível mudar situação, tipo, responsável comercial, analista de cobrança e limite de crédito.
- Em títulos, é possível mudar situação, natureza e fila de cobrança.
- A ficha do cliente, na parte de títulos, tem as mesmas ações das listas: alterar dados, enviar notificação, confirmar pagamento e excluir.
- As listas de clientes têm **Enviar notificação**, que leva todos os títulos em aberto dos clientes marcados.
- Pessoas jurídicas e físicas podem ser marcadas juntas.
- A janela avisa quais títulos não podem ir para a fila escolhida, como os já pagos.

## Como usar

Em Clientes & Recebíveis ou em Gestão de inadimplentes, marque as linhas e clique em Alterar dados. Na ficha do cliente, abra Títulos e faça o mesmo.

## Relacionado

- [[CHANGELOG|Changelog]]
- Regras e tela: [[LMS Web]]
- Rotas: [[Alteração em massa]]
