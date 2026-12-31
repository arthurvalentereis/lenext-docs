---
title: "Ações em massa na janela da fila de cobrança"
implemented_at: 2026-12-31
change_type: novidade
audience: cliente
services: [lms-web-lovable]
card: "AB#452"
pr: "https://github.com/arthurvalentereis/lms-web-lovable/pull/296"
tags: [changelog]
last_reviewed: 2026-12-31
---

# Ações em massa na janela da fila de cobrança

**Implementado em:** 31/12/2026

## Resumo

Ao abrir uma fila de cobrança, agora dá para marcar várias linhas e agir sobre todas de uma vez, sem sair da janela.

## O que mudou

- Em clientes, é possível alterar dados, enviar notificação e higienizar dados.
- Em títulos, é possível alterar dados, enviar notificação, confirmar pagamento e excluir.
- Em contratos, é possível enviar notificação dos títulos daquela fila.
- A janela continua aberta depois da ação e mostra os valores atualizados.
- Ao alterar um cliente, a tela avisa que a mudança vale para todas as filas. Ao notificar, avisa se há títulos de fora daquela fila.

## Como usar

Em Gestão de inadimplentes, na Visão geral, abra uma fila, marque as linhas e escolha a ação na barra que aparece embaixo.

## Relacionado

- [[CHANGELOG|Changelog]]
- Tela: [[LMS Web]]
- [[2026-12-30 Alteração em massa de clientes e títulos|Alteração em massa de clientes e títulos]]
