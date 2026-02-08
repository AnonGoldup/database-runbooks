# Backup & Recovery Procedure

## Purpose

Standardized procedures for SQL Server backup operations and database recovery scenarios. Covers full, differential, and transaction log backups, plus restore procedures for common disaster recovery situations.

## Prerequisites

- SQL Server administrative access (sysadmin or db_backupoperator role)
- Access to backup storage location
- Knowledge of RPO/RTO requirements for each database

## Backup Schedule

| Backup Type | Frequency | Retention | RPO Coverage |
|-------------|-----------|-----------|--------------|
| Full | Daily (2:00 AM) | 7 days | 24 hours |
| Differential | Every 6 hours | 3 days | 6 hours |
| Transaction Log | Every 15 minutes | 48 hours | 15 minutes |

## Backup Procedures

### Full Backup

```sql
BACKUP DATABASE [DatabaseName]
TO DISK = N'D:\Backups\DatabaseName\DatabaseName_Full_YYYYMMDD.bak'
WITH
    COMPRESSION,
    CHECKSUM,
    STATS = 10,
    FORMAT,
    INIT,
    NAME = N'DatabaseName - Full Backup';
GO

-- Verify backup integrity immediately
RESTORE VERIFYONLY
FROM DISK = N'D:\Backups\DatabaseName\DatabaseName_Full_YYYYMMDD.bak'
WITH CHECKSUM;
GO
```

### Differential Backup

```sql
BACKUP DATABASE [DatabaseName]
TO DISK = N'D:\Backups\DatabaseName\DatabaseName_Diff_YYYYMMDD_HHMM.bak'
WITH
    DIFFERENTIAL,
    COMPRESSION,
    CHECKSUM,
    STATS = 10;
GO
```

### Transaction Log Backup

```sql
BACKUP LOG [DatabaseName]
TO DISK = N'D:\Backups\DatabaseName\DatabaseName_Log_YYYYMMDD_HHMM.trn'
WITH
    COMPRESSION,
    CHECKSUM,
    STATS = 10;
GO
```

## Recovery Procedures

### Scenario 1: Full Restore (Complete Database Loss)

1. Identify the most recent full backup
2. Identify the most recent differential backup after the full
3. Identify all transaction log backups after the differential

```sql
-- Step 1: Restore full backup (NORECOVERY to allow further restores)
RESTORE DATABASE [DatabaseName]
FROM DISK = N'D:\Backups\DatabaseName\DatabaseName_Full.bak'
WITH
    NORECOVERY,
    REPLACE,
    STATS = 10;

-- Step 2: Restore differential
RESTORE DATABASE [DatabaseName]
FROM DISK = N'D:\Backups\DatabaseName\DatabaseName_Diff.bak'
WITH NORECOVERY;

-- Step 3: Restore each transaction log in sequence
RESTORE LOG [DatabaseName]
FROM DISK = N'D:\Backups\DatabaseName\DatabaseName_Log_1.trn'
WITH NORECOVERY;

RESTORE LOG [DatabaseName]
FROM DISK = N'D:\Backups\DatabaseName\DatabaseName_Log_2.trn'
WITH NORECOVERY;

-- Step 4: Final log restore with recovery
RESTORE LOG [DatabaseName]
FROM DISK = N'D:\Backups\DatabaseName\DatabaseName_Log_Final.trn'
WITH RECOVERY;
```

### Scenario 2: Point-in-Time Recovery

Use when you need to restore to a specific moment (e.g., before accidental data deletion).

```sql
-- Restore full + differential with NORECOVERY (same as above)
-- Then restore logs with STOPAT

RESTORE LOG [DatabaseName]
FROM DISK = N'D:\Backups\DatabaseName\DatabaseName_Log.trn'
WITH
    RECOVERY,
    STOPAT = '2026-01-15T14:30:00';
```

### Scenario 3: Page-Level Recovery

For isolated page corruption without full restore.

```sql
-- Identify corrupt pages
SELECT * FROM msdb.dbo.suspect_pages
WHERE database_id = DB_ID('DatabaseName');

-- Restore specific pages
RESTORE DATABASE [DatabaseName]
PAGE = '1:5678'
FROM DISK = N'D:\Backups\DatabaseName\DatabaseName_Full.bak'
WITH NORECOVERY;

-- Apply log backups and recover
BACKUP LOG [DatabaseName] TO DISK = N'D:\Backups\tail_log.trn';
RESTORE LOG [DatabaseName] FROM DISK = N'D:\Backups\tail_log.trn' WITH RECOVERY;
```

## Verification

After any restore:

1. Confirm database is ONLINE: `SELECT state_desc FROM sys.databases WHERE name = 'DatabaseName'`
2. Run DBCC CHECKDB: `DBCC CHECKDB ('DatabaseName') WITH NO_INFOMSGS`
3. Verify row counts on critical tables
4. Test application connectivity
5. Confirm transaction log backups resume

## Rollback

If a restore fails mid-process:
- The database will remain in RESTORING state
- Either continue the restore chain or drop and restart
- `DROP DATABASE [DatabaseName]` to start over if needed

## References

- Microsoft Docs: [Backup Overview](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-overview-sql-server)
- Internal: Backup storage retention policy
- Internal: RPO/RTO requirements document
