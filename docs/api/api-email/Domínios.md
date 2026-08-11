---
title: "API — API Email / Domínios"
service: api-email
method: POST
path: /api/v1/domains
version: v1
tags: [api, email, domains]
last_reviewed: 2026-08-10
---

# API: Domínios de envio

Cadastro e verificação dos domínios usados para enviar e receber e-mail. **É o primeiro
entregável do serviço** — sem domínio verificado, nada mais funciona.

Serviço: [API Email](../../../services/api-email/API Email.md).
Contrato do provider: [Integração Mailgun](../../../services/api-email/Integração Mailgun.md).

## Autenticação

- Header `X-Api-Key` obrigatório em todos os endpoints desta página
- O tenant é resolvido a partir da API key — não é parâmetro de entrada

---

## POST /api/v1/domains

Cria o domínio no provider e devolve **os registros DNS que o cliente precisa publicar**.

### Body

```json
{
  "name": "mg.cliente.com.br",
  "provider": "mailgun",
  "options": {
    "dkimKeySize": 2048,
    "webScheme": "https",
    "wildcard": false,
    "spamAction": "disabled",
    "enableReceiving": true
  }
}
```

| Campo | Tipo | Obrig. | Default | Descrição |
|-------|------|--------|---------|-----------|
| `name` | string | Sim | — | Domínio ou subdomínio de envio |
| `provider` | enum | Não | `mailgun` | `mailgun` \| `resend` (resend só na fase 4) |
| `options.dkimKeySize` | int | Não | `2048` | `1024` ou `2048` |
| `options.webScheme` | enum | Não | `https` | Esquema dos links de tracking |
| `options.wildcard` | bool | Não | `false` | Aceita inbound em subdomínios |
| `options.spamAction` | enum | Não | `disabled` | `disabled` \| `block` \| `tag` |
| `options.enableReceiving` | bool | Não | `true` | Inclui os registros MX na resposta |

Validações:

- `name` precisa ser um FQDN válido, minúsculo, sem esquema e sem barra
- domínio já cadastrado para o tenant → `409`
- recomendar subdomínio dedicado quando `name` for o domínio raiz (aviso, não bloqueio):
  publicar MX no raiz derruba o e-mail corporativo do cliente

### 201 Created

```json
{
  "id": "7c1f0f52-2a1e-4a2b-9a5e-9d2a0f1c3b44",
  "name": "mg.cliente.com.br",
  "provider": "mailgun",
  "state": "unverified",
  "createdAt": "2026-08-10T12:00:00Z",
  "dnsRecords": [
    {
      "purpose": "sending",
      "recordType": "TXT",
      "name": "mg.cliente.com.br",
      "value": "v=spf1 include:mailgun.org ~all",
      "priority": null,
      "isDkim": false,
      "isValid": false,
      "description": "SPF — autoriza os servidores do provider a enviar pelo domínio"
    },
    {
      "purpose": "sending",
      "recordType": "TXT",
      "name": "krs._domainkey.mg.cliente.com.br",
      "value": "k=rsa; p=MIGfMA0GCSqGSIb3DQEBAQUAA4...",
      "priority": null,
      "isDkim": true,
      "isValid": false,
      "description": "DKIM — assinatura criptográfica das mensagens"
    },
    {
      "purpose": "sending",
      "recordType": "CNAME",
      "name": "email.mg.cliente.com.br",
      "value": "mailgun.org",
      "priority": null,
      "isDkim": false,
      "isValid": false,
      "description": "Tracking de abertura, clique e descadastro"
    },
    {
      "purpose": "receiving",
      "recordType": "MX",
      "name": "mg.cliente.com.br",
      "value": "mxa.mailgun.org",
      "priority": 10,
      "isDkim": false,
      "isValid": false,
      "description": "Recebimento de mensagens"
    },
    {
      "purpose": "receiving",
      "recordType": "MX",
      "name": "mg.cliente.com.br",
      "value": "mxb.mailgun.org",
      "priority": 10,
      "isDkim": false,
      "isValid": false,
      "description": "Recebimento de mensagens (secundário)"
    }
  ]
}
```

O campo `description` é nosso, não do provider: é o texto que o produto mostra ao usuário
explicando para que serve cada registro. Sem ele, o usuário recebe uma tabela de valores
sem sentido e abre chamado.

### Erros

| Status | Código | Quando |
|--------|--------|--------|
| 400 | `VALIDATION_ERROR` | `name` inválido, opção fora do domínio de valores |
| 401 | `UNAUTHORIZED` | `X-Api-Key` ausente ou inválida |
| 409 | `DOMAIN_ALREADY_EXISTS` | Domínio já cadastrado para o tenant |
| 502 | `PROVIDER_ERROR` | Provider recusou ou está indisponível |

Mailgun devolve `400` quando o domínio já existe na conta. Traduzir para `409` — é
conflito, não erro de requisição.

---

## POST /api/v1/domains/{id}/verify

Reverifica os registros no provider e atualiza o estado. Idempotente: pode ser chamado
quantas vezes o cliente quiser enquanto o DNS propaga.

### 200 OK

```json
{
  "id": "7c1f0f52-2a1e-4a2b-9a5e-9d2a0f1c3b44",
  "name": "mg.cliente.com.br",
  "state": "unverified",
  "verifiedAt": null,
  "pendingRecords": [
    { "recordType": "TXT", "name": "krs._domainkey.mg.cliente.com.br", "isValid": false }
  ],
  "dnsRecords": []
}
```

`state` vira `active` e `verifiedAt` é preenchido quando **todos os registros de envio**
estão válidos. Os MX de recebimento não bloqueiam o `active` — um domínio só de envio é
uso legítimo.

`pendingRecords` existe para o produto conseguir dizer *"falta este registro"* sem
reprocessar a lista inteira no front.

Propagação de DNS leva de minutos a 48h. A verificação nunca é chamada de forma síncrona
dentro do cadastro.

### Erros

| Status | Código | Quando |
|--------|--------|--------|
| 404 | `DOMAIN_NOT_FOUND` | Domínio inexistente ou de outro tenant |
| 502 | `PROVIDER_ERROR` | Provider indisponível |

---

## GET /api/v1/domains

Lista os domínios do tenant.

| Query | Tipo | Default | Descrição |
|-------|------|---------|-----------|
| `state` | enum | — | `unverified` \| `active` \| `disabled` |
| `provider` | enum | — | Filtra por provider |
| `page` / `pageSize` | int | `1` / `20` | Paginação |

## GET /api/v1/domains/{id}

Devolve o domínio com a lista completa de `dnsRecords` e o `lastCheckedAt` de cada um.

## DELETE /api/v1/domains/{id}

Remove o domínio no provider e marca como removido localmente. `409` se houver mensagens
em trânsito.

---

## Fluxo

```mermaid
sequenceDiagram
    participant User as Usuário
    participant App as Lenext / Upfy
    participant API as API Email
    participant P as Provider

    User->>App: quer enviar por mg.cliente.com.br
    App->>API: POST /api/v1/domains
    API->>P: cria domínio
    P-->>API: registros DNS
    API-->>App: 201 + dnsRecords com description
    App-->>User: "publique estes registros no seu DNS"
    User->>User: publica no provedor de DNS
    App->>API: POST /api/v1/domains/{id}/verify
    API->>P: verifica
    P-->>API: valid por registro
    API-->>App: state + pendingRecords
```

## Relacionado

- [API Email](../../../services/api-email/API Email.md)
- [Integração Mailgun](../../../services/api-email/Integração Mailgun.md)
- [Envio de Mensagens](Envio de Mensagens.md)
