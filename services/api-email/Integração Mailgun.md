---
title: "Integração — Mailgun"
provider: Mailgun (Sinch)
type: external-api
tags: [integration, email, mailgun]
last_reviewed: 2026-08-16
---

# Integração: Mailgun

Contrato consumido pela [[API Email]]. Esta página é a **fonte de contexto para
implementação** — o agente que implementa não precisa abrir a documentação do fornecedor
para as três capacidades da fase 1: **cadastrar domínio**, **enviar mensagem**,
**receber mensagem**.

> Levantado a partir da documentação oficial em 2026-08-10. Links por endpoint na seção
> [Referências](#referências).

## Autenticação e base URLs

| Item | Valor |
|------|-------|
| Esquema | HTTP Basic Auth |
| Usuário | `api` (literal) |
| Senha | a API key |
| Base URL — US | `https://api.mailgun.net` |
| Base URL — EU | `https://api.eu.mailgun.net` |

```bash
curl --user "api:$MAILGUN_API_KEY" https://api.mailgun.net/v4/domains
```

A base URL depende de **onde o domínio foi criado**, não da localização do cliente. Um
domínio criado na região EU não responde na base US. Por isso a região é configuração por
credencial, nunca constante no código.

### Tipos de chave

| Tipo | Escopo |
|------|--------|
| Primary Account API Key | Todas as operações CRUD em todos os domínios da conta |
| Domain Sending Key | Só `POST /messages` e `/messages.mime` do domínio em que foi criada |

Cadastro e verificação de domínio **exigem a Primary Account API Key**. A chave não é
recuperável depois de criada — se perdida, gera-se outra.

## Endpoints utilizados

| Fase | Método | Path | Uso |
|------|--------|------|-----|
| 1 — Domínios | POST | `/v4/domains` | Cadastrar domínio e obter os registros DNS |
| 1 — Domínios | GET | `/v4/domains/{name}` | Consultar estado e validade dos registros |
| 1 — Domínios | PUT | `/v4/domains/{name}/verify` | Disparar verificação DNS |
| 1 — Domínios | GET | `/v4/domains` | Listar domínios (filtro por state/authority) |
| 1 — Domínios | PUT | `/v4/domains/{name}` | Atualizar configurações |
| 1 — Domínios | DELETE | `/v3/domains/{name}` | Remover domínio |
| 2 — Envio | POST | `/v3/{domain_name}/messages` | Enviar mensagem |
| 3 — Recebimento | POST | `/v3/routes` | Criar route de inbound |
| 3 — Recebimento | GET | `/v3/routes`, `/v3/routes/{id}` | Listar / detalhar routes |
| 3 — Recebimento | PUT/DELETE | `/v3/routes/{id}` | Atualizar / remover route |
| 3 — Recebimento | GET | `/v3/domains/{domain_name}/messages/{storage_key}` | Recuperar mensagem armazenada |

Atenção ao versionamento misto: domínios em **v4** (exceto o DELETE, que é **v3**),
mensagens e routes em **v3**.

---

## 1. Cadastro de domínio

### `POST /v4/domains`

`Content-Type: multipart/form-data`.

| Parâmetro | Tipo | Obrig. | Default | Descrição |
|-----------|------|--------|---------|-----------|
| `name` | string | Sim | — | Domínio a criar (ex.: `mg.cliente.com.br`) |
| `spam_action` | string | Não | `disabled` | `disabled`, `block` ou `tag` |
| `wildcard` | boolean | Não | `false` | Aceita inbound em subdomínios |
| `force_dkim_authority` | boolean | Não | `false` | Domínio é autoridade DKIM de si mesmo |
| `force_root_dkim_host` | boolean | Não | `false` | Usa o domínio raiz como host DKIM |
| `dkim_host_name` | string | Não | — | Host DKIM explícito. **Não combina** com `force_dkim_authority` nem `force_root_dkim_host` |
| `dkim_key_size` | string | Não | — | `1024` ou `2048` |
| `dkim_selector` | string | Não | — | Átomo RFC2822 (`foobar` válido, `foo.bar` inválido) |
| `use_automatic_sender_security` | boolean | Não | `false` | Automatic Sender Security — DKIM via CNAME (rotação de chave gerenciada pelo Mailgun) |
| `ips` | string | Não | — | IPs dedicados, separados por vírgula |
| `pool_id` | string | Não | — | IP Pool |
| `require_tls` | boolean | Não | `false` | Só entrega sob TLS |
| `skip_verification` | boolean | Não | `false` | Não verifica certificado/hostname do destino |
| `smtp_password` | string | Não | — | Senha SMTP do domínio |
| `web_prefix` | string | Não | `email` | Prefixo das URLs de tracking |
| `web_scheme` | string | Não | `http` | `http` ou `https` nos links de tracking |
| `encrypt_incoming_message` | boolean | Não | `false` | Criptografa mensagens recebidas |
| `archive_to` | string | Não | — | URL que recebe POST de cópia das mensagens entregues |
| `webhooks_redact_pii` | boolean | Não | — | Remove PII dos payloads de webhook |
| `message_ttl` | integer | Não | — | TTL de retenção da mensagem, em segundos |

Decisões que valem para a nossa API:

- `web_scheme=https` sempre — link de tracking em `http` degrada a entregabilidade e
  dispara aviso em cliente de e-mail moderno.
- `dkim_key_size=2048` como padrão; cair para `1024` só se o DNS do cliente não aceitar
  o registro TXT longo.
- `use_automatic_sender_security` simplifica a vida do cliente (CNAME em vez de TXT
  gigante, rotação automática), mas o registro publicado muda de formato. Fica como flag
  por domínio, default `false` na fase 1.

### Resposta `200`

```json
{
  "message": "Domain DNS records have been created",
  "domain": {
    "name": "mg.cliente.com.br",
    "smtp_login": "postmaster@mg.cliente.com.br",
    "created_at": "Mon, 10 Aug 2026 12:00:00 GMT",
    "state": "unverified"
  },
  "sending_dns_records": [
    {
      "name": "mg.cliente.com.br",
      "record_type": "TXT",
      "value": "v=spf1 include:mailgun.org ~all",
      "valid": false,
      "priority": 0,
      "dkim": false
    },
    {
      "name": "krs._domainkey.mg.cliente.com.br",
      "record_type": "TXT",
      "value": "k=rsa; p=MIGfMA0GCSqGSIb3DQEBAQUAA4...",
      "valid": false,
      "priority": 0,
      "dkim": true
    },
    {
      "name": "email.mg.cliente.com.br",
      "record_type": "CNAME",
      "value": "mailgun.org",
      "valid": false,
      "priority": 0,
      "dkim": false
    }
  ],
  "receiving_dns_records": [
    {
      "name": "mg.cliente.com.br",
      "record_type": "MX",
      "value": "mxa.mailgun.org",
      "priority": 10,
      "valid": false
    },
    {
      "name": "mg.cliente.com.br",
      "record_type": "MX",
      "value": "mxb.mailgun.org",
      "priority": 10,
      "valid": false
    }
  ]
}
```

> Os **valores** de DKIM e do selector são gerados por domínio — o exemplo acima é
> ilustrativo. O que é estável é o **schema**: `name`, `record_type`, `value`, `valid`,
> `priority` e, apenas em `sending_dns_records`, o booleano `dkim`.

Erro `400` devolve `{ "message": "..." }`.

### O que cada registro faz

| Registro | Tipo | Obrigatório para | Sem ele |
|----------|------|------------------|---------|
| SPF | TXT no domínio | Envio | Mensagens caem em spam ou são rejeitadas |
| DKIM | TXT em `{selector}._domainkey.{domínio}` | Envio | Falha de autenticação criptográfica |
| Tracking | CNAME em `{web_prefix}.{domínio}` → `mailgun.org` | Abertura, clique, descadastro | Envio funciona, métricas não |
| MX | MX no domínio → `mxa`/`mxb.mailgun.org` (prioridade 10) | Recebimento | Só envio |

DMARC não é devolvido pelo Mailgun e não é obrigatório para verificar o domínio, mas é
recomendado ao cliente depois que SPF e DKIM estiverem válidos.

Se o cliente já usa o domínio raiz para e-mail corporativo (Google Workspace, Microsoft
365), publicar os MX do Mailgun no raiz **quebra o e-mail dele**. Daí a recomendação
padrão de usar um subdomínio dedicado (`mg.cliente.com.br`).

### Verificação — `PUT /v4/domains/{name}/verify`

Checa os registros A, CNAME, SPF, DKIM e MX e devolve o mesmo envelope de
`POST /v4/domains` (`message`, `domain`, `sending_dns_records`, `receiving_dns_records`),
agora com `valid` atualizado por registro. `401` quando a credencial não tem permissão.

O `state` do domínio sai de `unverified` para `active` quando os registros de envio estão
válidos. Propagação de DNS leva de minutos a 48h — a verificação precisa ser **repetível
e assíncrona**, nunca bloqueante no cadastro.

### Fluxo de cadastro

```mermaid
sequenceDiagram
    participant App as Lenext / Upfy
    participant API as API Email
    participant MG as Mailgun

    App->>API: POST /api/v1/domains { domain, provider: mailgun }
    API->>MG: POST /v4/domains (name, dkim_key_size, web_scheme...)
    MG-->>API: domain + sending/receiving_dns_records
    API->>API: persiste domínio + registros (state = unverified)
    API-->>App: 201 { id, state, dnsRecords[] }

    Note over App: cliente publica os registros no seu provedor de DNS

    App->>API: POST /api/v1/domains/{id}/verify
    API->>MG: PUT /v4/domains/{name}/verify
    MG-->>API: registros com valid = true/false
    API->>API: atualiza state e validade
    API-->>App: 200 { state, dnsRecords[] com pendências }
```

---

## 2. Envio de mensagem

### `POST /v3/{domain_name}/messages`

`Content-Type: multipart/form-data`. Pelo menos um de `text`, `html`, `amp-html` ou
`template` é obrigatório.

**Campos principais**

| Parâmetro | Tipo | Obrig. | Descrição |
|-----------|------|--------|-----------|
| `from` | string | Sim | Remetente; aceita `Nome <email@dominio>` |
| `to` | array | Sim | Destinatários (separados por vírgula) |
| `cc` / `bcc` | array | Não | Cópia / cópia oculta |
| `subject` | string | Sim | Assunto |
| `text` | string | — | Corpo texto puro |
| `html` | string | — | Corpo HTML |
| `amp-html` | string | Não | Corpo AMP |
| `attachment` | array | Não | Anexos (exige multipart) |
| `inline` | array | Não | Anexos inline (imagens embutidas) |
| `recipient-variables` | string (JSON) | Não | Variáveis por destinatário em envio em lote — **máx. 1.000 destinatários por request** |

**Templates**

| Parâmetro | Descrição |
|-----------|-----------|
| `template` | Nome do template cadastrado na Templates API |
| `t:version` | Versão específica do template |
| `t:text` | `yes` — gera versão texto a partir do template |
| `t:variables` | JSON com as variáveis de expansão |

**Opções `o:`**

| Parâmetro | Valores | Descrição |
|-----------|---------|-----------|
| `o:tag` | array | Tags da mensagem (agrupam métricas) |
| `o:dkim` | `yes`/`no`/`true`/`false` | Liga/desliga assinatura DKIM |
| `o:secondary-dkim` | `domínio/selector` | Chave secundária |
| `o:secondary-dkim-public` | string | Alias público da chave secundária |
| `o:tracking` | `yes`/`no`/`true`/`false`/`htmlonly` | Tracking geral |
| `o:tracking-clicks` | `yes`/`no`/`true`/`false`/`htmlonly` | Tracking de clique |
| `o:tracking-opens` | `yes`/`no`/`true`/`false` | Tracking de abertura |
| `o:tracking-pixel-location-top` | `yes`/`no`/`true`/`false`/`htmlonly` | Posição do pixel |
| `o:testmode` | `yes` | Aceita mas não entrega — **e mesmo assim é cobrado** |
| `o:deliverytime` | data RFC-2822 | Agendamento |
| `o:deliver-within` | ex. `1h30m` | Janela máxima (5m a 24h) |
| `o:deliverytime-optimize-period` | 24h–72h | Send Time Optimization |
| `o:time-zone-localize` | `HH:mm` ou `hh:mmaa` | Timezone Optimization |
| `o:require-tls` | `yes`/`no`/`true`/`false` | Exige TLS na entrega |
| `o:skip-verification` | `yes`/`no`/`true`/`false` | Pula verificação de certificado |
| `o:sending-ip` | IP | IP específico |
| `o:sending-ip-pool` | id | IP Pool |
| `o:archive-to` | URL | POST de cópia da mensagem entregue |
| `o:suppress-headers` | lista ou `all` | Remove headers `X-Mailgun` |

**Headers e metadados**

| Prefixo | Exemplo | Descrição |
|---------|---------|-----------|
| `h:` | `h:X-My-Header` | Header customizado no e-mail |
| `v:` | `v:tenant-id` | Metadado devolvido nos webhooks — **máx. 4KB** |

Limite: o conjunto de opções (`o:`, `h:`, `v:`, `t:`) não pode passar de **16KB**.
Destinatários duplicados são descartados silenciosamente.

### Resposta `200`

```json
{
  "id": "<20260810120000.1.ABCDEF@mg.cliente.com.br>",
  "message": "Queued. Thank you."
}
```

O `id` é o Message-Id (RFC-2392) e é a chave de correlação com os eventos e webhooks
posteriores. **Precisa ser persistido no momento do envio** — sem ele não há como ligar
um evento de bounce à mensagem que o originou.

`200` significa **enfileirado**, não entregue. O resultado real da entrega só chega por
webhook ou pela Logs API.

---

## 3. Recebimento de mensagem

Recebimento tem duas metades: **Routes** (o que fazer com o e-mail que chega) e o
**POST de inbound** (o que o Mailgun manda para a nossa API).

### Pré-requisito

Os `receiving_dns_records` (MX) precisam estar publicados e válidos. Sem MX, nada chega.

### Routes — `POST /v3/routes`

`Content-Type: application/x-www-form-urlencoded`.

| Parâmetro | Tipo | Obrig. | Descrição |
|-----------|------|--------|-----------|
| `expression` | string | Sim | Regra de filtro |
| `action` | array | Não | Ação executada quando a expressão é verdadeira (aceita múltiplas) |
| `priority` | integer | Não | Menor número = maior prioridade (default `0`) |
| `description` | string | Não | Texto livre |

Resposta:

```json
{
  "message": "Route has been created",
  "route": {
    "id": "abc123",
    "priority": 0,
    "description": "Inbound mg.cliente.com.br",
    "expression": "match_recipient(\".*@mg.cliente.com.br\")",
    "actions": ["store(notify=\"https://api-email/webhooks/mailgun/inbound\")", "stop()"],
    "created_at": "Mon, 10 Aug 2026 12:00:00 GMT"
  }
}
```

**Filtros disponíveis**

| Filtro | Uso |
|--------|-----|
| `match_recipient(regex)` | Casa pelo destinatário |
| `match_header(header, regex)` | Casa por header (ex.: `subject`) |
| `catch_all()` | Casa tudo que nenhuma outra route pegou |

**Ações disponíveis**

| Ação | Efeito |
|------|--------|
| `forward(destino)` | Encaminha para uma URL (HTTP POST parseado) ou endereço de e-mail |
| `store(notify=url)` | Armazena a mensagem (retenção de 3 dias) e notifica a URL |
| `stop()` | Interrompe a avaliação das routes seguintes |

Comportamento que importa na modelagem: **todas as routes são avaliadas por padrão**,
mesmo que uma de prioridade maior já tenha casado. Sem `stop()` no fim, uma mensagem pode
ser processada por várias routes e chegar duplicada na nossa API.

`expression` e `action` têm limite de **4KB** cada.

`GET /v3/routes/match` verifica se um endereço casa com alguma route — útil para
diagnóstico.

#### `forward()` vs `store()`

| | `forward(url)` | `store(notify=url)` |
|---|---|---|
| Payload | Mensagem inteira no POST | Notificação + `storage key` para buscar depois |
| Anexo grande | Vai no POST (risco de timeout / limite de body) | Fica no Mailgun, buscado sob demanda |
| Retenção | Nenhuma | 3 dias |
| Reprocessamento | Impossível se a nossa API estiver fora do ar além da janela de retry | Possível enquanto a retenção durar |

Recomendação para a [[API Email]]: **`store(notify=...)` + `stop()`**. Desacopla o
recebimento do processamento, sobrevive a indisponibilidade nossa e evita segurar anexo
grande no corpo do POST.

### O POST de inbound

`Content-Type`: `application/x-www-form-urlencoded`, ou `multipart/form-data` quando há
anexos.

**Campos sempre presentes**

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `signature` | string | HMAC-SHA256 — autenticidade |
| `timestamp` | int | Epoch em segundos |
| `token` | string | String aleatória de 50 caracteres — **só autenticação HMAC**, não é storage key |
| `recipient` | string | Destinatário (SMTP RCPT TO) |
| `sender` | string | Remetente (SMTP MAIL FROM) |
| `from` | string | Valor do header `From` |
| `subject` | string | Assunto |
| `body-plain` | string | Corpo texto (gerado a partir do HTML se só houver HTML) |
| `body-html` | array | Partes `text/html` em UTF-8 |
| `message-headers` | string | Headers MIME completos, em JSON, na ordem original |
| `message-url` | string | URL do MIME em `store(notify=...)`; a storage key é o segmento depois de `/messages/` |

**Campos opcionais (parsing bem-sucedido)**

| Campo | Descrição |
|-------|-----------|
| `stripped-text` | Texto sem citação e sem assinatura |
| `stripped-signature` | Assinatura extraída |
| `stripped-html` | HTML sem conteúdo citado |

Ausentes quando o parsing falha (documento malformado) — o consumidor **não pode assumir
que existem**.

**Anexos**

`store(notify)` e `forward()` descrevem anexo de jeitos diferentes. A [[API Email]] aceita os dois.

| Campo | Quando | Descrição |
|-------|--------|-----------|
| `attachments` | `store(notify)` | JSON `[{ name, content-type, size, url }]`. O binário **não** vem no POST — a URL é do storage Mailgun e exige Basic Auth (`api` + API key). Só hosts `*.api.mailgun.net`. |
| `attachment-count`, `attachment-1`, … | `forward()` | Arquivos multipart, numerados a partir de 1 |
| `content-id-map` | inline | JSON `{ "<cid>": "attachment-1" }` — liga imagem do HTML (`src="cid:…"`) ao anexo |

Imagem de assinatura Outlook (`multipart/related`) entra em `attachments` + `content-id-map`, não em `form.Files`. O webhook persiste metadados; o LEN-32 baixa os bytes. `ContentId` preenchido = inline (corpo); vazio = arquivo da lista de anexos.

**MIME cru**: se a URL de destino terminar em `mime` ou `raw-mime`, o Mailgun envia
`body-mime` com o MIME completo **no lugar** dos campos parseados. Útil quando é preciso
preservar a mensagem original byte a byte (arquivamento, assinatura digital).

`message-headers` admite nomes de header repetidos, como no MIME cru. Alguns frameworks
exigem sintaxe de array (`headers[]`) para coletar valores múltiplos.

### Verificação de assinatura

Toda requisição de inbound e de webhook traz `timestamp`, `token` e `signature`. A
validação é obrigatória — sem ela, qualquer um que descubra a URL consegue injetar e-mail
falso no sistema.

```
signature == HEX( HMAC-SHA256( key = signing_key, message = timestamp + token ) )
```

Regras de implementação:

1. Comparar em **tempo constante** (`CryptographicOperations.FixedTimeEquals`), nunca com `==`.
2. Rejeitar `timestamp` fora de uma janela curta (sugestão: 5 minutos) — anti-replay.
3. Guardar o `token` já visto e recusar repetição dentro da janela — o token é único por
   requisição.
4. A chave de assinatura de **webhooks** é a *HTTP webhook signing key* da conta, distinta
   da API key usada no Basic Auth. Confirmar qual chave está ativa no painel antes de
   subir para produção.

### Retentativas

| Status devolvido | Comportamento do Mailgun |
|------------------|--------------------------|
| `200` | Sucesso, não repete |
| `406` | Rejeitado deliberadamente, não repete |
| Qualquer outro | Repete |

O ciclo de retry cobre ~8 horas: 10min, 15min, 30min, 1h, 2h, 4h. Depois disso a mensagem
é descartada.

Consequência de projeto: o endpoint de inbound precisa **responder rápido e persistir
primeiro**. Processar o e-mail de forma síncrona antes de responder `200` é convite a
timeout e mensagem duplicada. O `406` é a forma correta de dizer "recebi, não quero, não
insista" (ex.: domínio desconhecido) — devolver `400` faz o Mailgun bater na porta por 8h.

### Recuperar mensagem armazenada

`GET /v3/domains/{domain_name}/messages/{storage_key}`

A `storage_key` vem do evento/notificação e vale enquanto durar a política de retenção do
domínio.

Resposta (`application/json`):

| Campo | Descrição |
|-------|-----------|
| `sender` | Endereço do `From` |
| `recipients` | Lista de destinatários do `To` |
| `subject` | Assunto |
| `body-plain` | Corpo texto completo |
| `body-html` | Corpo HTML completo |
| `stripped-text` | Só o texto da resposta |
| `stripped-html` | Só o HTML da resposta |
| `stripped-signature` | Assinatura |
| `message-headers` | Array com todos os headers MIME |

Headers no envelope: `Content-Type`, `Content-Transfer-Encoding`, `From`, `To`, `Subject`,
`Message-Id`, `Mime-Version`, `X-Mailgun-Tag`, `X-Mailgun-Template-Name`,
`X-Mailgun-Template-Variables`.

Com `Accept: message/rfc2822` a mesma URL devolve o MIME cru.

Erros: `400` (requisição inválida) e `404` (chave expirada ou inexistente) — ambos com
`{ "message": "..." }`.

### Fluxo de recebimento

```mermaid
sequenceDiagram
    participant Remetente
    participant MG as Mailgun
    participant API as API Email
    participant App as Lenext / Upfy

    Remetente->>MG: SMTP → contato@mg.cliente.com.br (via MX)
    MG->>MG: avalia routes por prioridade
    MG->>API: POST /webhooks/mailgun/inbound (signature, token, timestamp, message-url, body)
    API->>API: valida assinatura + janela de tempo
    API->>API: persiste mensagem recebida
    API-->>MG: 200 (rápido)
    API->>MG: GET /v3/domains/{d}/messages/{storage_key}
    MG-->>API: corpo completo + anexos
    API->>App: disponibiliza via GET /api/v1/messages/inbound
```

---

## Eventos e logs

A **Events API** (`GET /v3/{domain_name}/events`) está **deprecada** em favor da
**Logs API** (`POST /v1/analytics/logs`), que aceita `start`, `end`, `events`, `filter` e
paginação. Mailgun retém eventos por no mínimo 3 dias.

Para a fase 1 basta registrar o `id` devolvido no envio. Consolidação de status de entrega
(delivered, bounced, complained) fica para uma fase posterior, sobre a Logs API — **não
implementar sobre a Events API**, que já nasce depreciada.

## Configuração

Variáveis (sem valores):

- `Providers:Mailgun:BaseUrl` — `https://api.mailgun.net` ou `https://api.eu.mailgun.net`
- `Providers:Mailgun:ApiKey`
- `Providers:Mailgun:WebhookSigningKey`
- `Providers:Mailgun:InboundCallbackUrl`
- `Providers:Mailgun:DefaultDkimKeySize`
- `Providers:Mailgun:TimeoutSeconds`

Nenhum valor de secret entra neste hub nem em `appsettings.json` versionado.

## Resiliência

| Aspecto | Definição |
|---------|-----------|
| Timeout | 30s (cadastro/verificação de domínio), 15s (envio) |
| Retry | Exponencial com jitter em `5xx` e timeout; **nunca** em `4xx` |
| Idempotência | Cadastro de domínio já existente devolve `400` — tratar como "já cadastrado", não como falha |
| Circuit breaker | Sobre o proxy do provider, isolando Mailgun de Resend |
| Rate limit | Não documentado por endpoint — tratar `429` com backoff e respeitar `Retry-After` |

## Pontos a confirmar

- Limite de requisições por endpoint (não publicado na referência).
- Formato exato do registro quando `use_automatic_sender_security=true` (CNAME em vez de
  TXT DKIM).
- Nome e rotação da *HTTP webhook signing key* na conta que será usada.
- Se a conta será US ou EU (afeta base URL e residência dos dados).

O workspace tem o **MCP do Mailgun (Sinch)** conectado no Cursor — é o caminho mais rápido
para confirmar esses pontos contra a conta real, sem depender da documentação pública.

## Referências

- [Create a domain — POST /v4/domains](https://documentation.mailgun.com/docs/mailgun/api-reference/send/mailgun/domains/post-v4-domains)
- [Domains API](https://documentation.mailgun.com/docs/mailgun/api-reference/send/mailgun/domains)
- [Verify domain — PUT /v4/domains/{name}/verify](https://documentation.mailgun.com/docs/mailgun/api-reference/send/mailgun/domains/put-v4-domains--name--verify)
- [Send an email — POST /v3/{domain_name}/messages](https://documentation.mailgun.com/docs/mailgun/api-reference/send/mailgun/messages/post-v3--domain-name--messages)
- [Retrieve stored message — GET /v3/domains/{domain_name}/messages/{storage_key}](https://documentation.mailgun.com/docs/mailgun/api-reference/send/mailgun/messages/get-v3-domains--domain-name--messages--storage-key-)
- [Receive over HTTP](https://documentation.mailgun.com/docs/mailgun/user-manual/receive-forward-store/receive-http)
- [Routes (user manual)](https://documentation.mailgun.com/docs/mailgun/user-manual/receive-forward-store/routes)
- [Routes API — POST /v3/routes](https://documentation.mailgun.com/docs/mailgun/api-reference/send/mailgun/routes/post-v3-routes)
- [Authentication](https://documentation.mailgun.com/docs/mailgun/api-reference/mg-auth)
- [Base URLs](https://documentation.mailgun.com/docs/validate/api-overview)
- [OpenAPI spec completa](https://documentation.mailgun.com/docs/mailgun/api-reference/send/mailgun)

> Dica: qualquer página da documentação responde em Markdown puro acrescentando `.md` à
> URL — muito mais confiável para agentes do que a versão renderizada em JavaScript.

## Relacionado

- [[Mailgun]]
- [[API Email]]
- [[Integrações Lenext]]
