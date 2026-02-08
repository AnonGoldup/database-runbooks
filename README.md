# Database Runbooks

Operational runbooks for SQL Server database administration. Step-by-step procedures for backup/recovery, incident response, maintenance, and performance troubleshooting.

## Overview

These runbooks document standardized procedures for managing production SQL Server databases. They are written for use during incidents, scheduled maintenance, and capacity planning activities.

## Runbooks

### Backup & Recovery
- **backup-recovery-procedure.md** - Full, differential, and transaction log backup procedures. Includes restore verification steps, point-in-time recovery, and disaster recovery scenarios.

### Incident Response
- **database-incident-response.md** - Structured response procedures for database incidents including connectivity failures, corruption, blocking, and performance degradation. Follows incident management practices with severity classification.

### Maintenance
- **patching-checklist.md** - Pre-patch, patching, and post-patch verification steps for SQL Server cumulative updates and service packs. Includes rollback procedures.

### Performance
- **performance-troubleshooting.md** - Systematic approach to diagnosing and resolving SQL Server performance issues. Covers wait statistics analysis, query plan investigation, index tuning, and resource contention.

## Structure

Each runbook follows a consistent format:
1. **Purpose** - What the procedure covers
2. **Prerequisites** - Required access and tools
3. **Procedure** - Step-by-step instructions
4. **Verification** - How to confirm success
5. **Rollback** - Recovery steps if something goes wrong
6. **References** - Related documentation and contacts

## Usage

These runbooks are designed to be followed during real incidents and maintenance windows. They assume the reader has SQL Server administrative access and basic T-SQL proficiency.

## License

MIT
