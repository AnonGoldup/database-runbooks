# RUNBOOK: Database Corruption Detected

## Summary
Response procedure when DBCC CHECKDB reports consistency errors. Covers severity assessment, repair options, and restore-from-backup procedures.

## Severity
**P1 - Critical** - Data integrity is compromised.

## Prerequisites
- SQL Server sysadmin access
- Access to verified backup files
- Management approval for REPAIR_ALLOW_DATA_LOSS if needed

## Procedure

### Step 1: Assess Corruption Scope

```sql
-- Run DBCC CHECKDB with full error reporting
DBCC CHECKDB ('DatabaseName') WITH NO_INFOMSGS, ALL_ERRORMSGS, DATA_PURITY;
```

```sql
-- Check suspect pages table
SELECT
    database_id,
    DB_NAME(database_id) AS database_name,
    file_id,
    page_id,
    event_type,
    error_count,
    last_update_date
FROM msdb.dbo.suspect_pages
WHERE database_id = DB_ID('DatabaseName');
```

**Event type meanings:**
- 1: Error 823 or 824 (I/O error)
- 2: Bad checksum
- 3: Torn page
- 4: Restored (page was repaired)
- 5: Repaired (DBCC repaired the page)

### Step 2: Classify Severity

| Error Type | Severity | Action |
|-----------|----------|--------|
| Non-clustered index corruption only | Medium | Rebuild the index |
| Clustered index / data page | High | Page restore or full restore |
| System table corruption | Critical | Full restore required |
| Multiple objects affected | Critical | Full restore required |

### Step 3: Resolution by Severity

#### Non-Clustered Index Corruption
```sql
-- Drop and recreate the affected index
ALTER INDEX [IndexName] ON [SchemaName].[TableName] REBUILD;
```

#### Limited Data Page Corruption (few pages)
```sql
-- Page-level restore (SQL Server Enterprise only)
RESTORE DATABASE [DatabaseName]
PAGE = '1:5678, 1:5679'
FROM DISK = N'D:\Backups\DatabaseName_Full.bak'
WITH NORECOVERY;

-- Apply all subsequent log backups
RESTORE LOG [DatabaseName]
FROM DISK = N'D:\Backups\DatabaseName_Log.trn'
WITH NORECOVERY;

-- Take a tail-log backup and recover
BACKUP LOG [DatabaseName]
TO DISK = N'D:\Backups\tail_log.trn' WITH NO_TRUNCATE;

RESTORE LOG [DatabaseName]
FROM DISK = N'D:\Backups\tail_log.trn'
WITH RECOVERY;
```

#### Widespread Corruption - Full Restore
1. Take a tail-log backup (if possible):
```sql
BACKUP LOG [DatabaseName]
TO DISK = N'D:\Backups\tail_log.trn'
WITH NO_TRUNCATE, CONTINUE_AFTER_ERROR;
```

2. Restore from last known good backup (see backup-recovery-procedure.md)

#### Last Resort - Emergency Repair
Only when no backup is available. **May result in data loss.**

```sql
ALTER DATABASE [DatabaseName] SET EMERGENCY;
ALTER DATABASE [DatabaseName] SET SINGLE_USER;
DBCC CHECKDB ('DatabaseName', REPAIR_ALLOW_DATA_LOSS);
ALTER DATABASE [DatabaseName] SET MULTI_USER;
```

### Step 4: Post-Recovery

1. Run DBCC CHECKDB to confirm clean: `DBCC CHECKDB ('DatabaseName') WITH NO_INFOMSGS`
2. Take a full backup immediately
3. Verify application data integrity (row counts, key reports)
4. Investigate root cause:
   - Check disk health (SMART status, I/O errors)
   - Check memory (ECC errors)
   - Check storage controller firmware
   - Review error logs for hardware indicators

### Step 5: Root Cause Investigation

```sql
-- Check for I/O errors in error log
EXEC sp_readerrorlog 0, 1, 'Error: 823';
EXEC sp_readerrorlog 0, 1, 'Error: 824';
EXEC sp_readerrorlog 0, 1, 'I/O error';
```

## Escalation
- If hardware failure is suspected, engage infrastructure/storage team immediately
- If corruption recurs after repair, contact Microsoft Support
- If REPAIR_ALLOW_DATA_LOSS is needed, get management sign-off documenting potential data loss

## Rollback
- Keep damaged database files before overwriting (rename, do not delete)
- If restore fails, attempt repair as fallback
