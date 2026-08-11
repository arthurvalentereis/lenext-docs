---
title: Continuidade e Recuperação de Desastres (DR/BCP)
tags: [operations, continuidade, disaster-recovery, bcp, wip]
aliases: [DR, Disaster Recovery, BCP, Plano de Continuidade]
last_reviewed: 2026-08-03
status: esqueleto — aguardando preenchimento
---

# Continuidade e Recuperação de Desastres

> [!danger] Entrega com prazo comprometido — Q1/2027
> Em agosto de 2026 a Lenext respondeu por escrito a um questionário de due diligence afirmando que os controles de continuidade "encontram-se em processo de consolidação em documento formal de Disaster Recovery e Business Continuity, **com previsão de conclusão em Q1/2027**".
>
> Este documento é essa entrega. Deixou de ser documentação desejável e passou a ter **data prometida a um cliente**, que pediu para recebê-lo quando concluído.

> [!warning] Estado atual: esqueleto
> Os controles descritos como **existentes** são reais e já foram comunicados ao cliente. Os campos marcados **⟨DEFINIR⟩** ainda não têm resposta. Não apresentar como plano concluído até que estejam preenchidos e o teste de mesa tenha sido executado.

## Por que este documento existe

Clientes corporativos com área de compliance pedem evidência formal de continuidade durante a avaliação de contratação. Backup funcionando sem documento escrito não passa em due diligence — a pergunta que se repete é *"a empresa possui plano formal de Disaster Recovery e Business Continuity?"*, e ela exige um documento, não uma afirmação.

Ver [[Due Diligence - Perguntas Frequentes]] e [[Compromissos e Pendencias]] no `lenext-marketing-docs`.

## 1. Escopo e criticidade dos sistemas

Classificação dos componentes por impacto de indisponibilidade. Base: [deployment.md](../architecture/deployment.md).

| Componente | Hospedagem | Criticidade | Impacto se indisponível |
|---|---|---|---|
| SQL Server (base principal) | On-premise | **Crítico** | Parada total — todos os serviços dependem |
| Letmesee / Leader.Web | Azure App Service | **Crítico** | Aplicação fora do ar para todos os usuários |
| API de integração | Azure App Service | **Crítico** | Integrações de cliente param |
| MongoDB Atlas | Gerenciado (SaaS) | Alto | ⟨DEFINIR: quais domínios dependem⟩ |
| RabbitMQ (CloudAMQP) | Gerenciado (SaaS) | Alto | Processamento assíncrono para; filas duráveis retêm mensagens |
| Workers / Jobs | Windows Services on-premise | Alto | Cobrança, e-mail, SMS e relatórios param |
| Portais (Vercel / Netlify) | Gerenciado (SaaS) | Médio | Estático; rebuild a partir do Git |
| Motor de crédito | Azure App Service | Alto | Análises de crédito param |

## 2. RPO e RTO por componente

**RPO** (*Recovery Point Objective*) — perda máxima aceitável de dados.
**RTO** (*Recovery Time Objective*) — tempo máximo até a retomada.

Definir o valor **real** (o que conseguimos hoje), não o desejado. Comprometer RTO que não conseguimos cumprir é pior que não ter número.

| Componente | RPO real | RTO real | Como foi medido |
|---|---|---|---|
| SQL Server | **15 minutos** | Segundos para bancos pequenos; ⟨DEFINIR para `customer` e `companies_people_analitycs`⟩ | Backup de log a cada 15 min desde 07/08/2026; restore validado em `tickets` (3s) — ver [backup-sql-server.md](backup-sql-server.md) |
| Azure App Services | Sem perda de dado (stateless) | ⟨DEFINIR — tempo de redeploy⟩ | |
| MongoDB Atlas | ⟨DEFINIR — conforme tier⟩ | ⟨DEFINIR⟩ | |
| Workers / Jobs | Sem perda (filas duráveis) | ⟨DEFINIR — hoje o deploy é manual⟩ | |

## 3. Estratégia de backup

### SQL Server (on-premise) — ✅ implementado

Detalhamento completo em **[backup-sql-server.md](backup-sql-server.md)**.

