# RUNBOOK: Blocking Chain

## Summary
Steps to identify, analyze, and resolve SQL Server blocking chains affecting application performance. Includes head blocker identification, kill decision criteria, and root cause analysis.

## Severity
**P2 - High** if blocking duration > 30 seconds and users impacted.
**P3 - Medium** if intermittent and self-resolving.

## Prerequisites
- SQL Server sysadmin access
- Knowledge of application transaction patterns

## Procedure

### Step 1: Identify the Blocking Chain

```sql
-- Active blocking with head blocker identification
SELECT
    r.session_id AS blocked_spid,
    r.blocking_session_id AS blocking_spid,
    DB_NAME(r.database_id) AS database_name,
    r.wait_type,
    r.wait_time / 1000 AS wait_sec,
    r.wait_resource,
    blocked_text.text AS blocked_query,
    blocker_text.text AS blocking_query,
    s_blocker.login_name AS blocker_login,
    s_blocker.host_name AS blocker_host,
    s_blocker.program_name AS blocker_app,
    s_blocker.last_request_start_time AS blocker_start_time
FROM sys.dm_exec_requests r
INNER JOIN sys.dm_exec_sessions s_blocker ON r.blocking_session_id = s_blocker.session_id
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) blocked_text
LEFT JOIN sys.dm_exec_requests r_blocker ON r.blocking_session_id = r_blocker.session_id
OUTER APPLY sys.dm_exec_sql_text(r_blocker.sql_handle) blocker_text
WHERE r.blocking_session_id > 0
ORDER BY r.wait_time DESC;
```

### Step 2: Find the Head Blocker

```sql
-- Head blocker = session that is blocking others but is NOT blocked itself
SELECT DISTINCT
    r.blocking_session_id AS head_blocker_spid,
    s.login_name,
    s.host_name,
    s.program_name,
    s.last_request_start_time,
    CASE
        WHEN r2.session_id IS NULL THEN 'IDLE (no active request)'
        ELSE 'ACTIVE'
    END AS blocker_status,
    t.text AS last_query
FROM sys.dm_exec_requests r
INNER JOIN sys.dm_exec_sessions s ON r.blocking_session_id = s.session_id
LEFT JOIN sys.dm_exec_requests r2 ON r.blocking_session_id = r2.session_id
OUTER APPLY sys.dm_exec_sql_text(s.most_recent_sql_handle) t
WHERE r.blocking_session_id > 0
  AND r.blocking_session_id NOT IN (
      SELECT session_id FROM sys.dm_exec_requests WHERE blocking_session_id > 0
  );
```

### Step 3: Check for Open Transactions

```sql
-- Is the head blocker holding an open transaction?
SELECT
    s.session_id,
    s.login_name,
    t.transaction_id,
    t.name AS transaction_name,
    ta.transaction_begin_time,
    DATEDIFF(SECOND, ta.transaction_begin_time, GETDATE()) AS transaction_age_sec,
    ta.transaction_type,
    ta.transaction_state
FROM sys.dm_exec_sessions s
INNER JOIN sys.dm_tran_session_transactions t ON s.session_id = t.session_id
INNER JOIN sys.dm_tran_active_transactions ta ON t.transaction_id = ta.transaction_id
WHERE s.session_id = <head_blocker_spid>;
```

### Step 4: Kill Decision

**Kill the head blocker if ALL of these are true:**
- Blocking duration exceeds 60 seconds
- Multiple sessions are blocked
- Application users are impacted
- The head blocker is an idle session (no active request) with an open transaction

```sql
KILL <session_id>;
```

**Do NOT kill if:**
- The blocker is a critical system process
- The blocker is running a backup or index rebuild
- You cannot determine the impact of rolling back the transaction

### Step 5: Root Cause Analysis

After resolving the immediate incident:

1. **Check for missing indexes** causing long table scans that hold locks
2. **Review isolation levels** - consider READ COMMITTED SNAPSHOT
3. **Look for lock escalation** on heavily updated tables
4. **Check for application-level issues** - unclosed transactions, cursor misuse
5. **Review Extended Events** for historical blocking patterns

```sql
-- Enable Read Committed Snapshot (requires exclusive access)
ALTER DATABASE [DatabaseName] SET READ_COMMITTED_SNAPSHOT ON;
```

## Escalation
- If the head blocker is a distributed transaction, engage the application team
- If blocking is chronic, escalate for index tuning and isolation level review

## Rollback
- Killed sessions will have their transactions rolled back automatically
- Applications should reconnect and retry
