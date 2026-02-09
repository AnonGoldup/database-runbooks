# RUNBOOK: Full Disaster Recovery Failover

## Summary
Complete disaster recovery failover procedure when the primary SQL Server environment is unavailable. Covers failover execution, DNS updates, application reconfiguration, and validation.

## Severity
**P1 - Critical** - Full environment outage.

## Prerequisites
- DR environment is operational and receiving backups/replication
- Current backup available at DR site
- DR contact sheet and escalation matrix available
- Application connection string documentation

## Procedure

### Step 1: Declare DR Event

1. Confirm primary site is unavailable (not a transient issue)
2. Notify management and get authorization for DR activation
3. Document start time and reason for failover
4. Notify all stakeholders that DR is being activated

### Step 2: Activate DR Databases

**If using log shipping:**
```sql
-- Apply any remaining log backups
RESTORE LOG [DatabaseName]
FROM DISK = N'\\DR-Share\Logs\latest.trn'
WITH NORECOVERY;

-- Bring databases online with recovery
RESTORE DATABASE [DatabaseName] WITH RECOVERY;
```

**If using backup/restore:**
```sql
-- Restore latest available backup at DR site
RESTORE DATABASE [DatabaseName]
FROM DISK = N'D:\DR-Backups\DatabaseName_Full.bak'
WITH RECOVERY, REPLACE, STATS = 10;
```

**If using Availability Groups:**
```sql
-- Forced failover (with potential data loss if async)
ALTER AVAILABILITY GROUP [AGName] FORCE_FAILOVER_ALLOW_DATA_LOSS;
```

### Step 3: Verify Database Availability

```sql
-- Confirm all databases are ONLINE
SELECT name, state_desc, recovery_model_desc
FROM sys.databases
WHERE database_id > 4;

-- Run integrity check
DBCC CHECKDB ('DatabaseName') WITH NO_INFOMSGS;

-- Verify critical data
SELECT COUNT(*) FROM [CriticalTable];
```

### Step 4: Update Connectivity

1. Update DNS records to point to DR SQL Server
2. Update application connection strings (if not DNS-based)
3. Update linked servers on dependent systems
4. Update SQL Agent jobs if referencing primary server

### Step 5: Validate Applications

- [ ] Test application connectivity to DR database
- [ ] Verify critical application functions work
- [ ] Confirm reporting and BI tools connect
- [ ] Test user authentication
- [ ] Verify integrations and linked server queries

### Step 6: Establish DR for DR

1. Configure backup jobs on the DR server
2. Verify backups are running
3. Document the new configuration

### Step 7: Post-Failover Communication

1. Notify all stakeholders that DR is active
2. Document any data loss window (time between last backup and outage)
3. Provide estimated timeline for primary restoration
4. Schedule status updates

## Failback Procedure

When the primary site is restored:

1. Configure reverse replication/log shipping from DR to primary
2. Allow synchronization to complete
3. Schedule maintenance window for failback
4. Failover back to primary during window
5. Verify all applications reconnect
6. Re-establish normal DR replication

## Escalation
- If DR databases fail to come online, escalate to senior DBA
- If data loss exceeds acceptable threshold, notify management immediately
- If applications cannot connect to DR, engage network and application teams

## Rollback
- If DR failover is premature (primary recovers), revert DNS and connection strings
- Document any transactions that occurred on DR during the failover window
