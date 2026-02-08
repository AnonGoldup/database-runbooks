# Performance Troubleshooting

## Purpose

Systematic approach to diagnosing and resolving SQL Server performance issues. Covers wait statistics analysis, query plan investigation, index tuning, and resource contention resolution.

## Prerequisites

- SQL Server administrative access
- Access to Query Store data (SQL Server 2016+)
- Baseline performance metrics for comparison

## Triage: Identify the Bottleneck

Start here for any performance complaint. The goal is to determine whether the issue is CPU, I/O, memory, or locking-related.

### Step 1: Check Wait Statistics

```sql
-- Top waits indicate the bottleneck type
SELECT TOP 10
    wait_type,
    waiting_tasks_count,
    wait_time_ms / 1000 AS wait_time_sec,
    CAST(100.0 * wait_time_ms / SUM(wait_time_ms) OVER() AS DECIMAL(5,1)) AS pct
FROM sys.dm_os_wait_stats
WHERE wait_type NOT IN (
    'SLEEP_TASK', 'BROKER_TASK_STOP', 'CLR_SEMAPHORE',
    'LAZYWRITER_SLEEP', 'CHECKPOINT_QUEUE', 'WAITFOR',
    'XE_DISPATCHER_WAIT', 'FT_IFTS_SCHEDULER_IDLE_WAIT',
    'DISPATCHER_QUEUE_SEMAPHORE', 'REQUEST_FOR_DEADLOCK_SEARCH',
    'SQLTRACE_BUFFER_FLUSH', 'BROKER_EVENTHANDLER'
)
AND waiting_tasks_count > 0
ORDER BY wait_time_ms DESC;
```

**Interpreting results:**
- `CXPACKET/CXCONSUMER`: Parallelism - check MAXDOP settings
- `PAGEIOLATCH_*`: Disk I/O - check storage performance, missing indexes
- `LCK_M_*`: Locking - check blocking, transaction isolation levels
- `SOS_SCHEDULER_YIELD`: CPU pressure - check expensive queries
- `WRITELOG`: Transaction log I/O - check log disk performance
- `RESOURCE_SEMAPHORE`: Memory grants - check query memory usage

### Step 2: Check Currently Running Queries

```sql
SELECT
    r.session_id,
    r.status,
    r.wait_type,
    r.total_elapsed_time / 1000 AS elapsed_sec,
    r.cpu_time / 1000 AS cpu_sec,
    r.logical_reads,
    DB_NAME(r.database_id) AS database_name,
    SUBSTRING(t.text, (r.statement_start_offset/2)+1,
        ((CASE r.statement_end_offset
            WHEN -1 THEN DATALENGTH(t.text)
            ELSE r.statement_end_offset
        END - r.statement_start_offset)/2) + 1) AS current_query,
    qp.query_plan
FROM sys.dm_exec_requests r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
CROSS APPLY sys.dm_exec_query_plan(r.plan_handle) qp
WHERE r.session_id != @@SPID
  AND r.status != 'background'
ORDER BY r.total_elapsed_time DESC;
```

## Resolution by Bottleneck Type

### CPU-Bound Issues

**Symptoms:** High CPU utilization, `SOS_SCHEDULER_YIELD` waits

1. Identify the top CPU-consuming queries (see Step 2 above)
2. Check for missing indexes causing table scans:
```sql
SELECT
    CAST(gs.avg_total_user_cost * gs.avg_user_impact * (gs.user_seeks + gs.user_scans) AS INT) AS impact,
    id.statement AS table_name,
    id.equality_columns,
    id.inequality_columns,
    id.included_columns
FROM sys.dm_db_missing_index_group_stats gs
JOIN sys.dm_db_missing_index_groups ig ON gs.group_handle = ig.index_group_handle
JOIN sys.dm_db_missing_index_details id ON ig.index_handle = id.index_handle
ORDER BY impact DESC;
```
3. Review execution plans for inefficient operators (Nested Loops on large sets, Key Lookups)
4. Consider query rewrites: replace cursors with set-based operations, simplify complex joins

### I/O-Bound Issues

**Symptoms:** Slow disk response, `PAGEIOLATCH` waits

1. Check I/O latency by file:
```sql
SELECT
    DB_NAME(database_id) AS database_name,
    file_id,
    io_stall_read_ms / NULLIF(num_of_reads, 0) AS avg_read_ms,
    io_stall_write_ms / NULLIF(num_of_writes, 0) AS avg_write_ms,
    num_of_reads,
    num_of_writes
FROM sys.dm_io_virtual_file_stats(NULL, NULL)
ORDER BY (io_stall_read_ms + io_stall_write_ms) DESC;
```
2. Target: read latency < 10ms, write latency < 5ms
3. If latency is high: check storage subsystem, consider SSD migration
4. If latency is normal: focus on reducing I/O through better indexing

### Lock Contention

**Symptoms:** `LCK_M_*` waits, user complaints about timeouts

1. Identify the blocking chain (head blocker):
```sql
SELECT
    r.session_id,
    r.blocking_session_id,
    r.wait_type,
    r.wait_time / 1000 AS wait_sec,
    t.text AS query_text
FROM sys.dm_exec_requests r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.blocking_session_id > 0
ORDER BY r.wait_time DESC;
```
2. Check if the head blocker is an idle session holding locks (open transaction)
3. Review isolation level: consider READ COMMITTED SNAPSHOT for read-heavy workloads
4. Check for lock escalation on heavily updated tables

### Memory Pressure

**Symptoms:** `RESOURCE_SEMAPHORE` waits, page life expectancy drops

1. Check memory allocation:
```sql
SELECT
    type,
    SUM(pages_kb) / 1024 AS size_mb
FROM sys.dm_os_memory_clerks
GROUP BY type
ORDER BY SUM(pages_kb) DESC;
```
2. Check page life expectancy: `SELECT cntr_value FROM sys.dm_os_performance_counters WHERE counter_name = 'Page life expectancy'`
3. Target: PLE > 300 seconds
4. Check for queries requesting large memory grants

## Verification

After applying a fix:

1. Re-run the original problem query and compare execution time
2. Check wait statistics for improvement
3. Monitor over the next hour for regression
4. Document the change and performance improvement

## References

- Microsoft Docs: [Performance Monitoring and Tuning](https://learn.microsoft.com/en-us/sql/relational-databases/performance/performance-monitoring-and-tuning-tools)
- Brent Ozar: [First Responder Kit](https://www.brentozar.com/first-aid/)
