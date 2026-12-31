---
title: "API — Letmesee / Modelo de e-mail de cobrança"
service: letmesee
method: GET
path: /api/Manager/email-template-variables
version: v1
tags: [api, email, cobranca]
last_reviewed: 2026-12-30
---

# API: Modelo de e-mail de cobrança

O modelo define o assunto e a mensagem do e-mail de cobrança. A tela fica no [[LMS Web]], em
Configurações de Notificações, Modelo Email. O texto aceita variáveis como `{nome_cliente}`, que o
[[Letmesee]] troca pelos dados dos títulos.

Assunto e mensagem são montados em um só lugar (`InvoiceNotificationRenderer`), então o resultado é o
mesmo no envio automático, no envio manual e na prévia. O job e o worker da fila
[`email_sender`](../../events/email_sender.md) só transportam ids: não montam texto.

## Endpoints

| Método | Caminho | Descrição |
|--------|---------|-----------|
| GET | `/api/Manager/email-template-variables` | Variáveis aceitas, com nome, descrição, exemplo e onde valem |
| POST | `/api/Manager/email-template-preview` | Assunto e corpo com dados de exemplo, para a prévia da tela; não grava nem envia |
| GET | `/api/Manager/get-all-user-sending-email` | Modelos do grupo |
| POST | `/api/Manager/add-user-sending-email` | Cria um modelo |
| PUT | `/api/Manager/update-user-sending-email` | Altera um modelo |
| DELETE | `/api/Manager/remove-user-sending-email` | Desativa um modelo |

## Assunto

- Campo `subject`, opcional, com até 255 caracteres.
- Vazio: o assunto é o nome do modelo, sem troca de variáveis. É como os modelos antigos funcionam.
- Se o assunto ficar vazio depois da troca, também vale o nome do modelo.
- Sai sempre em uma linha.
- No PUT, `subject` ausente ou nulo mantém o valor gravado; texto vazio apaga.
- O histórico de envio guarda o assunto que o cliente recebeu.

## Variáveis

A lista fica em `EmailTemplateVariables`, na API. A tela usa a mesma lista no menu aberto com "/" e no
aviso de variável inexistente.

| Variável | Assunto | Com vários títulos no mesmo e-mail |
|----------|---------|------------------------------------|
| `{nome_cliente}` | Sim | Não muda |
| `{numero_contrato}` | Sim | Até três contratos, sem repetir, e "e mais N" |
| `{numero_titulo}` | Sim | Só o primeiro título |
| `{grid_titulo}` | Não | Uma linha por título |
| `{vencimento_titulo}` | Sim | O vencimento mais distante |
| `{valor_titulo}` | Sim | A soma |
| `{link_boleto}` | Sim | Só o primeiro boleto |
| `{nome_sua_empresa}` | Sim | Não muda |

Regras:

- `{numero_contrato}` é o contrato de locação ligado ao título, sem a filial. Sem contrato, fica em branco.
- `{link_boleto}` sem boleto mostra "Boleto temporariamente indisponível".
- Maiúsculas e espaços dentro das chaves são aceitos. Variável que não existe fica como foi digitada.
- Na mensagem, os valores do cadastro são escapados para HTML.

## Relacionado

- [Evento email_sender](../../events/email_sender.md)
- [Letmesee API Index](Letmesee%20API%20Index.md)
- [[Letmesee]]
