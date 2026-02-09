# RUNBOOK: High CPU on SQL Server

## Summary
Systematic approach to identifying and resolving high CPU utilization caused by SQL Server. Covers query identification, plan analysis, and immediate mitigation.

## Severity
**P2 - High** if sustained > 90% for more than 5 minutes.
**P3 - Medium** if intermittent spikes.

## Prerequisites
- SQL Server sysadmin access
- Access to monitoring dashboards (Prometheus/Grafana)

## Procedure

### Step 1: Confirm SQL Server is the CPU Consumer

```sql
-- SQL Server CPU vs total system CPU
SELECT
    record.value('(./Record/SchedulerMonitorEvent/SystemHealth/SystemIdle)[1]', 'INT') AS SystemIdle,
    record.value('(./Record/SchedulerMonitorEvent/SystemHealth/ProcessUtilization)[1]', 'INT') AS SQL_CPU,
    100 - record.value('(./Record/SchedulerMonitorEvent/SystemHealth/SystemIdle)[1]', 'INT')
        - record.value('(./Record/SchedulerMonitorEvent/SystemHealth/ProcessUtilization)[1]', 'INT') AS Other_CPU
FROM (
    SELECT TOP 1 CAST(record AS XML) AS record
    FROM sys.dm_os_ring_buffers
    WHERE ring_buffer_type = N'RING_BUFFER_SCHEDULER_MONITOR'
    ORDER BY timestamp DESC
) AS t;
```

If `Other_CPU` is high, the issue is outside SQL Server (antivirus, OS processes, other applications).

### Step 2: Find the Expensive Queries

```sql
-- Currently running queries by CPU
SELECT TOP 10
    r.session_id,
    r.status,
    r.cpu_time / 1000 AS cpu_sec,
    r.total_elapsed_time / 1000 AS elapsed_sec,
    r.logical_reads,
    DB_NAME(r.database_id) AS database_name,
    s.login_name,
    s.host_name,
    SUBSTRING(t.text, (r.statement_start_offset/2)+1,
        ((CASE r.statement_end_offset
            WHEN -1 THEN DATALENGTH(t.text)
            ELSE r.statement_end_offset
        END - r.statement_start_offset)/2) + 1) AS current_query
FROM sys.dm_exec_requests r
INNER JOIN sys.dm_exec_sessions s ON r.session_id = s.session_id
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.session_id != @@SPID
ORDER BY r.cpu_time DESC;
```

```sql
-- Top CPU consumers from plan cache (historical)
SELECT TOP 10
    qs.total_worker_time / 1000 AS total_cpu_ms,
    qs.execution_count,
    qs.total_worker_time / NULLIF(qs.execution_count, 0) / 1000 AS avg_cpu_ms,
    DB_NAME(st.dbid) AS database_name,
    SUBSTRING(st.text, (qs.statement_start_offset/2)+1,
        ((CASE qs.statement_end_offset
            WHEN -1 THEN DATALENGTH(st.text)
            ELSE qs.statement_end_offset
        END - qs.statement_start_offset)/2) + 1) AS query_text
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
ORDER BY qs.total_worker_time DESC;
```

### Step 3: Analyze the Query Plan

```sql
-- Get execution plan for specific query
SELECT qp.query_plan
FROM sys.dm_exec_requests r
CROSS APPLY sys.dm_exec_query_plan(r.plan_handle) qp
WHERE r.session_id = <SPID>;
```

Look for:
- **Table/Index Scans** on large tables (missing index)
- **Key Lookups** with high execution count (missing covering index)
- **Nested Loop Joins** on large datasets (should be Hash or Merge)
- **Implicit conversions** in predicates (type mismatch)
- **Parallelism with high CXPACKET waits** (MAXDOP too high)

### Step 4: Immediate Mitigation

**Option A: Kill the offending query** (if safe to do)
```sql
KILL <session_id>;
```

**Option B: Reduce parallelism** (if CXPACKET is the issue)
```sql
-- Temporary MAXDOP reduction
EXEC sp_configure 'max degree of parallelism', 4;
RECONFIGURE;
```

**Option C: Force a plan recompile** (if plan regression)
```sql
EXEC sp_recompile 'SchemaName.ProcedureName';
```

### Step 5: Permanent Fix

1. Add missing indexes identified in the execution plan
2. Rewrite inefficient queries (replace cursors, simplify joins)
3. Update statistics on affected tables
4. Review and adjust MAXDOP and Cost Threshold for Parallelism
5. Check for implicit conversions and fix data types

## Escalation
- If the query cannot be killed (system process), contact application team
- If CPU remains high after killing queries, check for compilation storms or plan cache pressure

## Rollback
- Killed sessions: applications will reconnect
- MAXDOP changes: revert with `EXEC sp_configure 'max degree of parallelism', <original>; RECONFIGURE;`
- Index additions: can be dropped if they cause regression
