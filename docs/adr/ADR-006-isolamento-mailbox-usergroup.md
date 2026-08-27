---
title: "ADR-006 — Isolamento de mailbox por UserGroup"
status: accepted
date: 2026-08-16
deciders: [Arthur Reis]
aliases: [ADR-006 Isolamento de mailbox por UserGroup]
tags: [adr, email, inbox, isolamento]
last_reviewed: 2026-08-16
---

# ADR-006: Isolamento de mailbox por UserGroup

## Status

`accepted`

## Contexto

A [[API Email]] trata o Letmesee como **um tenant** (uma `X-Api-Key`). Entrada e saída já
ficam em `InboundMessages` / `OutboundMessages`, filtráveis por nome de domínio.

No produto, cada cliente LMS é um `UserGroup` com um ou mais registros em
`email_sending_domain`. Sem filtro no [[Letmesee]], o Inbox de um grupo veria e-mail de outro.

Copiar a caixa para o IdentityDb duplicaria a fonte de verdade e atrasaria o Inbox.

## Decisão

O Leader atua como BFF do Inbox:

1. Confere que o `userCompanyId` da rota pertence ao `UserGroupId` autenticado.
2. Resolve o domínio em `email_sending_domain` da **empresa** (não de qualquer domínio do grupo).
3. Consulta inbound e outbound na API Email **somente** com `domain=` desse nome.
4. No detalhe, rejeita mensagem cujo domínio (inbound) ou remetente (enviados) não
   pertença à empresa (`404`, sem revelar existência).
5. Sem domínio conectado, devolve lista vazia e **não** chama a API Email.

A unidade de mailbox no produto é a **UserCompany**; o UserGroup é o limite de
autenticação. A API Email permanece multi-tenant por API key; o isolamento de mailbox
do produto é responsabilidade do Leader, não de um tenant por UserGroup na API Email.

## Consequências

### Positivas

- Uma única fonte de verdade (API Email / Mailgun).
- Isolamento alinhado ao domínio já conectado pelo cliente.
- Sem migration de mailbox no IdentityDb.

### Negativas

- O Leader depende da API Email estar no ar para o Inbox.
- Duas empresas do mesmo grupo com o mesmo domínio compartilhariam a caixa — o
  cadastro atual assume um domínio por empresa.

### Neutras

- SMTP Hostinger (cobrança/relatórios) continua fora do Inbox.

## Alternativas consideradas

| Alternativa | Prós | Contras |
|-------------|------|---------|
| Tenant na API Email por UserGroup | Isolamento no hub | Letmesee deixaria de ser um consumidor; N keys |
| Copiar mensagens no IdentityDb | Inbox local | Duplicação, sync, LGPD |
| Confiar no tenant único sem filtro | Simples | Vazamento entre clientes |

## Referências

- [[API Email]]
- [[Letmesee]]
- [[LMS Web]]
- [Inbox de e-mail](../api/letmesee/Inbox.md)
