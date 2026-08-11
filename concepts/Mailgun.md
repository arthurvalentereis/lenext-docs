---
title: Mailgun
tags: [concept, integration, email]
last_reviewed: 2026-08-10
---

# Mailgun

Provedor de e-mail transacional (grupo Sinch). É o **primeiro provider** suportado pela
[[API Email]] da Plataforma — envio, recebimento e gestão de domínios de envio.

## Por que Mailgun primeiro

- API de domínios completa: cria o domínio e **devolve os registros DNS** que o cliente
  precisa publicar (SPF, DKIM, CNAME de tracking, MX), além de um endpoint de verificação.
- Recebimento nativo via **Routes** (inbound → HTTP POST na nossa API).
- Suporte a região EU, útil para clientes com exigência de residência de dados.

[[Resend]] entra na fase 2 atrás da mesma abstração de provider.

## Conceitos

| Conceito | O que é |
|----------|---------|
| Domain | Domínio de envio registrado na conta Mailgun (`mg.cliente.com.br`) |
| Sending DNS records | TXT SPF, TXT DKIM e CNAME de tracking — habilitam envio autenticado |
| Receiving DNS records | MX (`mxa/mxb.mailgun.org`) — habilitam recebimento |
| Route | Regra `expression → action` aplicada a cada e-mail recebido |
| Storage key | Chave para recuperar a mensagem armazenada pelo `store()` |
| Webhook signature | `timestamp` + `token` + HMAC-SHA256 — prova de autenticidade do POST |

## Contrato

Detalhamento completo dos endpoints em
[Integração Mailgun](../services/api-email/Integração Mailgun.md).

## Consumidores

| Serviço | Papel |
|---------|-------|
| [[API Email]] | Único ponto de acesso ao Mailgun na plataforma |

Nenhum outro serviço fala com o Mailgun diretamente — o acoplamento ao provider fica
isolado na camada de infraestrutura da [[API Email]].

## Relacionado

- [[Integrações Lenext]]
- [[API Email]]
