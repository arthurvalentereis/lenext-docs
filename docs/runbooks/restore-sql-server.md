---
title: "Runbook — Restaurar banco SQL Server"
severity: critical
service: "SQL Server (LNT-BD\\LENEXTSQL)"
tags: [runbook, operations, backup, sql-server, dr]
last_reviewed: 2026-08-07
---

# Runbook: Restaurar banco SQL Server

Cobre os cenários 1 e 3 de [[continuidade-e-recuperacao]]: corrupção/perda de base e exclusão acidental de dados.

Arquitetura da rotina: [backup-sql-server.md](../operations/backup-sql-server.md)

## Quando usar

- Banco corrompido, offline ou inacessível
- Exclusão ou alteração acidental de dados (`DELETE`/`UPDATE` sem `WHERE`, migração equivocada)
- Necessidade de inspecionar o estado do banco em um instante passado
- Teste periódico de recuperabilidade

## Pré-requisitos

- Acesso RDP ao servidor **LNT-BD**
- Conta com `sysadmin` na instância `LENEXTSQL`
- Espaço livre em disco equivalente ao tamanho do banco original
- Backups em `C:\Tasks\Backup-Databases\<yyyy-MM-dd>\<banco>\`

> [!danger] Nunca restaure por cima do banco de produção sem decisão explícita
> O procedimento padrão restaura para um **banco de cópia** com outro nome. Sobrescrever o banco original é uma decisão separada, tomada depois de confirmar que a cópia contém o que se espera. Restaurar por cima descarta os dados atuais de forma irreversível.

## Diagnóstico

### 1. Qual o estado do banco?

```sql
SELECT name, state_desc, recovery_model_desc, log_reuse_wait_desc
FROM sys.databases WHERE name = 'NOME_DO_BANCO';
```

### 2. Que backups existem?

```sql
SELECT TOP 20 bs.database_name, bs.type, bs.backup_finish_date,
       CAST(bs.compressed_backup_size/1024.0/1024 AS DECIMAL(10,1)) AS mb,
       bmf.physical_device_name
FROM msdb.dbo.backupset bs
JOIN msdb.dbo.backupmediafamily bmf ON bmf.media_set_id = bs.media_set_id
WHERE bs.database_name = 'NOME_DO_BANCO'
ORDER BY bs.backup_finish_date DESC;
```

`type`: `D` = full, `L` = log. No disco:

```powershell
Get-ChildItem 'C:\Tasks\Backup-Databases\*\NOME_DO_BANCO' -File |
    Sort-Object LastWriteTime -Descending | Select-Object Name, Length, LastWriteTime
```

### 3. Qual o instante alvo?

Para exclusão acidental, é o segundo **imediatamente anterior** ao comando destrutivo. Se o horário exato não for conhecido, restaure uma cópia num ponto estimado e verifique o conteúdo — repetir o processo com outro instante é barato.

## Remediação

### Cenário A — Restaurar uma cópia para inspeção (recomendado começar aqui)

O script faz tudo: localiza o full mais recente, aplica a cadeia de log, valida com `DBCC CHECKDB` e descarta a cópia ao final.

```powershell
cd C:\Tasks\Backup-Databases

# estado mais recente possivel
.\Test-RestoreBackup.ps1 -Database customer -Manter

# ponto especifico no tempo
.\Test-RestoreBackup.ps1 -Database customer -AtePonto '2026-08-07 14:32:00' -Manter
```

O `-Manter` preserva o banco como **`zz_restoretest_<banco>`** para inspeção. Sem ele, a cópia é descartada após a validação.

Confira o conteúdo antes de qualquer decisão:

```sql
SELECT s.name + '.' + t.name AS tabela, SUM(p.rows) AS linhas
FROM zz_restoretest_customer.sys.tables t
JOIN zz_restoretest_customer.sys.schemas s    ON s.schema_id = t.schema_id
JOIN zz_restoretest_customer.sys.partitions p ON p.object_id = t.object_id AND p.index_id IN (0,1)
GROUP BY s.name, t.name ORDER BY 1;
```

### Cenário B — Recuperar dados específicos

Com a cópia restaurada e validada, traga apenas o que foi perdido. É a opção **menos destrutiva** e resolve a maioria dos casos de erro humano:

```sql
INSERT INTO customer.dbo.Tabela (col1, col2, col3)
SELECT col1, col2, col3
FROM zz_restoretest_customer.dbo.Tabela t
WHERE NOT EXISTS (SELECT 1 FROM customer.dbo.Tabela p WHERE p.Id = t.Id);
```

Valide o `SELECT` isoladamente antes de executar o `INSERT`.

### Cenário C — Restaurar por cima do banco de produção

Só quando a base inteira está perdida ou corrompida. **Interrompa a aplicação antes** — restaurar com conexões ativas derruba transações em andamento.

```sql
USE master;

