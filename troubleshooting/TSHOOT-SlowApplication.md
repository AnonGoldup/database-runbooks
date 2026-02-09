# TROUBLESHOOTING: Slow Application

## Summary
Decision tree for diagnosing whether slow application performance is caused by SQL Server, the application layer, or infrastructure.

## Decision Tree

```
Application is slow
|
+-- Is SQL Server CPU/memory/disk stressed?
|   +-- YES --> See RUNBOOK-HighCPU.md or performance-troubleshooting.md
|   +-- NO --> Continue
|
+-- Are there active blocking chains?
|   +-- YES --> See RUNBOOK-BlockingChain.md
|   +-- NO --> Continue
|
+-- Are queries running slower than baseline?
|   +-- YES --> Query plan regression or missing statistics
|   +-- NO --> Issue is outside SQL Server (app/network)
```

## Step 1: Is It SQL Server?

```sql
-- Check for active pressure
SELECT
    wait_type, waiting_tasks_count, wait_time_ms / 1000 AS wait_sec
FROM sys.dm_os_wait_stats
WHERE wait_type IN ('CXPACKET','PAGEIOLATCH_SH','LCK_M_IX','LCK_M_S',
    'SOS_SCHEDULER_YIELD','RESOURCE_SEMAPHORE','WRITELOG','ASYNC_NETWORK_IO')
AND waiting_tasks_count > 0
ORDER BY wait_time_ms DESC;
```

- `ASYNC_NETWORK_IO` high = application is not consuming results fast enough (app-side issue)
- `PAGEIOLATCH_*` high = disk I/O bottleneck
- `LCK_M_*` high = blocking
- `SOS_SCHEDULER_YIELD` high = CPU

## Step 2: Identify Slow Queries

```sql
-- Queries currently running > 5 seconds
SELECT
    r.session_id, r.status, r.wait_type,
    r.total_elapsed_time / 1000 AS elapsed_sec,
    DB_NAME(r.database_id) AS db,
    SUBSTRING(t.text, (r.statement_start_offset/2)+1, 200) AS query
FROM sys.dm_exec_requests r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.total_elapsed_time > 5000 AND r.session_id != @@SPID
ORDER BY r.total_elapsed_time DESC;
```

## Step 3: Check for Plan Regression

```sql
-- Queries with multiple plans (possible parameter sniffing)
SELECT
    qs.query_hash,
    COUNT(DISTINCT qs.query_plan_hash) AS plan_count,
    MIN(qs.total_worker_time / NULLIF(qs.execution_count, 0)) / 1000 AS min_avg_cpu_ms,
    MAX(qs.total_worker_time / NULLIF(qs.execution_count, 0)) / 1000 AS max_avg_cpu_ms
FROM sys.dm_exec_query_stats qs
GROUP BY qs.query_hash
HAVING COUNT(DISTINCT qs.query_plan_hash) > 1
ORDER BY MAX(qs.total_worker_time) DESC;
```

## Step 4: Network Check

If SQL Server looks healthy, check network latency:

```powershell
Test-NetConnection -ComputerName SQLSERVER -Port 1433 -InformationLevel Detailed
```

## Step 5: Application-Side

If SQL Server metrics are normal:
- Check application logs for errors or timeouts
- Check connection pool exhaustion
- Check application server CPU/memory
- Review recent application deployments
