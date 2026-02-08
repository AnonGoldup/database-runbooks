# Database Incident Response

## Purpose

Structured response procedures for SQL Server database incidents. Covers initial assessment, classification, resolution steps, and post-incident documentation.

## Prerequisites

- SQL Server administrative access
- Access to monitoring dashboards (Prometheus/Grafana)
- Knowledge of application dependencies

## Severity Classification

| Severity | Description | Response Time | Examples |
|----------|-------------|---------------|----------|
| P1 - Critical | Production database down, all users impacted | Immediate | Server crash, corruption, connectivity loss |
| P2 - High | Major degradation, significant user impact | 30 minutes | Severe blocking, replication failure, backup failure |
| P3 - Medium | Partial degradation, limited impact | 2 hours | Slow queries, disk space warnings, job failures |
| P4 - Low | Minor issue, no user impact | Next business day | Maintenance warnings, non-critical alerts |

## Initial Assessment (First 5 Minutes)

### Step 1: Confirm the Incident

```sql
-- Check database accessibility
SELECT name, state_desc, user_access_desc
FROM sys.databases
WHERE state != 0 OR user_access != 0;

-- Check for blocking
SELECT
    blocked.session_id AS BlockedSPID,
    blocked.blocking_session_id AS BlockingSPID,
    blocked.wait_time / 1000 AS WaitSec,
    blocked.wait_type
FROM sys.dm_exec_requests blocked
WHERE blocked.blocking_session_id > 0;
```

### Step 2: Check Server Health

```sql
-- CPU and memory pressure
SELECT
    record_id,
    SQLProcessUtilization AS SQL_CPU,
    SystemIdle,
    100 - SystemIdle - SQLProcessUtilization AS Other_CPU
FROM (
    SELECT
        record.value('(./Record/@id)[1]', 'int') AS record_id,
        record.value('(./Record/SchedulerMonitorEvent/SystemHealth/SystemIdle)[1]', 'int') AS SystemIdle,
        record.value('(./Record/SchedulerMonitorEvent/SystemHealth/ProcessUtilization)[1]', 'int') AS SQLProcessUtilization
    FROM (
        SELECT CAST(record AS XML) AS record
        FROM sys.dm_os_ring_buffers
        WHERE ring_buffer_type = N'RING_BUFFER_SCHEDULER_MONITOR'
    ) AS t
) AS cpu
ORDER BY record_id DESC;

-- Memory status
SELECT
    total_physical_memory_kb / 1024 AS TotalMemMB,
    available_physical_memory_kb / 1024 AS AvailMemMB,
    system_memory_state_desc
FROM sys.dm_os_sys_memory;
```

### Step 3: Check Error Log

```sql
-- Recent errors
EXEC sp_readerrorlog 0, 1, 'Error', NULL, DATEADD(HOUR, -1, GETDATE()), NULL;

-- Severity 17+ errors (resource and higher)
EXEC sp_readerrorlog 0, 1, 'Severity: 17';
EXEC sp_readerrorlog 0, 1, 'Severity: 20';
EXEC sp_readerrorlog 0, 1, 'Severity: 24';
```

## Resolution Procedures by Incident Type

### Connectivity Failure

1. Verify SQL Server service is running: `Get-Service MSSQLSERVER`
2. Check SQL Server error log for startup failures
3. Verify network connectivity: `Test-NetConnection -ComputerName SERVER -Port 1433`
4. Check if max connections reached: `SELECT COUNT(*) FROM sys.dm_exec_sessions`
5. Restart SQL Server service as last resort

### Severe Blocking

1. Identify the head blocker:
```sql
SELECT session_id, blocking_session_id, wait_type, wait_time
FROM sys.dm_exec_requests WHERE blocking_session_id > 0;
```
2. Check what the blocker is doing
3. Contact the application owner if it's an application query
4. Kill the blocking session only as a last resort: `KILL [session_id]`
5. Investigate root cause (missing indexes, long transactions, lock escalation)

### Database Corruption

1. Run DBCC CHECKDB to assess scope:
```sql
DBCC CHECKDB ('DatabaseName') WITH NO_INFOMSGS, ALL_ERRORMSGS;
```
2. Check suspect_pages table: `SELECT * FROM msdb.dbo.suspect_pages`
3. If limited corruption: attempt page-level restore
4. If widespread: restore from last known good backup
5. Report corruption to Microsoft if hardware-related

### Disk Space Critical

1. Check current usage:
```sql
SELECT name, size * 8 / 1024 AS SizeMB,
       FILEPROPERTY(name, 'SpaceUsed') * 8 / 1024 AS UsedMB
FROM sys.database_files;
```
2. Shrink transaction log if recovery model allows (after log backup)
3. Remove old backup files
4. Add disk space or extend data files
5. Investigate unexpected growth (large transactions, index rebuilds)

### Replication/Failover Issues

1. Check replication status and latency
2. Verify network connectivity between nodes
3. Check for data synchronization delays
4. Reinitialize replication if needed
5. Test failover in non-production first

## Post-Incident

1. Document the incident: timeline, root cause, resolution
2. Update monitoring thresholds if the alert was too late or noisy
3. Create a follow-up task for permanent fix if a workaround was applied
4. Review and update this runbook if procedures need adjustment
5. Communicate resolution to stakeholders

## Rollback

Each resolution step should be reversible:
- Killed sessions: application will reconnect automatically
- Configuration changes: document original values before changing
- Restored databases: keep the original files until verified

## References

- Internal: Monitoring dashboard URLs and alert escalation contacts
- Microsoft Docs: [Troubleshoot SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/errors-events/understanding-database-engine-errors)
