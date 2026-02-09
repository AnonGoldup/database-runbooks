# RUNBOOK: Disk Space Critical

## Summary
Triage and resolution steps when database disk space reaches critical levels. Covers identifying the largest consumers, emergency space recovery, and root cause analysis.

## Severity
**P2 - High** - Database growth will halt when disk is full, causing application errors.

## Prerequisites
- SQL Server sysadmin access
- OS-level access to check disk space
- Knowledge of backup schedule and recovery model

## Procedure

### Step 1: Assess Current Disk Usage

```sql
-- Database file sizes and free space
SELECT
    DB_NAME(database_id) AS DatabaseName,
    name AS FileName,
    type_desc,
    CAST(size * 8.0 / 1024 AS DECIMAL(10,2)) AS SizeMB,
    CAST(FILEPROPERTY(name, 'SpaceUsed') * 8.0 / 1024 AS DECIMAL(10,2)) AS UsedMB,
    CAST((size - FILEPROPERTY(name, 'SpaceUsed')) * 8.0 / 1024 AS DECIMAL(10,2)) AS FreeMB,
    physical_name
FROM sys.database_files
ORDER BY size DESC;
```

```sql
-- Volume-level disk space
SELECT DISTINCT
    vs.volume_mount_point,
    CAST(vs.total_bytes / 1073741824.0 AS DECIMAL(10,2)) AS TotalGB,
    CAST(vs.available_bytes / 1073741824.0 AS DECIMAL(10,2)) AS FreeGB,
    CAST((vs.total_bytes - vs.available_bytes) * 100.0 / vs.total_bytes AS DECIMAL(5,1)) AS PctUsed
FROM sys.master_files mf
CROSS APPLY sys.dm_os_volume_stats(mf.database_id, mf.file_id) vs;
```

### Step 2: Identify the Cause

**Check for transaction log bloat:**
```sql
SELECT
    name,
    recovery_model_desc,
    log_reuse_wait_desc  -- Shows WHY log cannot be reused
FROM sys.databases
WHERE database_id > 4;
```

Common log_reuse_wait reasons:
- **LOG_BACKUP** - Take a log backup immediately
- **ACTIVE_TRANSACTION** - Long-running transaction holding log space
- **REPLICATION** - Replication reader behind

**Check for large tables:**
```sql
SELECT TOP 10
    s.name + '.' + t.name AS TableName,
    SUM(ps.reserved_page_count) * 8 / 1024 AS SizeMB,
    SUM(ps.row_count) AS RowCount
FROM sys.tables t
INNER JOIN sys.schemas s ON t.schema_id = s.schema_id
INNER JOIN sys.dm_db_partition_stats ps ON t.object_id = ps.object_id
GROUP BY s.name, t.name
ORDER BY SUM(ps.reserved_page_count) DESC;
```

### Step 3: Emergency Space Recovery

**Option A: Back up and truncate transaction log**
```sql
-- Take a log backup first
BACKUP LOG [DatabaseName] TO DISK = N'D:\Backups\DatabaseName_Log_Emergency.trn';

-- Shrink the log file (only after log backup)
DBCC SHRINKFILE (N'DatabaseName_Log', 1024);  -- Target 1GB
```

**Option B: Remove old backup files**
- Check backup retention and delete expired files from disk

**Option C: Extend database files to another drive**
```sql
ALTER DATABASE [DatabaseName]
ADD FILE (
    NAME = N'DatabaseName_Data2',
    FILENAME = N'E:\SQLData\DatabaseName_Data2.ndf',
    SIZE = 10240MB,
    FILEGROWTH = 1024MB
);
```

### Step 4: Root Cause Analysis

1. Was this unexpected growth? Check recent large data loads or index rebuilds
2. Is auto-growth configured with percentage growth? Change to fixed MB
3. Are log backups running frequently enough?
4. Is there a long-running transaction preventing log reuse?

### Step 5: Prevention

- Set up disk space monitoring alerts at 80% and 90%
- Review auto-growth settings (use fixed MB, not percentage)
- Ensure log backups run every 15-30 minutes for FULL recovery model databases
- Track growth trends with Storage-Monitoring.sql

## Escalation
- If no disk space can be recovered, engage infrastructure team for additional storage
- If a long-running transaction is the cause, coordinate with application team before killing

## Rollback
- Shrink operations: cannot be undone, but file will grow again as needed
- Added data files: can be removed if emptied first with DBCC SHRINKFILE EMPTYFILE
