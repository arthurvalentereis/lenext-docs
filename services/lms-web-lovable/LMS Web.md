---
title: LMS Web
type: frontend
status: active
repo: lms-web-lovable
tags: [service]
last_reviewed: 2026-12-31
---

# lms-web-lovable

## Objetivo

SPA operacional principal do LMS para operadores — análise, CRM, cobrança, localização.

## Stack

| Camada | Tecnologia |
|--------|------------|
| UI | React 18, TypeScript, Vite 5 |
| Componentes | shadcn/ui, Radix, MUI, PrimeReact |
| Estado | Redux, TanStack Query |
| Real-time | SignalR |
| Deploy | Netlify |

## Repositório

`c:\Git\Lenext\04-web\lms-web-lovable`

## API

Proxy → `production.letmesee.com.br/api`

## Módulos

Análise de crédito, Localização, CRM, Cobrança, Configurações, **Inbox**

### Inbox

Rota `/Inbox`, role `Inbox`. Pastas Recebidos e Enviados via
[GET /api/UserCompany/{id}/email-messages/inbound|sent](../../docs/api/letmesee/Inbox.md).
Sem domínio conectado, atalho para `/emailDomainConfig`. WhatsApp permanece "Em breve".
Sem responder nesta fase. Leitura de enviados usa o corpo persistido na [[API Email]].
Imagens `cid:` (assinatura) viram `data:` no HTML do iframe; "Exibir imagens" só libera `http(s)` remoto.

Isolamento: [[ADR-006 Isolamento de mailbox por UserGroup]] (UserGroup + UserCompany).

### Análise de crédito: esteira do motor

O modal "Avaliação do motor de crédito" (PJ e PF) mostra o resultado em etapas, com pin por métrica. A tabela de métricas e as faixas ficam recolhidas em "Ver política completa".
Regra em `src/components/CreditAnalytics/CreditEngineExecutionSummary/metricPipeline.ts`; critérios de cor em [[Motor de Crédito]].

### Funcionários e organograma

Em Minha Organização > Funcionários e beneficiários (`/myOrganization?section=funcionarios`), o cadastro e a edição têm os campos **Responsável** e **Liderados**, e a aba **Organograma** mostra a árvore da empresa. Quem não tem vínculo aparece em "Sem responsável". Quem acessa a tela vê o organograma.
A montagem da árvore e a checagem de ciclo ficam em `src/lib/employeeHierarchy.ts`; a API repete a validação. Regras em [[identity-and-access|Identity and Access]].

No pedido de crédito, o responsável do vendedor preenche o **Coordenador de vendas**:

- ao escolher ou trocar o vendedor, na criação e na edição;
- ao abrir um pedido que já tem vendedor e está sem coordenador. O valor só é gravado quando a pessoa salva.

O campo continua editável. Se o novo vendedor não tem responsável, um coordenador escolhido à mão é mantido.
### Painel de cobrança: visão da situação

Na visão geral (`/defaultingManagment`), a engrenagem do card de situação escolhe o que os gráficos contam. A escolha fica no `localStorage`, por usuário e empresa, e usa os dados já carregados na página, sem consulta nova.

| Visão | Situação usada |
|-------|----------------|
| Cliente (padrão) | A do cliente |
| Título | A do próprio título |
| Contrato | A do título vencido há mais tempo que tenha situação; o contrato não tem situação própria |

Na visão por contrato, títulos sem contrato ficam fora da conta e o card mostra quantos são.
Regra em `src/pages/Defaulting/DefaultingManagment/components/OverviewSummaryPanel/situationRecords.ts`; domínio em [[defaulting-collections|Defaulting Collections]].

### Painel de cobrança: envio em massa por contrato

Na aba Inadimplentes, a visão por contrato permite marcar vários contratos e usar **Enviar notificação**, que abre a mesma janela de envio da visão por títulos.

