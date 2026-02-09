# RUNBOOK: Quarterly DR Test

## Summary
Procedure for testing disaster recovery readiness. Validates that backups are restorable, recovery meets RTO targets, and applications can connect to recovered databases.

## Frequency
Quarterly (minimum) or after significant infrastructure changes.

## Prerequisites
- Test environment or isolated DR server
- Latest backup files accessible
- Stopwatch for RTO measurement
- DR test sign-off template

## Procedure

### Pre-Test Preparation

- [ ] Notify stakeholders of planned DR test
- [ ] Verify test environment is available and isolated
- [ ] Confirm latest backup files are accessible
- [ ] Document current RPO/RTO targets per database

### Step 1: Restore Databases

Record start time: `__:__`

```sql
-- Restore full backup
RESTORE DATABASE [DatabaseName_DRTest]
FROM DISK = N'D:\Backups\DatabaseName_Full.bak'
WITH
    MOVE N'DatabaseName_Data' TO N'E:\DRTest\DatabaseName_Data.mdf',
    MOVE N'DatabaseName_Log' TO N'E:\DRTest\DatabaseName_Log.ldf',
    NORECOVERY,
    REPLACE,
    STATS = 10;

-- Restore differential (if available)
RESTORE DATABASE [DatabaseName_DRTest]
FROM DISK = N'D:\Backups\DatabaseName_Diff.bak'
WITH NORECOVERY;

-- Restore transaction logs
RESTORE LOG [DatabaseName_DRTest]
FROM DISK = N'D:\Backups\DatabaseName_Log.trn'
WITH RECOVERY;
```

Record completion time: `__:__`

**Actual RTO: ___ minutes (target: ___ minutes)**

### Step 2: Validate Data Integrity

```sql
-- Integrity check
DBCC CHECKDB ('DatabaseName_DRTest') WITH NO_INFOMSGS;

-- Row count validation
SELECT 'Table1' AS TableName, COUNT(*) AS RowCount FROM [DatabaseName_DRTest].[dbo].[Table1]
UNION ALL
SELECT 'Table2', COUNT(*) FROM [DatabaseName_DRTest].[dbo].[Table2];
```

### Step 3: Validate Data Currency

```sql
-- Check most recent data timestamps
SELECT MAX(CreatedDate) AS LatestRecord FROM [DatabaseName_DRTest].[dbo].[TransactionTable];
```

**Actual RPO: ___ minutes of data loss (target: ___ minutes)**

### Step 4: Application Connectivity Test

- [ ] Application can connect to restored database
- [ ] Login/authentication works
- [ ] Read operations succeed
- [ ] Write operations succeed (if applicable)
- [ ] Reports generate correctly

### Step 5: Cleanup

```sql
-- Drop test databases
DROP DATABASE [DatabaseName_DRTest];
```

### Step 6: Document Results

| Metric | Target | Actual | Pass/Fail |
|--------|--------|--------|-----------|
| RTO | __ min | __ min | |
| RPO | __ min | __ min | |
| DBCC CHECKDB | Clean | | |
| Row Counts Match | Yes | | |
| App Connectivity | Yes | | |

### Sign-Off

- DBA: _________________ Date: _________
- Manager: _____________ Date: _________

## Notes
- Any issues found during DR test should be documented and remediated before next quarter
- Update this runbook if procedures change
- File completed test results for compliance records