-- 1. tentar preservar o que ainda houver no log ativo (pode falhar se o banco estiver corrompido)
BACKUP LOG [customer] TO DISK = N'C:\Tasks\Backup-Databases\tail_customer.trn'
     WITH NORECOVERY, CHECKSUM;

-- 2. derrubar conexoes
ALTER DATABASE [customer] SET SINGLE_USER WITH ROLLBACK IMMEDIATE;

-- 3. full mais recente
RESTORE DATABASE [customer]
     FROM DISK = N'C:\Tasks\Backup-Databases\2026-08-07\customer\customer_FULL_20260807_203000.bak'
     WITH NORECOVERY, REPLACE, STATS = 10;

-- 4. cada .trn posterior, em ordem cronologica
RESTORE LOG [customer]
     FROM DISK = N'C:\Tasks\Backup-Databases\2026-08-07\customer\customer_LOG_20260807_204500.trn'
     WITH NORECOVERY;
-- ... repetir para todos ...

-- 5. opcional: parar num instante especifico
RESTORE LOG [customer]
     FROM DISK = N'...\customer_LOG_20260807_214500.trn'
     WITH NORECOVERY, STOPAT = N'2026-08-07T21:40:00';

-- 6. liberar o banco
RESTORE DATABASE [customer] WITH RECOVERY;
ALTER DATABASE [customer] SET MULTI_USER;
```

O **passo 1 (tail-log backup)** é o que preserva as transações ocorridas depois do último backup de log. Não pule: sem ele, perde-se até 15 minutos que ainda estavam recuperáveis.

Os `.trn` devem ser aplicados em ordem cronológica — os nomes (`yyyyMMdd_HHmmss`) já ordenam alfabeticamente. Erro 4305 indica lacuna na sequência; erro 4326 indica log anterior ao full, que pode ser ignorado.

### Cenário D — Reconstruir a instância inteira

Perda do servidor. Ordem obrigatória:

1. Instalar SQL Server 2022 na mesma versão e collation (`SQL_Latin1_General_CP1_CI_AS`)
2. Restaurar `master` (instância em single-user mode) — traz logins e permissões
3. Restaurar `msdb` — traz jobs do Agent e histórico de backup
4. Restaurar `model`
5. Restaurar os 19 bancos de usuário, full + logs
6. Recriar a rotina de backup conforme [backup-sql-server.md](../operations/backup-sql-server.md#reconstrução-do-zero)

> [!warning] Dependência crítica
> Se a única cópia disponível for o snapshot VSS das 02:35, **este runbook não se aplica** — aqueles backups exigem o console da ferramenta que os gerou, ainda não identificada. Ver lacuna 3 em [backup-sql-server.md](../operations/backup-sql-server.md#lacunas-conhecidas).

## Verificação pós-restore

```sql
-- 1. integridade fisica e logica
DBCC CHECKDB ([customer]) WITH NO_INFOMSGS, ALL_ERRORMSGS;

-- 2. banco online e acessivel
SELECT name, state_desc, recovery_model_desc FROM sys.databases WHERE name = 'customer';

-- 3. dados presentes
SELECT COUNT(*) FROM customer.sys.tables;
```

Depois: subir a aplicação, validar login e uma operação de escrita, e **forçar um full backup imediato** — um banco restaurado inicia uma nova cadeia de log.

```sql
BACKUP DATABASE [customer]
     TO DISK = N'C:\Tasks\Backup-Databases\pos-restore-customer.bak'
     WITH COMPRESSION, CHECKSUM, INIT;
```

## Limpeza

```sql
ALTER DATABASE zz_restoretest_customer SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
DROP DATABASE zz_restoretest_customer;
```

```powershell
Remove-Item 'C:\Tasks\Backup-Databases\_restore-test\*' -Force
```

## Escalação

| Nível | Contato | Quando |
|---|---|---|
| L1 | ⟨DEFINIR⟩ | qualquer restore em produção |
| L2 | ⟨DEFINIR⟩ | cenários C e D, ou perda de dados confirmada |

> [!warning] Suplente é o teste real do plano
> Ver [[continuidade-e-recuperacao]], seção "Acionamento e responsabilidades". Se todos os níveis apontarem para a mesma pessoa, o plano tem ponto único de falha humano.

## Pós-incidente

- [ ] Registrar data, banco, cenário e tempo decorrido na tabela de execuções de [backup-sql-server.md](../operations/backup-sql-server.md#execuções-registradas)
- [ ] Atualizar o RTO real em [[continuidade-e-recuperacao]] com o tempo medido
- [ ] Post mortem se houve perda de dados ou indisponibilidade percebida pelo cliente
- [ ] Atualizar este runbook se algum passo divergiu do documentado

## Relacionado

- [backup-sql-server.md](../operations/backup-sql-server.md)
- [continuidade-e-recuperacao.md](../operations/continuidade-e-recuperacao.md)
- [[SQL Server]]
