# TROUBLESHOOTING: SQL Server Connectivity Issues

## Summary
Systematic approach to diagnosing SQL Server connectivity failures. Covers network, authentication, firewall, and SSL/TLS issues.

## Decision Tree

```
Cannot connect to SQL Server
|
+-- Can you ping the server?
|   +-- NO --> Network/DNS issue
|   +-- YES --> Continue
|
+-- Can you telnet to port 1433?
|   +-- NO --> Firewall or SQL Server not listening
|   +-- YES --> Continue
|
+-- Does SQL Server accept the login?
|   +-- NO --> Authentication issue
|   +-- YES --> Application/driver issue
```

## Step 1: Network Connectivity

```powershell
# Basic connectivity
Test-NetConnection -ComputerName SQLSERVER -Port 1433

# DNS resolution
Resolve-DnsName SQLSERVER

# Trace route
Test-NetConnection -ComputerName SQLSERVER -TraceRoute
```

## Step 2: SQL Server Service Status

```powershell
# Check SQL Server service
Get-Service MSSQLSERVER
Get-Service SQLSERVERAGENT

# Check SQL Browser (needed for named instances)
Get-Service SQLBrowser
```

## Step 3: SQL Server Listening

```sql
-- Check what SQL Server is listening on
EXEC xp_readerrorlog 0, 1, 'Server is listening on';
EXEC xp_readerrorlog 0, 1, 'Server local connection provider is ready';
```

```powershell
# Check listening ports from OS
netstat -an | findstr 1433
```

## Step 4: Authentication

```sql
-- Check for failed logins in error log
EXEC sp_readerrorlog 0, 1, 'Login failed';

-- Check login exists
SELECT name, type_desc, is_disabled
FROM sys.server_principals
WHERE name = 'LoginName';

-- Check login mode
SELECT SERVERPROPERTY('IsIntegratedSecurityOnly') AS WindowsAuthOnly;
-- 0 = Mixed mode, 1 = Windows only
```

Common authentication errors:
- **Error 18456, State 5** - Login does not exist
- **Error 18456, State 7** - Login disabled
- **Error 18456, State 8** - Wrong password
- **Error 18456, State 11** - Login valid but no server access
- **Error 18456, State 12** - Login valid but database inaccessible

## Step 5: Firewall

```powershell
# Check Windows Firewall rules for SQL Server
Get-NetFirewallRule | Where-Object { $_.DisplayName -like '*SQL*' } |
    Select-Object DisplayName, Enabled, Direction, Action

# Check if port 1433 is open
Test-NetConnection -ComputerName SQLSERVER -Port 1433 -InformationLevel Quiet
```

## Step 6: SSL/TLS

If connections fail with encryption errors:

```sql
-- Check forced encryption setting
EXEC master.dbo.xp_instance_regread
    N'HKEY_LOCAL_MACHINE',
    N'SOFTWARE\Microsoft\Microsoft SQL Server\MSSQLServer\SuperSocketNetLib',
    N'ForceEncryption';
```

- Verify the client supports the required TLS version
- Check certificate validity and trust chain
- Test with `Encrypt=False` in connection string to isolate

## Step 7: Connection Limits

```sql
-- Check current connection count vs limit
SELECT COUNT(*) AS CurrentConnections FROM sys.dm_exec_connections;
SELECT value_in_use AS MaxConnections FROM sys.configurations WHERE name = 'user connections';
```