- Entram só os títulos dos contratos marcados que passam nos filtros da tela. São os mesmos da coluna Títulos.
- A caixa do cabeçalho marca todas as páginas do resultado.
- A linha "Sem contrato" não pode ser marcada, porque junta títulos de clientes diferentes.
- Não há limite. Acima de 500 títulos, a tela mostra os totais e pede confirmação.
- A seleção é limpa ao fechar a barra, trocar de visão, mudar um filtro do painel ou concluir o envio. Se o envio falhar ou for cancelado, ela é mantida.

O e-mail sai por cliente e credor, não por contrato: dois contratos do mesmo cliente e credor geram um e-mail só. O envio segue pela fila [[email_sender]].
Regra em `src/pages/Defaulting/DefaultingManagment/utils/rentContractGroups.ts`.

### Ações em massa em clientes e títulos

As tabelas usam a mesma barra e a mesma janela **Alterar dados**. Só muda o que a pessoa preencher; o resto fica como está.

| Onde | Alterar dados | Outras ações |
|------|---------------|--------------|
| Gestão de clientes | Situação, tipo, responsável comercial, analista de cobrança, limite de crédito | Enviar notificação, higienizar, excluir |
| Inadimplentes por cliente | Situação de cobrança, tipo, analista de cobrança | Enviar notificação, higienizar |
| Recebíveis, inadimplentes por título e títulos na ficha do cliente | Situação, natureza, fila de cobrança | Enviar notificação, confirmar pagamento, excluir |
| Inadimplentes por contrato | Não tem | Enviar notificação |

- Nas listas de clientes, as marcações das abas Pessoa Jurídica e Pessoa Física somam.
- **Enviar notificação** por cliente leva todos os títulos em aberto. A janela avisa quantos clientes ficaram de fora por não ter título.
- A janela bloqueia título pago em fila e título vencido em fila preventiva, e mostra quais são.
- Se a ação falhar, a seleção é mantida.
- Em Recebíveis, a barra tem também o reenvio à assessoria quando há título com falha no envio.

Código em `src/components/BulkEdit`; rotas em [[Alteração em massa]].

### Ações em massa na janela da fila de cobrança

Na visão geral do painel, abrir uma fila (em Linha, Cards ou Régua) mostra os clientes, títulos e contratos dela. As três visões têm as mesmas ações em massa da aba Inadimplentes.

- Em título e contrato, a ação vale só para os títulos da fila aberta.
- Em cliente, **Alterar dados** muda o cliente em todas as filas, e **Enviar notificação** leva também os títulos em aberto que não são daquela fila. A janela avisa nos dois casos.
- Depois da ação, a janela continua aberta, com listas e totais atualizados, mesmo que a fila fique vazia.
- Trocar de visão ou de filtro, fechar a janela ou concluir a ação limpa a seleção. Trocar entre Pessoa Jurídica e Pessoa Física não limpa.

O carregamento em esqueleto da lista de filas aparece só quando ainda não há filas na tela, porque a janela fica dentro dessa lista e fecharia junto.
Código em `src/pages/Defaulting/DefaultingManagment/BillingQueueModal`.

### Fornecedores e contas a pagar

A tela `/Suppliers` tem as abas Visão geral, Fornecedores e Contas a pagar. Totais, filtros e paginação são calculados pela [API de contas a pagar](<../../docs/api/letmesee/Contas a pagar de fornecedores.md>). Pagar, incluir, editar ou excluir atualiza as abas sem recarregar a página.
As listas usam a tabela padrão (`DataTablePrimeReact`) no modo `server`: busca, ordenação e página vão para a API, e as colunas não têm menu de filtro.
A tela `/BillsToPay`, do menu Financeiro, é outra: mostra lançamentos bancários.
Código em `src/pages/SupplierManagement/Supplier/payables`; regras em [[supplier|Supplier]].

## Relacionado

- [[Letmesee]]
- [[Análise de Crédito]]
- [[API Email]]
