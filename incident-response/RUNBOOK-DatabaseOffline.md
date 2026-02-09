# RUNBOOK: Database Offline / Suspect / Recovery Pending

## Summary
Steps to respond when a database enters SUSPECT, RECOVERY_PENDING, or OFFLINE state. Includes assessment, recovery options, and escalation paths.

## Severity
**P1 - Critical** - Production database unavailable, all users impacted.

## Prerequisites
- SQL Server sysadmin access
- Access to backup storage
- Knowledge of database recovery model and backup schedule

## Procedure

### Step 1: Assess Database State

```sql
SELECT name, state_desc, user_access_desc, is_in_standby
FROM sys.databases
WHERE state != 0;
```

**State meanings:**
- **SUSPECT** - Database corruption detected during recovery
- **RECOVERY_PENDING** - Recovery has not started (resource issue or missing log)
- **OFFLINE** - Manually taken offline or startup failure

### Step 2: Check SQL Server Error Log

```sql
EXEC sp_readerrorlog 0, 1, NULL, NULL;
```

Look for:
- Error 824/823: I/O errors (disk failure)
- Error 9001/9002: Transaction log errors
- Error 3414: Recovery failure
- Error 5172: File header corruption

### Step 3: Resolution by State

#### SUSPECT State

1. Check for corruption scope:
```sql
-- Try to bring online in emergency mode
ALTER DATABASE [DatabaseName] SET EMERGENCY;
ALTER DATABASE [DatabaseName] SET SINGLE_USER;
DBCC CHECKDB ('DatabaseName') WITH NO_INFOMSGS, ALL_ERRORMSGS;
```

2. If corruption is limited:
```sql
-- REPAIR_ALLOW_DATA_LOSS is last resort (may lose data)
DBCC CHECKDB ('DatabaseName', REPAIR_ALLOW_DATA_LOSS);
ALTER DATABASE [DatabaseName] SET MULTI_USER;
```

3. If corruption is widespread: **Restore from backup** (see backup-recovery procedure)

#### RECOVERY_PENDING State

1. Check for missing log file:
```sql
SELECT name, physical_name, state_desc
FROM sys.master_files
WHERE database_id = DB_ID('DatabaseName');
```

2. If log file is missing but data file intact:
```sql
ALTER DATABASE [DatabaseName] SET EMERGENCY;
ALTER DATABASE [DatabaseName] SET SINGLE_USER;
DBCC CHECKDB ('DatabaseName', REPAIR_ALLOW_DATA_LOSS);
ALTER DATABASE [DatabaseName] SET MULTI_USER;
```

3. If data files missing: restore from backup.

#### OFFLINE State

1. Bring database online:
```sql
ALTER DATABASE [DatabaseName] SET ONLINE;
```

2. If it fails, check error log for the specific failure reason.

### Step 4: Post-Recovery Validation

1. Verify ONLINE: `SELECT state_desc FROM sys.databases WHERE name = 'DatabaseName'`
2. Run DBCC CHECKDB: `DBCC CHECKDB ('DatabaseName') WITH NO_INFOMSGS`
3. Verify row counts on critical tables
4. Test application connectivity
5. Verify backup jobs resume

## Escalation
- If REPAIR_ALLOW_DATA_LOSS is required, get management approval first (potential data loss)
- If hardware failure suspected, engage storage/infrastructure team
- If corruption persists after repair, contact Microsoft Support

## Rollback
- If emergency repair fails, restore from last known good backup
- Keep damaged database files for forensic analysis before overwriting
