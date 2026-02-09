# TROUBLESHOOTING: SQL Agent Job Failures

## Summary
Common SQL Agent job failure patterns and resolution steps.

## Step 1: Identify Failed Jobs

```sql
-- Failed jobs in last 24 hours
SELECT
    j.name AS JobName,
    h.step_name AS StepName,
    h.step_id,
    msdb.dbo.agent_datetime(h.run_date, h.run_time) AS FailureTime,
    h.run_duration,
    h.message AS ErrorMessage,
    CASE h.run_status
        WHEN 0 THEN 'Failed'
        WHEN 1 THEN 'Succeeded'
        WHEN 2 THEN 'Retry'
        WHEN 3 THEN 'Canceled'
    END AS Status
FROM msdb.dbo.sysjobhistory h
INNER JOIN msdb.dbo.sysjobs j ON h.job_id = j.job_id
WHERE h.run_status = 0
  AND msdb.dbo.agent_datetime(h.run_date, h.run_time) >= DATEADD(HOUR, -24, GETDATE())
ORDER BY h.run_date DESC, h.run_time DESC;
```

## Common Failure Patterns

### Permission Errors
**Symptom:** "The job failed. The owner does not have permission..."

```sql
-- Check job owner
SELECT j.name, SUSER_SNAME(j.owner_sid) AS Owner
FROM msdb.dbo.sysjobs j
WHERE j.name = 'JobName';

-- Fix: change owner to sa
EXEC msdb.dbo.sp_update_job @job_name = N'JobName', @owner_login_name = N'sa';
```

### Database Access Errors
**Symptom:** "Cannot open database requested by the login"

- Check the database is ONLINE
- Check the proxy account or job owner has access to the database
- Check if the database was recently restored (orphaned user)

### SSIS Package Failures
**Symptom:** "The process exit code was -1073741819"

- Check the SSIS package log for detailed error
- Verify connection managers point to correct servers
- Check for 32-bit vs 64-bit execution issues

### Timeout Errors
**Symptom:** "Execution Timeout Expired"

- Check for blocking during the job execution window
- Review query performance in the job step
- Increase command timeout in the job step properties

### Disk Space Errors
**Symptom:** "Could not allocate space for object"

- Check disk space on data and log drives
- Check database auto-growth settings
- See RUNBOOK-DiskSpaceCritical.md

## Step 2: Check Job History Details

```sql
-- Full step history for a specific job
SELECT
    h.step_id,
    h.step_name,
    CASE h.run_status
        WHEN 0 THEN 'Failed' WHEN 1 THEN 'Succeeded'
        WHEN 2 THEN 'Retry' WHEN 3 THEN 'Canceled'
    END AS Status,
    msdb.dbo.agent_datetime(h.run_date, h.run_time) AS RunTime,
    h.run_duration,
    h.message
FROM msdb.dbo.sysjobhistory h
INNER JOIN msdb.dbo.sysjobs j ON h.job_id = j.job_id
WHERE j.name = 'JobName'
ORDER BY h.run_date DESC, h.run_time DESC, h.step_id;
```

## Step 3: Retry and Monitor

After fixing the root cause:

```sql
-- Start the job manually
EXEC msdb.dbo.sp_start_job @job_name = N'JobName';

-- Monitor running jobs
SELECT
    j.name, ja.start_execution_date, ja.last_executed_step_id
FROM msdb.dbo.sysjobactivity ja
INNER JOIN msdb.dbo.sysjobs j ON ja.job_id = j.job_id
WHERE ja.start_execution_date IS NOT NULL
  AND ja.stop_execution_date IS NULL;
```
