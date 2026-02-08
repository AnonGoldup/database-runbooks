# SQL Server Patching Checklist

## Purpose

Step-by-step checklist for applying SQL Server cumulative updates (CUs) and service packs. Includes pre-patch validation, patching steps, post-patch verification, and rollback procedures.

## Prerequisites

- Approved change request with maintenance window
- SQL Server installer for target CU/SP
- Full database backups completed and verified
- Server administrative access (local admin + sysadmin)

## Pre-Patch (Day Before)

### Backup and Baseline

- [ ] Full backup of all user databases completed
- [ ] Full backup of system databases (master, msdb, model) completed
- [ ] Backup integrity verified (RESTORE VERIFYONLY)
- [ ] Current CU/SP version documented: `SELECT @@VERSION`
- [ ] Baseline performance metrics captured

### Environment Check

- [ ] No active long-running jobs or ETL processes
- [ ] Replication status verified and healthy
- [ ] Disk space sufficient for patch installation (minimum 6 GB free)
- [ ] All database integrity checks (DBCC CHECKDB) completed within the last 24 hours
- [ ] Current server configuration documented

```sql
-- Document current configuration
SELECT name, value, value_in_use, description
FROM sys.configurations
WHERE value != 0
ORDER BY name;

-- Document current version
SELECT @@VERSION AS CurrentVersion;
SELECT SERVERPROPERTY('ProductVersion') AS ProductVersion;
SELECT SERVERPROPERTY('ProductLevel') AS ProductLevel;
```

## Patching (During Maintenance Window)

### Pre-Patch Steps

- [ ] Notify stakeholders that maintenance window has started
- [ ] Disable SQL Agent jobs
- [ ] Disable monitoring alerts to prevent false positives
- [ ] Stop dependent application services
- [ ] Verify no active user connections (or only expected maintenance sessions)

```sql
-- Check active connections
SELECT
    DB_NAME(database_id) AS DatabaseName,
    COUNT(*) AS ActiveConnections
FROM sys.dm_exec_sessions
WHERE database_id > 4
GROUP BY database_id;
```

### Apply Patch

- [ ] Run CU/SP installer as Administrator
- [ ] Accept license terms
- [ ] Select all SQL Server instances to update
- [ ] Allow installation to complete (do not interrupt)
- [ ] Restart SQL Server service when prompted
- [ ] Restart SQL Server Agent service

### Post-Patch Verification

- [ ] Verify new version: `SELECT @@VERSION`
- [ ] Confirm all databases are ONLINE:

```sql
SELECT name, state_desc FROM sys.databases WHERE state != 0;
```

- [ ] Verify SQL Server Agent is running and jobs are enabled
- [ ] Run DBCC CHECKDB on critical databases
- [ ] Test application connectivity
- [ ] Verify replication is functioning (if applicable)
- [ ] Check error log for post-restart errors:

```sql
EXEC sp_readerrorlog 0, 1, 'Error';
```

- [ ] Re-enable monitoring alerts
- [ ] Re-enable SQL Agent jobs
- [ ] Start dependent application services
- [ ] Run a sample of critical queries to verify performance
- [ ] Compare performance metrics to baseline

## Post-Patch (Next Business Day)

- [ ] Review error logs for any new recurring errors
- [ ] Confirm backup jobs executed successfully
- [ ] Verify no performance regressions reported by users
- [ ] Update documentation with new version number
- [ ] Close change request

## Rollback Procedure

If critical issues are found after patching:

1. Stop dependent application services
2. Uninstall the cumulative update via Programs and Features
3. Restart SQL Server service
4. Verify version rolled back: `SELECT @@VERSION`
5. Restore system databases if needed (master, msdb)
6. Verify all user databases are accessible
7. Re-enable jobs and monitoring
8. Document the rollback reason

**Note:** CU rollback is supported by Microsoft. Service pack rollback may require a full reinstall.

## References

- Microsoft Docs: [SQL Server Servicing Model](https://learn.microsoft.com/en-us/sql/database-engine/install-windows/latest-updates-for-microsoft-sql-server)
- Internal: Change management process and approval workflow
