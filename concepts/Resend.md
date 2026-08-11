---
title: Resend
tags: [concept, integration, email]
last_reviewed: 2026-08-10
---

# Resend

Provedor de e-mail transacional. Já é usado no hub de e-mail marketing
(`lenext-marketing-docs`) e entra como **segundo provider** da [[API Email]], atrás da
mesma abstração `IEmailProvider` — fase 4 do roadmap.

## Situação atual

| Uso | Onde |
|-----|------|
| Campanhas de e-mail marketing | `lenext-marketing-docs` (broadcasts, audiência, templates) |
| Transacional da Plataforma | Ainda não — fase 4 da [[API Email]] |

## O que muda em relação ao [[Mailgun]]

- Cadastro de domínio também devolve os registros DNS a publicar, mas com **schema
  próprio** — a normalização para o nosso `DnsRecord` mora no `ResendProvider`.
- Recebimento de e-mail não tem equivalente direto a Routes do Mailgun; recebimento
  continua no Mailgun até haver uma alternativa.

Enquanto os dois providers coexistirem, o campo `provider` do domínio decide quem atende
cada requisição.

## Relacionado

- [[API Email]]
- [[Mailgun]]
- [[Integrações Lenext]]
