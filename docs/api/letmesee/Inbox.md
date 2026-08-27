---
title: "API — Letmesee / Inbox de e-mail"
service: letmesee
method: GET
path: /api/UserCompany/{userCompanyId}/email-messages
version: v1
tags: [api, email, inbox]
last_reviewed: 2026-08-16
---

# API: Inbox de e-mail

BFF do [[Letmesee]] para o Inbox do [[LMS Web]]. A fonte de verdade continua na [[API Email]];
o Leader **não copia** a caixa para o IdentityDb.

Isolamento: a rota traz `userCompanyId`; a empresa precisa pertencer ao `UserGroupId`
autenticado e ter domínio em `email_sending_domain`. Sem domínio conectado a lista vem
vazia e a API Email **não é chamada**. No detalhe, mensagem cujo domínio (inbound) ou
remetente (enviados) não pertença à empresa → `404`. Decisão:
[[ADR-006 Isolamento de mailbox por UserGroup]].

## Autenticação

- Tipo: JWT Bearer (cookie da sessão Leader)
- Permissões: role `Inbox` (e Master/Admin no front)

## Pastas

Entrada e saída são endpoints separados — o front (`EmailWebmail`) troca de pasta, não
unifica as duas listas.

| Método | Caminho | Descrição |
|--------|---------|-----------|
| GET | `/api/UserCompany/{userCompanyId}/email-messages/inbound` | Lista recebidos |
| GET | `/api/UserCompany/{userCompanyId}/email-messages/inbound/{id}` | Detalhe + corpo |
| GET | `/api/UserCompany/{userCompanyId}/email-messages/inbound/{id}/attachments/{attachmentId}` | Download do anexo |
| GET | `/api/UserCompany/{userCompanyId}/email-messages/sent` | Lista enviados (envelope) |
| GET | `/api/UserCompany/{userCompanyId}/email-messages/sent/{id}` | Detalhe + corpo |
| GET | `/api/UserCompany/{userCompanyId}/email-messages/sent/{id}/events` | Timeline de tracking |

### Query parameters (listas)

| Parâmetro | Tipo | Default | Descrição |
|-----------|------|---------|-----------|
| from | string | omitido | Remetente exato |
| to | string | omitido | Destinatário exato |
| status | string | omitido | Só em enviados (`queued`, `delivered`, …) |
| page | int | 1 | Página |
| pageSize | int | 20 | Tamanho da página |

A paginação é a da [[API Email]] (filtro `domain=` do domínio da empresa).

## GET …/sent/{id}

Envelope + corpo persistido no envio (`htmlBody`, `textBody`). A lista de enviados
continua só com o envelope. Mensagens anteriores à persistência do corpo vêm sem
conteúdo.

### 200 OK

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": "queued",
  "providerMessageId": "msg-123",
  "from": "no-reply@mg.cliente.com.br",
  "to": ["cliente@exemplo.com.br"],
  "subject": "Assunto",
  "htmlBody": "<p>Olá</p>",
  "textBody": "Olá",
  "acceptedAt": "2026-08-16T12:00:00Z",
  "lastEventAt": "2026-08-16T12:00:00Z",
  "errorMessage": null
}
```

Inbound no detalhe já devolve `bodyHtml` / `bodyPlain` / anexos (`contentId`, `isInline`).
O painel de leitura mostra o corpo local mesmo se o status no banco ainda for
`bodyunavailable` (falso positivo quando a storage key do Mailgun foi gravada como o
token HMAC). Ver [Recebimento de Mensagens](../api-email/Recebimento de Mensagens.md).

Imagens `cid:` (assinatura Outlook, `multipart/related`) são anexos **inline**: o LMS
baixa o arquivo autenticado, troca `cid:` por `data:` no HTML (o iframe é `sandbox`
sem `allow-same-origin`, então `blob:` do parent não carrega) e **não** espera o botão
"Exibir imagens". Esse botão só libera `http(s)` remoto (pixel de tracking Mailgun).
Anexos com `isInline` não entram na lista de arquivos.

## Fluxo

```mermaid
sequenceDiagram
    participant Front as LMS_Web_Inbox
    participant Leader as Letmesee
    participant API as API_Email

    Front->>Leader: GET /UserCompany/{id}/email-messages/inbound|sent
    Leader->>Leader: empresa do UserGroup + domínio da empresa
    alt sem domínio
        Leader-->>Front: items vazios
    else com domínio
        Leader->>API: GET /messages ou /messages/inbound?domain=mg.x
        Leader-->>Front: página do hub
    end
    Front->>Leader: GET .../sent/{id}
    Leader->>API: GET /messages/{id}
    Leader-->>Front: envelope + htmlBody/textBody
```

## Fora desta entrega

- Responder / novo e-mail
- SMTP Hostinger (cobrança/relatórios)
- Threading / vínculo CRM

## Relacionado

- [[API Email]]
- [Envio de Mensagens](../api-email/Envio de Mensagens.md)
- [Recebimento de Mensagens](../api-email/Recebimento de Mensagens.md)
- [[LMS Web]]
- [[ADR-006 Isolamento de mailbox por UserGroup]]