| Item | Definição |
|---|---|
| Estratégia | **Full + log** — full diário 20:30; log a cada **15 minutos** |
| Cobertura | 19 bancos de usuário + `master`, `model`, `msdb` |
| Retenção | **15 dias** (1 dia para `companies_people_analitycs`, por volume) |
| Verificação | `CHECKSUM` em todo backup + `RESTORE VERIFYONLY` automático a cada full |
| Point-in-time | Sim, granularidade de 15 minutos |
| Restauração | **Validada em 07/08/2026** — `tickets`, com `DBCC CHECKDB`, 3s |
| Cópia offsite | ⚠️ **não implementada** — ver abaixo |

> [!danger] Divergência com o que foi informado em due diligence
> A resposta enviada ao cliente em agosto/2026 afirmava **retenção de 30 dias** e **cópia replicada para fora do ambiente físico principal**. Nenhuma das duas se confirma na rotina auditada em 07/08/2026:
>
> - A retenção real é de **15 dias** (1 dia no banco maior).
> - **Não há cópia offsite.** Backups e bancos residem no mesmo disco (`C:` do LNT-BD); a linha de cópia para `\\192.168.0.200\backup\` está comentada no script desde sempre.
>
> Existe um **snapshot VSS diário às 02:35** feito por ferramenta de terceiro não identificada, que *pode* replicar para fora — mas isso não está confirmado e ninguém na equipe sabe operar o produto. Enquanto não for identificado, não pode ser contado como controle.
>
> **Ação necessária:** confirmar a ferramenta e seu destino, ou implementar a cópia offsite, e então corrigir a informação junto ao cliente. Ver [[Compromissos e Pendencias]].

### Bases gerenciadas

- **MongoDB Atlas** — ⟨DEFINIR: tier e modalidade de backup ativa (snapshot / contínuo); retenção conforme plano⟩
- **CloudAMQP** — filas duráveis com *ack* manual nos consumers. Mensagens não confirmadas permanecem na fila.

### Código e configuração

- Código-fonte versionado em Git (repositórios por serviço).
- ⟨DEFINIR: **secrets**. Hoje há dívida técnica de credenciais em `appsettings` — ver [ADR-004](../adr/ADR-004-secrets-management.md). Em cenário de reconstrução total, é preciso saber de onde vêm as credenciais. Este é um bloqueio real de recuperação, não apenas uma questão de segurança.⟩

## 4. Cenários de desastre e resposta

Cada cenário deve terminar em um runbook executável. O primeiro deles já existe.

| # | Cenário | Probabilidade | Impacto | Resposta | Runbook |
|---|---|---|---|---|---|
| 1 | Corrupção ou perda da base SQL | Baixa | Crítico | Restaurar do backup mais recente | ✅ [restore-sql-server](../runbooks/restore-sql-server.md) |
| 2 | Perda do ambiente físico on-premise | Muito baixa | Crítico | Restaurar da cópia offsite em novo ambiente | ⚠️ [cenário D](../runbooks/restore-sql-server.md#cenário-d--reconstruir-a-instância-inteira) — **bloqueado: não há cópia offsite** |
| 3 | Exclusão acidental de dados (erro humano) | **Média** | Alto | Restore *point-in-time* (janela de 15 min) | ✅ [cenários A e B](../runbooks/restore-sql-server.md#remediação) |
| 4 | Indisponibilidade de provedor cloud (Azure) | Baixa | Crítico | ⟨DEFINIR: aguardar restabelecimento ou redeploy em outra região?⟩ | ⟨criar⟩ |
| 5 | Ransomware / comprometimento | Baixa | Crítico | ⟨DEFINIR: a cópia offsite é imutável / isolada de credenciais de produção?⟩ | ⟨criar⟩ |
| 6 | Perda de worker/job on-premise | Média | Alto | Reinstalar serviço; filas retêm mensagens | ⟨criar⟩ |
| 7 | Indisponibilidade de bureau ou provedor externo | **Alta** | Médio | Operação degradada; ⟨DEFINIR: há fallback entre bureaus?⟩ | ⟨criar⟩ |

> [!note] Cenário 3 é o mais provável
> Exclusão acidental por erro humano é, na prática, o desastre mais comum em operação de software — bem mais que perda de datacenter. Vale ser o primeiro runbook a existir, e é o que determina se o backup precisa de *point-in-time recovery* ou se snapshot diário basta.

## 5. Continuidade de negócio (BCP)

Enquanto o DR trata de sistemas, o BCP trata da operação da empresa durante o incidente.

### Comunicação em crise

- **Status page** (https://status.letmesee.com.br/) — canal público, já em operação. ✅
- ⟨DEFINIR: quem tem autoridade para declarar incidente e atualizar a status page?⟩
- ⟨DEFINIR: em que momento os clientes são notificados ativamente (e-mail/WhatsApp), além da status page?⟩
- ⟨DEFINIR: modelo de comunicação pronto para incidente crítico — evita improviso sob pressão⟩

### Acionamento e responsabilidades

| Papel | Responsável | Suplente | Aciona quando |
|---|---|---|---|
| Coordenação do incidente | ⟨DEFINIR⟩ | ⟨DEFINIR⟩ | |
| Recuperação de banco | ⟨DEFINIR⟩ | ⟨DEFINIR⟩ | |
| Comunicação com cliente | ⟨DEFINIR⟩ | ⟨DEFINIR⟩ | |

> [!warning] Ponto de atenção — dependência de pessoa-chave
> Em equipe pequena, o maior risco de continuidade raramente é técnico: é a indisponibilidade da pessoa que sabe executar a recuperação. O campo "suplente" acima não é burocracia — é o teste real do plano. Se todos os suplentes forem a mesma pessoa, o plano tem um ponto único de falha humano.

### Operação em modo degradado

- ⟨DEFINIR: quais processos de negócio precisam continuar mesmo com a plataforma fora — e como?⟩
- ⟨DEFINIR: tempo máximo tolerável de parada, do ponto de vista do negócio dos clientes⟩

## 6. Testes e manutenção do plano

Plano não testado não é plano. Um documento escrito e nunca exercitado falha exatamente quando é necessário.

| Teste | Frequência | Última execução | Responsável |
|---|---|---|---|
| Restauração de backup em ambiente isolado | ⟨DEFINIR — sugestão: mensal, em rodízio de bancos⟩ | ✅ **07/08/2026** — `tickets`, CHECKDB OK, 3s. Script: `Test-RestoreBackup.ps1` | ⟨DEFINIR⟩ |
| Teste de mesa (*tabletop*) dos cenários | ⟨DEFINIR — sugestão: anual⟩ | Nunca | ⟨DEFINIR⟩ |
| Revisão deste documento | Semestral | 03/08/2026 | ⟨DEFINIR⟩ |

> [!note] Prazo de conclusão
> Para cumprir o compromisso de **Q1/2027**, o teste de mesa precisa ocorrer antes do fechamento do documento — é ele que valida se os runbooks funcionam. Deixar para o fim do prazo costuma significar entregar um plano nunca exercitado.

Registrar evidência de cada execução — é o que compliance de cliente pede.

## 7. Lacunas conhecidas

Registro honesto do que ainda não está coberto. Ter isto escrito é sinal de maturidade, não o contrário.

| Lacuna | Risco | Prioridade |
|---|---|---|
| **Backups no mesmo disco dos bancos, sem cópia offsite** | Falha de disco elimina dados **e** backups simultaneamente; cenário 2 fica sem resposta | **Alta** |
| Ferramenta do snapshot VSS (02:35) não identificada | Existe backup que a equipe não sabe restaurar; impede validar a afirmação de offsite feita ao cliente | **Alta** |
| Job de backup de log sem monitoramento externo | Cadeia pode parar sem ninguém notar — já ocorreu em 07/08/2026, detectado por acaso | Alta |
| SQL Server on-premise sem redundância/failover documentada | RTO depende inteiramente do tempo de restore | Alta |
| Runbooks dos cenários 4 a 7 ainda inexistentes | Recuperação depende de memória de indivíduo | Média |
| Deploy de workers/jobs é manual | Recuperação lenta e sujeita a erro | Média |
| Secrets em `appsettings` ([ADR-004](../adr/ADR-004-secrets-management.md)) | Dificulta reconstrução de ambiente | Média |
| Teste de mesa nunca executado | Plano não validado end-to-end | Média |

## Relacionado

- [backup-sql-server.md](backup-sql-server.md) — estratégia de backup do SQL Server, fluxo e reconstrução
- [restore-sql-server.md](../runbooks/restore-sql-server.md) — runbook de restauração
- [deployment.md](../architecture/deployment.md) — topologia e ambientes
- [observability.md](observability.md) — monitoramento e alertas
- [Security Index](../security/Security%20Index.md)
- [docs/runbooks/](../runbooks/) — procedimentos operacionais
