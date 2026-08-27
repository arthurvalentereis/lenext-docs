---
title: "API — API Email / Envio de mensagens"
service: api-email
method: POST
path: /api/v1/messages
version: v1
tags: [api, email, send]
last_reviewed: 2026-08-16
---

# API: Envio de mensagens

Serviço: [API Email](../../../services/api-email/API Email.md).
Contrato do provider: [Integração Mailgun](../../../services/api-email/Integração Mailgun.md#2-envio-de-mensagem).

## Autenticação

Header `X-Api-Key`. O tenant vem da key; o domínio de envio precisa pertencer a ele.

---

## POST /api/v1/messages

### Body

```json
{
  "domain": "mg.cliente.com.br",
  "from": { "email": "no-reply@mg.cliente.com.br", "name": "Lenext" },
  "to": [{ "email": "cliente@exemplo.com.br", "name": "Cliente" }],
  "cc": [],
  "bcc": [],
  "replyTo": "suporte@cliente.com.br",
  "subject": "Sua fatura está disponível",
  "text": "Olá, sua fatura venceu...",
  "html": "<p>Olá, sua fatura venceu...</p>",
  "attachments": [
    { "fileName": "fatura.pdf", "contentType": "application/pdf", "content": "base64..." }
  ],
  "tags": ["fatura"],
  "headers": { "X-Correlation-Id": "abc-123" },
  "metadata": { "invoiceId": "9911" },
  "options": {
    "trackOpens": true,
    "trackClicks": true,
    "deliveryTime": null,
    "testMode": false
  }
}
```

| Campo | Tipo | Obrig. | Descrição |
|-------|------|--------|-----------|
| `domain` | string | Sim | Domínio de envio; precisa estar `active` |
| `from.email` | string | Sim | Precisa pertencer ao `domain` |
| `to` | array | Sim | 1..1000 destinatários |
| `subject` | string | Sim | Assunto |
| `text` / `html` | string | Sim (pelo menos um) | Corpo |
| `attachments[].content` | string | — | Base64. Limite total: 25MB |
| `tags` | array | Não | Repassado como `o:tag` |
| `headers` | object | Não | Vira `h:` no provider |
| `metadata` | object | Não | Vira `v:` no provider — **máx. 4KB**, volta nos webhooks |
| `options.deliveryTime` | datetime | Não | Agendamento |
| `options.testMode` | bool | Não | Aceito e não entregue — **continua sendo cobrado** |

Validações:

- domínio não `active` → `422` (não adianta tentar: o provider recusa ou a mensagem cai
  em spam)
- `from.email` de outro domínio → `422`
- soma de `headers` + `metadata` + `tags` acima de 16KB → `400` (limite do Mailgun)

### 202 Accepted

```json
{
  "id": "3f2a...",
  "providerMessageId": "<20260810120000.1.ABCDEF@mg.cliente.com.br>",
  "status": "queued",
  "acceptedAt": "2026-08-10T12:00:00Z"
}
```

`202`, não `200`: o provider devolve *"Queued. Thank you."* — a mensagem foi aceita, não
entregue. O `providerMessageId` é persistido no mesmo instante; é a única chave para
correlacionar bounce e reclamação depois.

### Erros

| Status | Código | Quando |
|--------|--------|--------|
| 400 | `VALIDATION_ERROR` | Corpo inválido, limite de opções estourado |
| 401 | `UNAUTHORIZED` | API key inválida |
| 422 | `DOMAIN_NOT_ACTIVE` | Domínio não verificado |
| 422 | `SENDER_NOT_ALLOWED` | `from` fora do domínio |
| 429 | `RATE_LIMITED` | Rate limit do provider repassado, com `Retry-After` |
| 502 | `PROVIDER_ERROR` | Falha no provider |

---

## GET /api/v1/messages/{id}

Estado conhecido da mensagem enviada, **incluindo o corpo** (`htmlBody`, `textBody`)
persistido no envio. A lista (`GET /api/v1/messages`) continua só com o envelope.

```json
{
  "id": "3f2a...",
  "providerMessageId": "<20260810120000.1.ABCDEF@mg.cliente.com.br>",
  "from": "no-reply@mg.cliente.com.br",
  "to": ["cliente@exemplo.com.br"],
  "subject": "Sua fatura está disponível",
  "status": "queued",
  "acceptedAt": "2026-08-10T12:00:00Z",
  "lastEventAt": null,
  "htmlBody": "<p>Olá, sua fatura venceu...</p>",
  "textBody": "Olá, sua fatura venceu..."
}
```

`status` na fase 2 fica em `queued` ou `failed` — o serviço só sabe o que o provider
respondeu na hora do envio. Status real de entrega (`delivered`, `bounced`, `complained`)
depende da consolidação de eventos, que é fase 5 e roda sobre a **Logs API**
(`POST /v1/analytics/logs`) do Mailgun. A Events API antiga está depreciada e não deve
ser usada.

## Fluxo

```mermaid
sequenceDiagram
    participant App as Lenext / Upfy
    participant API as API Email
    participant P as Provider

    App->>API: POST /api/v1/messages
    API->>API: valida domínio active + remetente
    API->>API: persiste OutboundMessage (status=pending)
    API->>P: POST /v3/{domain}/messages
    P-->>API: 200 { id }
    API->>API: grava providerMessageId, status=queued
    API-->>App: 202 { id, providerMessageId }
```

## Relacionado

- [Domínios](Domínios.md)
- [Recebimento de Mensagens](Recebimento de Mensagens.md)
- [Integração Mailgun](../../../services/api-email/Integração Mailgun.md)
