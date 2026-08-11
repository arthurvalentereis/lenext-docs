---
title: Backup e Recuperação — SQL Server
tags: [operations, backup, sql-server, dr]
aliases: [Backup SQL Server, Estratégia de Backup, backupdb]
last_reviewed: 2026-08-07
---

# Backup e Recuperação — SQL Server

Rotina de backup da instância `LNT-BD\LENEXTSQL`, que hospeda todos os bancos transacionais da plataforma. Este documento descreve o fluxo em operação, a configuração do SQL Server que o sustenta e o procedimento para reconstruir tudo em outro ambiente.

Para restaurar um banco, use o runbook [restore-sql-server.md](../runbooks/restore-sql-server.md).

## Resumo

| Item | Valor |
|---|---|
| Instância | `LNT-BD\LENEXTSQL` — SQL Server 2022 (16.0.1000.6) Developer Edition |
| Bancos protegidos | 19 de usuário + `master`, `model`, `msdb` |
| Recovery model | **FULL** em todos (inclusive `model`) |
| Full backup | diário, 20:30, via Task Scheduler |
| Log backup | **a cada 15 minutos**, via SQL Server Agent |
| **RPO** | **15 minutos** |
| **RTO** | segundos a minutos por banco (ver [restore-sql-server.md](../runbooks/restore-sql-server.md)) |
| Retenção | 15 dias (1 dia para `companies_people_analitycs`) |
| Destino | `C:\Tasks\Backup-Databases` — **mesmo disco dos bancos** |
| Cópia offsite | ⚠️ **não implementada** — ver [Lacunas](#lacunas-conhecidas) |

## Fluxo

```mermaid
flowchart TB
    subgraph agenda [Agendadores]
        TS["Task Scheduler (Windows)<br/>diario 20:30"]
        AG["SQL Server Agent<br/>a cada 15 min"]
        VSS["Ferramenta VSS de terceiro<br/>diario ~02:35<br/>NAO IDENTIFICADA"]
    end

    subgraph exec [Execucao]
        BAT["backupdb.bat"]
        PROC["master.dbo.usp_BackupTransactionLogs"]
    end

    SQL[("SQL Server 2022 Developer<br/>LNT-BD / LENEXTSQL<br/>19 bancos + master, model, msdb")]

    subgraph disco ["Disco local C:/Tasks/Backup-Databases"]
        FULL["yyyy-MM-dd / banco /<br/>banco_FULL_stamp.bak"]
        LOG["yyyy-MM-dd / banco /<br/>banco_LOG_stamp.trn"]
    end

    LIMPA["Limpar-Backups.ps1<br/>retencao 15d (1d p/ analitycs)"]
    HB["BetterStack heartbeat"]
    TESTE["Test-RestoreBackup.ps1<br/>execucao manual"]
    OFF["Copia offsite<br/>NAO IMPLEMENTADA"]

    TS --> BAT
    BAT -->|"1. BACKUP DATABASE<br/>COPY_ONLY, COMPRESSION, CHECKSUM, INIT"| SQL
    SQL --> FULL
    BAT -->|"2. RESTORE VERIFYONLY WITH CHECKSUM"| SQL
    BAT -->|"3. so se 22/22 OK"| LIMPA
    BAT -->|"4. so se 22/22 OK"| HB

    AG --> PROC
    PROC -->|"BACKUP LOG<br/>COMPRESSION, CHECKSUM"| SQL
    SQL --> LOG

    VSS -.->|"snapshot VDI, device_type 7<br/>destino desconhecido"| SQL

    FULL --> TESTE
    LOG --> TESTE

    FULL -.-> OFF
    LOG -.-> OFF

    classDef gap fill:#fee,stroke:#c00,stroke-width:2px;
    class OFF,VSS gap;
```

Arquivo reutilizável: [backup-sql-server-flow.mmd](../diagrams/backup-sql-server-flow.mmd)

## Componentes

Todos os artefatos vivem em `C:\Tasks\Backup-Databases\` no servidor **LNT-BD**.

| Artefato | Tipo | Dispara | Função |
|---|---|---|---|
| `backupdb.bat` | Batch | Task Scheduler, 20:30 | full dos 22 bancos, verificação e heartbeat |
| `Limpar-Backups.ps1` | PowerShell | chamado pelo `.bat` | retenção por banco |
| `Test-RestoreBackup.ps1` | PowerShell | manual | teste de restauração |
| `usp_BackupTransactionLogs` | Procedure (`master`) | job do Agent | `BACKUP LOG` |
| Job `Backup - Transaction Logs` | SQL Agent | a cada 15 min | executa a procedure |

### 1. Full backup — `backupdb.bat`

Executado pelo Task Scheduler às 20:30. Para cada um dos 22 bancos:

1. `BACKUP DATABASE ... WITH COPY_ONLY, COMPRESSION, CHECKSUM, INIT`
2. `RESTORE VERIFYONLY ... WITH CHECKSUM` — falha aqui aborta o banco e conta como erro
3. Grava em `<RAIZ>\<yyyy-MM-dd>\<banco>\<banco>_FULL_<yyyyMMdd_HHmmss>.bak`

No fim, **somente se os 22 terminarem sem erro**, chama `Limpar-Backups.ps1` e pinga o heartbeat do BetterStack. Qualquer falha resulta em `exit /b 1`, sem limpeza e sem heartbeat — o monitor fica vermelho.

Notas de configuração:

- `COPY_ONLY` evita deslocar a base de backups diferenciais de qualquer ferramenta externa. A instância não usa diferenciais hoje.
- Bancos de sistema são gravados **sem** `COPY_ONLY`.
- `USAR_7Z=0` — a compressão nativa do SQL Server já reduz 4–10x; recomprimir custava ~98s no banco maior sem ganho relevante.
- Autenticação Windows (`sqlcmd -E`). A senha em texto puro foi removida do script.
- Log de execução em `_exec-logs\backup_<stamp>.log`, retenção de 30 dias.

### 2. Log backup — job do SQL Agent

Job **`Backup - Transaction Logs`**, passo único chamando `EXEC master.dbo.usp_BackupTransactionLogs;`, agendado a cada 15 minutos.

A procedure descobre os bancos dinamicamente:

```sql
WHERE d.database_id       <> 2      -- nunca tempdb
  AND d.recovery_model     = 1      -- somente FULL
  AND d.state              = 0      -- somente ONLINE
  AND d.is_in_standby      = 0
  AND d.source_database_id IS NULL  -- ignora snapshots de banco
  AND EXISTS (SELECT 1 FROM msdb.dbo.backupset b
              WHERE b.database_name = d.name AND b.type = 'D')
```

Consequência importante: **banco novo entra na rotina sozinho**, porque o `model` está em FULL e todo banco nasce herdando isso. Não há lista fixa a manter.

Cada falha individual é registrada no log de erros do SQL Server via `RAISERROR ... WITH LOG`, e ao final um `RAISERROR` severidade 16 faz o job inteiro falhar se houve qualquer erro.

### 3. Snapshot VSS — ferramenta de terceiro ⚠️

Existe um terceiro mecanismo, **anterior a esta rotina e não gerenciado pela equipe de desenvolvimento**:

| Característica | Valor |
|---|---|
| Horário | ~02:35 diário |
| Executa como | `NT AUTHORITY\SYSTEM` |
| `device_type` | 7 (virtual device / VDI) |
| `is_snapshot` | 1 |
| Cobertura | 22 bancos, incluindo os de sistema |
| Destino | **desconhecido** |
| Ferramenta | **não identificada** (Veeam, Acronis ou similar) |

Ele cobre todos os bancos e é `is_copy_only = 0`. **Não trunca o log de transações** — snapshot VSS nunca substitui `BACKUP LOG` em recovery model FULL.

> [!warning] Dependência não mapeada
> Os backups gerados por essa ferramenta **não são restauráveis por T-SQL** — exigem o console do produto que os criou. Enquanto ninguém identificar qual é e quem o administra, ele não pode ser contado como parte do plano de recuperação. Identificar essa ferramenta é pré-requisito para responder o cenário 2 do [[continuidade-e-recuperacao]].

## Estrutura de pastas

```
C:\Tasks\Backup-Databases\
├── 2026-08-07\
│   ├── customer\
│   │   ├── customer_FULL_20260807_203000.bak
│   │   ├── customer_LOG_20260807_204500.trn
│   │   └── customer_LOG_20260807_210000.trn
│   └── companies_people_analitycs\
├── 2026-08-06\
├── _exec-logs\              log de execucao dos scripts
├── _restore-test\           area temporaria do teste de restore
├── backupdb.bat
├── Limpar-Backups.ps1
└── Test-RestoreBackup.ps1
```

Data primeiro, banco depois. `.bak` e `.trn` ficam **na mesma pasta** de propósito: são uma unidade de recuperação única — um full sem seus logs só restaura até o instante do full, e logs sem o full são inúteis. Guardar juntos garante que sejam copiados, arquivados e expurgados juntos.

O custo dessa escolha é que uma recuperação *point-in-time* atravessa duas pastas de data (o full de ontem + os logs de hoje). O `Test-RestoreBackup.ps1` resolve isso automaticamente.

## Retenção

Aplicada por `Limpar-Backups.ps1`, que remove a pasta `<data>\<banco>` inteira — levando `.bak` e `.trn` juntos.

| Banco | Retenção | Motivo |
|---|---|---|
| `companies_people_analitycs` | 1 dia | 25,6 GB de origem / 6,7 GB comprimido |
| Todos os demais | 15 dias | ~300 MB/dia somados |

**Guarda de segurança:** o parâmetro `-MinimoCopias` (padrão `1`) impede que o conjunto mais recente de cada banco seja removido, por mais antigo que seja. Sem isso, um job de backup parado por semanas faria a retenção esvaziar o repositório justamente quando ele fosse necessário.

Consumo estabilizado: **~13 GB**.

## Validação

Três níveis, com custos e garantias diferentes:

| Nível | O que prova | Quando roda |
|---|---|---|
| `WITH CHECKSUM` | páginas íntegras na leitura | todo backup |
| `RESTORE VERIFYONLY WITH CHECKSUM` | arquivo legível e íntegro | todo full, automático |
| **Restore real + `DBCC CHECKDB`** | **o backup vira um banco funcional** | manual, `Test-RestoreBackup.ps1` |

Só o terceiro prova recuperabilidade de fato. O script restaura como `zz_restoretest_<banco>`, roda `DBCC CHECKDB`, confere contagem de tabelas e linhas, e descarta o banco no `finally` — inclusive em caso de erro.

```powershell
# teste completo (full + cadeia de log)
.\Test-RestoreBackup.ps1 -Database customer

# somente o full, mais rapido
.\Test-RestoreBackup.ps1 -Database customer -SemLogs

# point-in-time
.\Test-RestoreBackup.ps1 -Database customer -AtePonto '2026-08-07 22:30:00'

# manter o banco restaurado para inspecao manual
.\Test-RestoreBackup.ps1 -Database tickets -Manter
```

### Execuções registradas

| Data | Banco | Resultado | Tempo |
|---|---|---|---|
| 2026-08-07 | `tickets` | ✅ restaurável — CHECKDB OK, 5 tabelas / 24 linhas | 3s |

> [!todo] Pendente
> Validar `customer` **com cadeia de log** e `companies_people_analitycs` (25 GB). São eles que definem o RTO real da instância.

## Monitoramento

| O que | Como | Estado |
|---|---|---|
| Full backup | heartbeat BetterStack, disparado só com 22/22 OK | ✅ |
| Log backup | histórico do SQL Agent (`msdb.dbo.sysjobhistory`) | ⚠️ sem alerta externo |
| Saúde da cadeia | query abaixo | ⚠️ manual |

Query de saúde — **zero linhas significa tudo certo**:

```sql
SELECT d.name,
       d.recovery_model_desc,
       d.log_reuse_wait_desc,
       DATEDIFF(MINUTE, MAX(b.backup_finish_date), GETDATE()) AS min_sem_log_backup
FROM sys.databases d
LEFT JOIN msdb.dbo.backupset b ON b.database_name = d.name AND b.type = 'L'
WHERE d.database_id > 4 AND d.recovery_model = 1
GROUP BY d.name, d.recovery_model_desc, d.log_reuse_wait_desc
HAVING DATEDIFF(MINUTE, MAX(b.backup_finish_date), GETDATE()) > 60
    OR MAX(b.backup_finish_date) IS NULL;
```

Qualquer linha retornada indica cadeia interrompida — e log de transação voltando a crescer sem limite.

## Configuração do SQL Server

Esta seção existe para que o ambiente possa ser reproduzido em outro servidor sem arqueologia.

### Recovery model

Todos os bancos de usuário e o `model` em **FULL**. O `master` é sempre SIMPLE por design do produto; o `msdb` fica em SIMPLE (padrão, adequado).

O `model` em FULL é intencional: é o template de todo banco novo, o que faz a política se propagar sozinha e mantém a descoberta automática da procedure funcionando.

### Arquivos de log

Dimensionados conforme a carga de escrita observada, com **crescimento fixo em MB** — nunca percentual, que é o que produz crescimento em progressão geométrica.

| Banco | `SIZE` inicial | `FILEGROWTH` |
|---|---|---|
| `customer` | 4096 MB | 512 MB |
| `credit_analytics`, `companies_people_analitycs` | 2048 MB | 512 MB |
| `identity`, `hangfire_nomus` | 1024 MB | 512 MB |
| Demais (14 bancos) | 512 MB | 512 MB |

`MAXSIZE` não é definido — o teto efetivo é o limite arquitetural de 2 TB por arquivo de log. Definir `MAXSIZE` é perigoso: ao atingi-lo o banco para de aceitar escritas com erro 9002.

> [!note] Superdimensionamento proposital
> Com backup de log a cada 15 minutos, o uso real fica em torno de **1,5% do alocado**. Os tamanhos acima têm folga deliberada para absorver picos e eventual manutenção de índices. Antes de reduzir, medir `DBCC SQLPERF(LOGSPACE)` em horário de movimento, não à noite.

### Permissões

| Conta | Necessita |
|---|---|
| Conta de serviço do SQL Server | escrita em `C:\Tasks\Backup-Databases` — **é ela que grava os arquivos**, não a do Agent |
| Conta do Task Scheduler | executar `sqlcmd -E`; `db_backupoperator` ou sysadmin |
| Conta do SQL Agent | executar a procedure em `master` |
| `user_developer` | `SQLAgentOperatorRole` em `msdb` para ver e operar o job pelo SSMS |

## Reconstrução do zero

Ordem para reproduzir a rotina completa em um servidor novo ou após reinstalação.

**1. Estrutura de pastas e scripts**

Criar `C:\Tasks\Backup-Databases` e copiar `backupdb.bat`, `Limpar-Backups.ps1` e `Test-RestoreBackup.ps1`. Ajustar no `.bat` as variáveis `SQLHOST`, `RAIZ` e `HEARTBEAT`.

**2. Recovery model e base da cadeia**

Cada banco fica em *pseudo-simple* (log ainda se auto-trunca, `BACKUP LOG` falha com erro 4214) até receber um full backup **sem** `COPY_ONLY`. Os dois passos são inseparáveis:

```sql
USE master;
SET NOCOUNT ON;

DECLARE @db SYSNAME, @sql NVARCHAR(MAX), @stamp CHAR(15) = FORMAT(GETDATE(),'yyyyMMdd_HHmmss');
EXEC master.sys.xp_create_subdir N'C:\Tasks\Backup-Databases\base';

DECLARE c CURSOR LOCAL FAST_FORWARD FOR
    SELECT name FROM sys.databases
    WHERE (database_id > 4 OR name = N'model') AND state = 0 AND source_database_id IS NULL;

OPEN c; FETCH NEXT FROM c INTO @db;
WHILE @@FETCH_STATUS = 0
BEGIN
    SET @sql = N'ALTER DATABASE ' + QUOTENAME(@db) + N' SET RECOVERY FULL;';
    EXEC sp_executesql @sql;

    SET @sql = N'BACKUP DATABASE ' + QUOTENAME(@db) +
               N' TO DISK = N''C:\Tasks\Backup-Databases\base\' + @db + N'_base_' + @stamp +
               N'.bak'' WITH COMPRESSION, CHECKSUM, INIT;';
    EXEC sp_executesql @sql;

    FETCH NEXT FROM c INTO @db;
END
CLOSE c; DEALLOCATE c;
```

**3. Dimensionar os arquivos de log**

```sql
ALTER DATABASE customer MODIFY FILE (NAME = N'customer_log', SIZE = 4096MB, FILEGROWTH = 512MB);
-- repetir conforme a tabela da secao anterior
```

**4. Criar a procedure**

`master.dbo.usp_BackupTransactionLogs` — código-fonte versionado junto aos scripts em `C:\Tasks\Backup-Databases`.

**5. Criar o job do Agent**

```sql
USE msdb;
EXEC dbo.sp_add_job @job_name = N'Backup - Transaction Logs', @enabled = 1,
     @owner_login_name = N'sa';
EXEC dbo.sp_add_jobstep @job_name = N'Backup - Transaction Logs',
     @step_name = N'Executar BACKUP LOG', @subsystem = N'TSQL', @database_name = N'master',
     @command = N'EXEC master.dbo.usp_BackupTransactionLogs;',
     @retry_attempts = 2, @retry_interval = 1, @on_success_action = 1, @on_fail_action = 2;
EXEC dbo.sp_add_schedule @schedule_name = N'A cada 15 minutos',
     @freq_type = 4, @freq_interval = 1, @freq_subday_type = 4, @freq_subday_interval = 15,
     @active_start_time = 000000;
EXEC dbo.sp_attach_schedule @job_name = N'Backup - Transaction Logs',
     @schedule_name = N'A cada 15 minutos';
EXEC dbo.sp_add_jobserver @job_name = N'Backup - Transaction Logs', @server_name = N'(local)';
```

Confirmar que o serviço do Agent está `Running` / `Automatic` — sem ele o job é criado mas nunca executa.

**6. Criar a task do Windows**

Executar `backupdb.bat` diariamente às 20:30, sob conta com as permissões da seção anterior.

**7. Validar**

```sql
EXEC msdb.dbo.sp_start_job N'Backup - Transaction Logs';
```

Rodar o `.bat` manualmente uma vez, conferir `_exec-logs`, e executar `Test-RestoreBackup.ps1` em pelo menos um banco.

## Lacunas conhecidas

| # | Lacuna | Risco | Prioridade |
|---|---|---|---|
| 1 | **Sem cópia offsite** — backups e bancos no mesmo disco (`C:` do LNT-BD) | Falha de disco elimina dados **e** backups simultaneamente | **Alta** |
| 2 | Job de log sem monitoramento externo | Cadeia pode parar sem ninguém notar; log volta a crescer | **Alta** |
| 3 | Ferramenta do snapshot VSS não identificada | Backup existente e não restaurável pela equipe | Média |
| 4 | Restore validado só em banco pequeno | RTO real dos bancos grandes é desconhecido | Média |
| 5 | Instância `LENEXTSQLDEV` nunca auditada | Pode ter o mesmo problema já corrigido aqui | Baixa |
| 6 | Developer Edition em produção | Licenciamento — Developer é restrita a dev/teste | A definir com o negócio |
| 7 | Pasta legada `logs\` ainda existe | Confusão com `_exec-logs\` | Baixa |

A lacuna 1 é a única em que **nada do que foi construído ajuda**. Mitigação prevista: `robocopy` da pasta do dia para `\\192.168.0.200\backup\`, adicionado ao final do `.bat` com verificação de erro — a estrutura por data existe justamente para tornar essa cópia trivial.

## Histórico

### 2026-08-07 — correção estrutural

Estado encontrado e o que mudou:

| | Antes | Depois |
|---|---|---|
| Log em disco | **71,7 GB** (`customer_log` sozinho com 58,5 GB) | 17,0 GB |
| Causa | 19 bancos em FULL, **nenhum `BACKUP LOG` desde 2023** | log backup a cada 15 min |
| Bancos com backup | 13 de 19 | 22 (19 + sistema) |
| Sem backup algum | `companies_people_analitycs` (25 GB), `hangfire_nomus`, `tickets`, `partner_integrations`, `identity_debt_collection_agency`, `identity_user_erp_provider` | — |
| Crescimento de arquivo | percentual | fixo, 512 MB |
| Detecção de falha | heartbeat disparava sempre, mesmo com erro | `exit /b 1`, heartbeat condicional |
| Verificação | nenhuma | `CHECKSUM` + `VERIFYONLY` |
| Restore | nunca testado | validado em `tickets` |

O `customer_log` acumulava **três anos** de transações sem truncamento: full backup não trunca log em recovery model FULL, apenas `BACKUP LOG` o faz. A instância pagava todo o custo do FULL sem obter nenhum dos benefícios — sem cadeia de log, FULL e SIMPLE oferecem exatamente a mesma capacidade de recuperação.

Evidência de falha silenciosa: não existe backup de **29/07/2026** no histórico. O `.bat` antigo falhou naquela noite, apagou nada e pingou o heartbeat mesmo assim.

## Relacionado

- [restore-sql-server.md](../runbooks/restore-sql-server.md) — runbook de restauração
- [continuidade-e-recuperacao.md](continuidade-e-recuperacao.md) — DR/BCP
- [observability.md](observability.md) — monitoramento
- [[SQL Server]] — conceito e mapa de bancos
- [[BetterStack]]
