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
| SQL Server | ⟨DEFINIR — backup de log é diário; confirmar se há *point-in-time* dentro do dia⟩ | ⟨DEFINIR — usar o tempo do restore já validado⟩ | ⟨DEFINIR⟩ |
| Azure App Services | Sem perda de dado (stateless) | ⟨DEFINIR — tempo de redeploy⟩ | |
| MongoDB Atlas | ⟨DEFINIR — conforme tier⟩ | ⟨DEFINIR⟩ | |
| Workers / Jobs | Sem perda (filas duráveis) | ⟨DEFINIR — hoje o deploy é manual⟩ | |

## 3. Estratégia de backup

### SQL Server (on-premise) — ✅ implementado

| Item | Definição |
|---|---|
| Estratégia | **Full + log** |
| Frequência | **Diária** |
| Retenção | **30 dias** |
| Cópia offsite | Replicada para fora do ambiente físico principal |
| Restauração | **Já executada e validada com sucesso** |

Falta documentar:

- ⟨DEFINIR: destino da cópia offsite⟩
- ⟨DEFINIR: data da última validação de restore e tempo decorrido — vira o RTO real⟩
- ⟨DEFINIR: o backup é verificado automaticamente (checksum / restore de teste), ou só gerado?⟩
- ⟨DEFINIR: com backup de log diário, o *point-in-time recovery* cobre qual janela? Isso determina o RPO real e responde o cenário 3.⟩

### Bases gerenciadas

- **MongoDB Atlas** — ⟨DEFINIR: tier e modalidade de backup ativa (snapshot / contínuo); retenção conforme plano⟩
- **CloudAMQP** — filas duráveis com *ack* manual nos consumers. Mensagens não confirmadas permanecem na fila.

### Código e configuração

- Código-fonte versionado em Git (repositórios por serviço).
- ⟨DEFINIR: **secrets**. Hoje há dívida técnica de credenciais em `appsettings` — ver [ADR-004](../adr/ADR-004-secrets-management.md). Em cenário de reconstrução total, é preciso saber de onde vêm as credenciais. Este é um bloqueio real de recuperação, não apenas uma questão de segurança.⟩

## 4. Cenários de desastre e resposta

Cada cenário deve terminar em um runbook executável. Hoje [docs/runbooks/](../runbooks/) está vazio.

| # | Cenário | Probabilidade | Impacto | Resposta | Runbook |
|---|---|---|---|---|---|
| 1 | Corrupção ou perda da base SQL | Baixa | Crítico | Restaurar do backup mais recente | ⟨criar⟩ |
| 2 | Perda do ambiente físico on-premise | Muito baixa | Crítico | Restaurar da cópia offsite em novo ambiente | ⟨criar⟩ |
| 3 | Exclusão acidental de dados (erro humano) | **Média** | Alto | Restore *point-in-time* | ⟨criar⟩ |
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
| Restauração de backup em ambiente isolado | ⟨DEFINIR — sugestão: semestral⟩ | ✅ já executado, ⟨definir data⟩ | ⟨DEFINIR⟩ |
| Teste de mesa (*tabletop*) dos cenários | ⟨DEFINIR — sugestão: anual⟩ | Nunca | ⟨DEFINIR⟩ |
| Revisão deste documento | Semestral | 03/08/2026 | ⟨DEFINIR⟩ |

> [!note] Prazo de conclusão
> Para cumprir o compromisso de **Q1/2027**, o teste de mesa precisa ocorrer antes do fechamento do documento — é ele que valida se os runbooks funcionam. Deixar para o fim do prazo costuma significar entregar um plano nunca exercitado.

Registrar evidência de cada execução — é o que compliance de cliente pede.

## 7. Lacunas conhecidas

Registro honesto do que ainda não está coberto. Ter isto escrito é sinal de maturidade, não o contrário.

| Lacuna | Risco | Prioridade |
|---|---|---|
| SQL Server on-premise sem redundância/failover documentada | RTO depende inteiramente do tempo de restore | Alta |
| Runbooks inexistentes — todos marcados "(a criar)" | Recuperação depende de memória de indivíduo | Alta |
| Deploy de workers/jobs é manual | Recuperação lenta e sujeita a erro | Média |
| Secrets em `appsettings` ([ADR-004](../adr/ADR-004-secrets-management.md)) | Dificulta reconstrução de ambiente | Média |
| Teste de mesa nunca executado | Plano não validado end-to-end | Média |

## Relacionado

- [deployment.md](../architecture/deployment.md) — topologia e ambientes
- [observability.md](observability.md) — monitoramento e alertas
- [Security Index](../security/Security%20Index.md)
- [docs/runbooks/](../runbooks/) — procedimentos operacionais
