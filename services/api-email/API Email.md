---
title: API Email
type: microservice
status: in-development
repo: api-email-integrations
tags: [service, microservice, api, email, plataforma]
last_reviewed: 2026-08-10
---

# API Email

Serviço da **Plataforma** responsável por envio e recebimento de e-mail, e pela gestão dos
domínios de envio. Provider-agnóstico: [[Mailgun]] na fase 1, [[Resend]] na fase 2.

## Objetivo

Concentrar num único serviço tudo que hoje seria integração direta com provedor de e-mail,
e expor isso como API para os produtos da casa. Nenhum consumidor conhece o provider.

O primeiro entregável é **cadastrar um domínio e devolver ao usuário os registros DNS que
ele precisa publicar no provedor de DNS dele** — sem isso não há envio autenticado nem
recebimento.

## Repositório

`C:\Git\Solutions\Plataforma\api-email-integrations` →
[github.com/arthurvalentereis/api-email-integrations](https://github.com/arthurvalentereis/api-email-integrations)

Fica em `Plataforma/` porque [[Letmesee|Lenext]] e Upfy vão consumir o mesmo serviço —
mesma posição de [API SMS](../api-sms/API SMS.md) e [[Lenext Banking]].

A solução base está no `main` (Clean Architecture, Swagger, Serilog, middleware de erro,
health checks). O restante segue as issues do projeto Linear
**Plataforma — API Email**, label `repo:api-email-integrations`.

## Stack

| Camada | Tecnologia |
|--------|------------|
| Runtime | .NET 8 |
| API | ASP.NET Core + Swashbuckle |
| ORM | EF Core (SQL Server) + migrations |
| Logs | Serilog → [[BetterStack]] |
| Validação | FluentValidation |
| Testes | xUnit |

Referência de layout: [Upfy.Backend](https://github.com/arthurvalentereis/Upfy.Backend) —
mesma separação `Api / Application / Domain / Infrastructure` + `tests`.

## Arquitetura

```
Platform.Email.Api              Controllers, auth, Swagger, DI
Platform.Email.Application      Casos de uso, validações, DTOs
Platform.Email.Domain           Entidades, contratos (IEmailProvider), enums
Platform.Email.Infrastructure   EF Core, repositórios, providers (Mailgun, Resend)
tests/Platform.Email.Tests      xUnit
```

O acoplamento a provider externo mora **só** em `Infrastructure/Providers/{Provider}`.
`Application` e `Domain` falam com `IEmailProvider`, nunca com HTTP do Mailgun.

```mermaid
flowchart LR
    Lenext[Lenext] --> API
    Upfy[Upfy] --> API
    API[API Email<br/>/api/v1] --> F{IEmailProviderFactory}
    F -->|fase 1| MG[MailgunProvider]
    F -->|fase 2| RS[ResendProvider]
    MG --> Mailgun[(Mailgun API)]
    RS --> Resend[(Resend API)]
    Mailgun -.inbound POST.-> API
    API --> DB[(SQL Server)]
```

### Contrato do provider

```csharp
public interface IEmailProvider
{
    EmailProviderType Type { get; }

    Task<ProviderDomainResult> CreateDomainAsync(CreateDomainRequest request, CancellationToken ct);
    Task<ProviderDomainResult> VerifyDomainAsync(string domainName, CancellationToken ct);
    Task<ProviderDomainResult> GetDomainAsync(string domainName, CancellationToken ct);
    Task DeleteDomainAsync(string domainName, CancellationToken ct);

    Task<ProviderSendResult> SendAsync(SendMessageRequest request, CancellationToken ct);

    Task ConfigureInboundAsync(string domainName, string callbackUrl, CancellationToken ct);
    Task<ProviderStoredMessage> FetchStoredMessageAsync(string domainName, string storageKey, CancellationToken ct);
    bool VerifySignature(ProviderSignature signature);
}
```

`ProviderDomainResult` carrega a lista normalizada de registros DNS — é o que permite ao
Resend entrar depois sem mexer em `Application`, mesmo devolvendo um formato diferente do
Mailgun.

## Modelo multi-tenant — dois níveis

A Plataforma tem **uma conta Mailgun** e é a única a prover envio. A separação acontece em
dois níveis distintos, e confundi-los é o erro mais fácil de cometer aqui.

| Nível | Chave | Quem garante |
|-------|-------|--------------|
| Produto consumidor ([[Letmesee]], Upfy) | `TenantId`, resolvido da API key | **Esta API** |
| Cliente final do produto | `UserGroupId` (no Letmesee) | **O produto consumidor** |

A API Email enxerga o Letmesee como **um tenant só** — uma API key. Ela não conhece os
clientes do Letmesee. Quem impede o cliente A de ver o domínio do cliente B é o próprio
Letmesee, filtrando por `UserGroupId` na entidade `EmailSendingDomain`.

Quem conecta o DNS é o **cliente final**, pelo produto. É isso que permite que cada cliente
envie pelo próprio domínio usando a nossa conta Mailgun.

A credencial do provider é configuração do serviço, não dado de tenant. O modelo já nasce
com `Provider` e `ProviderAccountId` na entidade de domínio, para que credencial por tenant
seja uma evolução aditiva se algum cliente exigir conta própria.

> Como a conta Mailgun é compartilhada, um domínio mal configurado ou usado para abuso afeta
> a reputação de envio de **todos** os clientes. Daí duas regras que atravessam as issues:
> só domínio `active` envia, e o e-mail de teste vai apenas para o endereço do próprio
> usuário autenticado — nunca para destinatário arbitrário.

## Contrato de API

- Versionamento: `/api/v1`
- Autenticação: API key por consumidor no header `X-Api-Key` (mesmo modelo do
  [API SMS](../api-sms/API SMS.md)); o webhook de inbound é exceção — autentica por
  assinatura HMAC do provider
- Swagger: Swashbuckle no repositório

### Endpoints

| Método | Path | Descrição |
|--------|------|-----------|
| POST | `/api/v1/domains` | Cadastra domínio e devolve os registros DNS a publicar |
| GET | `/api/v1/domains` | Lista domínios do tenant |
| GET | `/api/v1/domains/{id}` | Detalhe + situação de cada registro DNS |
| POST | `/api/v1/domains/{id}/verify` | Reverifica os registros no provider |
| DELETE | `/api/v1/domains/{id}` | Remove o domínio |
| POST | `/api/v1/messages` | Envia mensagem |
| GET | `/api/v1/messages/{id}` | Status da mensagem enviada |
| GET | `/api/v1/messages/inbound` | Lista mensagens recebidas |
| GET | `/api/v1/messages/inbound/{id}` | Mensagem recebida com corpo e anexos |
| POST | `/api/v1/webhooks/mailgun/inbound` | Callback de inbound do Mailgun |

Detalhamento em [docs/api/api-email/](../../docs/api/api-email/).

## Banco de dados

| Database | Ownership |
|----------|-----------|
| `PlatformEmail` (SQL Server) | Este serviço é owner |

| Entidade | Papel |
|----------|-------|
| `SendingDomain` | Domínio por tenant/provider, com `State` e `ProviderDomainId` |
| `DomainDnsRecord` | Registro DNS exigido: tipo, nome, valor, prioridade, `Purpose` (sending/receiving), `IsValid`, `LastCheckedAt` |
| `OutboundMessage` | Mensagem enviada + `ProviderMessageId` (correlação com eventos) |
| `InboundMessage` | Mensagem recebida + `ProviderStorageKey`, corpo e headers |
| `InboundAttachment` | Anexo da mensagem recebida |
| `WebhookReceipt` | `token` + `timestamp` já processados — anti-replay e deduplicação |

## Dependências

### Síncronas (HTTP)

| Sistema | Propósito |
|---------|-----------|
| [[Mailgun]] | Domínios, envio, routes, mensagens armazenadas |
| [[Resend]] | Fase 2 |

### Consumidores

| Serviço | Módulo | Uso |
|---------|--------|-----|
| [[Letmesee]] (`leader`) | `Leader.Integration/Email` | Cliente `IEmailHubService`, espelhando o desenho de `Leader.Integration/SMS` |
| [[Letmesee]] (`leader`) | `Leader.Web` | Conectar domínio pelo cliente final + e-mail de teste |
| `lms-web-lovable` | Configurações | Tela de conectar domínio |
| [[Letmesee]] (`leader`) | `IEmailService` | Migração do SMTP direto — **adiada** |
| Upfy | — | Envio transacional |

Hoje o transacional do Letmesee sai por `MailKitService : IEmailService`
(`Leader.Integration/Email/Services/MailKitService.cs`), SMTP da **Hostinger**, síncrono,
com `EnableSsl = false` e sem `MessageId` para rastreio. A migração para este serviço
resolve os três problemas e é objetivo de médio prazo, não da fase 1.

## Resiliência

- Health checks: `/health` (liveness) e `/health/ready` (banco + provider)
- Timeouts: 30s em operações de domínio, 15s em envio
- Retry exponencial com jitter em `5xx`/timeout; nunca em `4xx`
- Circuit breaker por provider — Mailgun fora não pode derrubar Resend
- Webhook de inbound persiste primeiro e responde `200` rápido; processamento é assíncrono
- `406` no inbound quando a mensagem é para domínio desconhecido (evita 8h de retry do
  Mailgun)

## Observabilidade

- Logs: Serilog → [[BetterStack]], com `TenantId`, `DomainName` e `ProviderMessageId` no
  contexto
- Nunca logar corpo de mensagem nem API key

## Segurança

- Assinatura HMAC-SHA256 obrigatória no webhook, comparada em tempo constante
- Janela de 5 minutos no `timestamp` + `token` já visto rejeitado
- Secrets só por variável de ambiente / cofre — ver
  [Integração Mailgun](Integração Mailgun.md#configuração)

## Roadmap

| Fase | Escopo |
|------|--------|
| 1 | Scaffold + **cadastro e verificação de domínio (Mailgun)** |
| 2 | Envio de mensagem |
| 3 | Recebimento (routes + webhook + storage) |
| 4 | Provider Resend atrás da mesma abstração |
| 5 | Consolidação de eventos de entrega via Logs API do Mailgun |

## Relacionado

- [Integração Mailgun](Integração Mailgun.md)
- [[Mailgun]] · [[Resend]]
- [[Containers C4]]
- [API SMS](../api-sms/API SMS.md) — serviço irmão para SMS
