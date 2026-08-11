---
title: "API — API Email / Recebimento de mensagens"
service: api-email
method: POST
path: /api/v1/webhooks/mailgun/inbound
version: v1
tags: [api, email, inbound, webhook]
last_reviewed: 2026-08-10
---

# API: Recebimento de mensagens

Serviço: [API Email](../../../services/api-email/API Email.md).
Contrato do provider: [Integração Mailgun](../../../services/api-email/Integração Mailgun.md#3-recebimento-de-mensagem).

Recebimento tem três partes: **habilitar o inbound no domínio**, **receber o callback do
provider** e **expor as mensagens** aos consumidores.

---

## POST /api/v1/domains/{id}/inbound

Cria a *route* de inbound no provider apontando para o nosso webhook.

Pré-requisito: os registros MX (`purpose: receiving`) precisam estar válidos. Sem MX, a
route é criada mas nada chega.

### Body

```json
{ "matchRecipient": ".*@mg.cliente.com.br", "priority": 0 }
```

Route criada no Mailgun:

```
expression: match_recipient(".*@mg.cliente.com.br")
actions:    store(notify="https://api-email.../api/v1/webhooks/mailgun/inbound")
            stop()
```

Duas decisões que precisam sobreviver à implementação:

- **`store(notify=...)` em vez de `forward(url)`** — a notificação chega leve, com uma
  storage key, e o corpo é buscado depois. Anexo grande não trafega no POST, e a mensagem
  fica retida 3 dias no provider, o que permite reprocessar se estivermos fora do ar.
- **`stop()` no fim** — o Mailgun avalia *todas* as routes por padrão, mesmo depois de uma
  casar. Sem `stop()`, a mesma mensagem chega duplicada.

### 201 Created

```json
{ "routeId": "abc123", "expression": "match_recipient(\".*@mg.cliente.com.br\")", "priority": 0 }
```

---

## POST /api/v1/webhooks/mailgun/inbound

Endpoint chamado **pelo Mailgun**, não pelos nossos consumidores. Sem `X-Api-Key`:
a autenticação é a assinatura HMAC.

`Content-Type`: `application/x-www-form-urlencoded` ou `multipart/form-data` (com anexos).

### Campos recebidos

| Campo | Descrição |
|-------|-----------|
| `signature`, `timestamp`, `token` | Autenticação |
| `recipient`, `sender`, `from`, `subject` | Envelope |
| `body-plain` | Sempre presente |
| `body-html` | Partes HTML |
| `message-headers` | Headers MIME completos em JSON |
| `stripped-text`, `stripped-html`, `stripped-signature` | Opcionais — **ausentes se o parsing falhar** |
| `attachment-count`, `attachment-N`, `content-id-map` | Quando há anexos |

Lista completa em
[Integração Mailgun](../../../services/api-email/Integração Mailgun.md#o-post-de-inbound).

### Validação obrigatória

```
signature == HEX( HMAC-SHA256( key = webhookSigningKey, message = timestamp + token ) )
```

1. Comparação em tempo constante (`CryptographicOperations.FixedTimeEquals`) — `==` em
   string vaza informação por tempo de resposta
2. `timestamp` fora de uma janela de 5 minutos → rejeita (anti-replay)
3. `token` já registrado em `WebhookReceipt` → descarta como duplicata e devolve `200`

Falha de assinatura → `401`. Não é retentado nem investigado: ou é ataque, ou a chave está
errada na config.

### Respostas e o efeito no provider

| Status | Quando | Efeito no Mailgun |
|--------|--------|-------------------|
| `200` | Recebido e persistido | Encerra |
| `406` | Domínio desconhecido ou recusa deliberada | Encerra, **não retenta** |
| `401` | Assinatura inválida | Retenta (é o comportamento correto para chave rotacionada) |
| `5xx` | Falha nossa | Retenta por ~8h: 10min, 15min, 30min, 1h, 2h, 4h |

O handler **persiste e responde**. Buscar o corpo, baixar anexo e notificar consumidor
acontece fora do request. Processar de forma síncrona antes do `200` é o caminho direto
para timeout e mensagem duplicada.

Domínio desconhecido devolve `406`, nunca `400` — `400` faz o Mailgun insistir por 8 horas
numa mensagem que nunca vamos aceitar.

---

## GET /api/v1/messages/inbound

| Query | Tipo | Default | Descrição |
|-------|------|---------|-----------|
| `domain` | string | — | Filtra por domínio |
| `from` / `to` | datetime | — | Janela de recebimento |
| `page` / `pageSize` | int | `1` / `20` | Paginação |

```json
{
  "items": [
    {
      "id": "9d1c...",
      "domain": "mg.cliente.com.br",
      "sender": "cliente@exemplo.com.br",
      "recipient": "contato@mg.cliente.com.br",
      "subject": "Re: Sua fatura",
      "receivedAt": "2026-08-10T12:05:00Z",
      "hasAttachments": true,
      "status": "processed"
    }
  ],
  "page": 1,
  "pageSize": 20,
  "total": 1
}
```

## GET /api/v1/messages/inbound/{id}

Mensagem completa: `bodyPlain`, `bodyHtml`, `strippedText`, `messageHeaders` e a lista de
anexos com URL de download.

O corpo vem do
`GET /v3/domains/{domain}/messages/{storage_key}` do provider, buscado no processamento
assíncrono e persistido. Se a busca falhar e a retenção de 3 dias expirar, a mensagem fica
com `status: "body_unavailable"` — o envelope permanece, o conteúdo não é recuperável.

---

## Fluxo

```mermaid
sequenceDiagram
    participant R as Remetente
    participant P as Mailgun
    participant W as Webhook (API Email)
    participant J as Processamento assíncrono
    participant App as Lenext / Upfy

    R->>P: SMTP → contato@mg.cliente.com.br
    P->>P: route casa → store(notify) + stop()
    P->>W: POST inbound (signature, token, timestamp, storage key)
    W->>W: valida HMAC + janela + token não repetido
    W->>W: persiste InboundMessage (status=received)
    W-->>P: 200
    J->>P: GET /v3/domains/{d}/messages/{storage_key}
    P-->>J: corpo + anexos
    J->>J: persiste corpo, status=processed
    App->>W: GET /api/v1/messages/inbound
```

## Relacionado

- [Domínios](Domínios.md)
- [Envio de Mensagens](Envio de Mensagens.md)
- [Integração Mailgun](../../../services/api-email/Integração Mailgun.md)
