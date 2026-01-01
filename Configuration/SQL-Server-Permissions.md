# SQL Server Permissions

SQL Parrot requires specific permissions to perform snapshot operations. Choose the approach that fits your security requirements.

## Required Operations

SQL Parrot needs to:
- Create and drop database snapshots (`CREATE DATABASE ... AS SNAPSHOT OF`)
- Restore databases from snapshots (`RESTORE DATABASE ... FROM DATABASE_SNAPSHOT`)
- Access system metadata (`sys.databases`, `sys.master_files`)

## Permission Options

### Option 1: Use 'sa' Account (Simplest)

**Best for:** Development and testing environments

**Setup:**
- Use the built-in 'sa' account
- Password set via SQL Server configuration

**Benefits:**
- ✅ No permission setup required
- ✅ Works immediately
- ✅ Perfect for dev/test

**Note:** Using 'sa' account is acceptable for development and testing to avoid permission setup complexity.

**When NOT to use:**
- ❌ Production environments
- ❌ Security-sensitive environments
- ❌ Shared SQL Server instances

---

### Option 2: Add User to sysadmin Role

**Best for:** Quick setup, non-production environments

**Setup:**
```sql
ALTER SERVER ROLE sysadmin ADD MEMBER [your_username];
```

**Benefits:**
- ✅ Works immediately
- ✅ Full access to all operations

**Drawbacks:**
- ❌ Broad permissions (not recommended for production)
- ❌ More access than necessary
- ❌ Security risk in production

---

### Option 3: Dedicated Service Account (Recommended for Production)

**Best for:** Production environments, security-conscious setups

**Setup:**
```sql
-- Create a dedicated service account
CREATE LOGIN [sql_parrot_service] WITH PASSWORD = 'YourSecurePassword123!';

-- Required for CREATE DATABASE (snapshots)
GRANT CREATE ANY DATABASE TO [sql_parrot_service];

-- Required for ALTER DATABASE (SINGLE_USER/MULTI_USER mode during restore)
GRANT ALTER ANY DATABASE TO [sql_parrot_service];

-- CRITICAL: Required for RESTORE DATABASE FROM SNAPSHOT
ALTER SERVER ROLE dbcreator ADD MEMBER [sql_parrot_service];

-- Required for reading sys.databases and sys.master_files
GRANT VIEW ANY DEFINITION TO [sql_parrot_service];
GRANT VIEW SERVER STATE TO [sql_parrot_service];
```

**Benefits:**
- ✅ Minimum required permissions
- ✅ Production-ready
- ✅ Secure
- ✅ Follows principle of least privilege

**Important Notes:**
- `CONTROL SERVER` permission is **NOT sufficient** for RESTORE operations
- The `dbcreator` role is **specifically required** for RESTORE operations
- This setup grants only the minimum permissions needed

---

## Permission Breakdown

### CREATE ANY DATABASE
- **Required for:** Creating database snapshots
- **Why:** Snapshot creation requires creating a new database

### ALTER ANY DATABASE
- **Required for:** Changing database state during restore
- **Why:** Restore operations need to set database to SINGLE_USER/MULTI_USER mode

### dbcreator Server Role
- **Required for:** RESTORE DATABASE FROM SNAPSHOT operations
- **Why:** This is a SQL Server requirement - RESTORE operations specifically need this role
- **Note:** `CONTROL SERVER` permission is NOT sufficient

### VIEW ANY DEFINITION
- **Required for:** Reading `sys.databases` and `sys.master_files`
- **Why:** SQL Parrot needs to query system metadata to discover databases and files

### VIEW SERVER STATE
- **Required for:** Reading server state information
- **Why:** Needed for health checks and system queries

---

## Security Best Practices

1. **Use Dedicated Service Account for Production**
   - Don't use 'sa' account in production
   - Create a service account specifically for SQL Parrot
   - Use strong passwords

2. **Grant Minimum Required Permissions**
   - Only grant what's needed
   - Don't use sysadmin role unless necessary
   - Follow principle of least privilege

3. **Regular Permission Audits**
   - Review permissions periodically
   - Remove unused accounts
   - Verify minimum permissions are still sufficient

4. **Secure Password Management**
   - Use strong, unique passwords
   - Store passwords securely (`.env` file, password manager)
   - Rotate passwords regularly

5. **Network Security**
   - Limit network access to SQL Server
   - Use firewall rules
   - Consider VPN for remote access

---

## Troubleshooting Permission Issues

### "CREATE DATABASE permission denied"
**Solution:** User needs `dbcreator` role or `CREATE ANY DATABASE` permission

### "RESTORE permission denied"
**Solution:** User needs `dbcreator` server role (not just CONTROL SERVER)

### "Cannot access sys.databases"
**Solution:** User needs `VIEW ANY DEFINITION` permission

### "Application fails to start"
**Solution:**
- Check SQL Server connection
- Verify user has all required permissions
- Test connection manually with `sqlcmd`

### Testing Permissions

Test if user has required permissions:

```sql
-- Test CREATE DATABASE permission
CREATE DATABASE test_permissions;
DROP DATABASE test_permissions;

-- Test VIEW permissions
SELECT * FROM sys.databases;
SELECT * FROM sys.master_files;

-- Test dbcreator role
-- (Try creating a snapshot - this will verify RESTORE permission)
```

---

## Related Topics

- [Configuration Overview](Configuration/Overview) - General configuration guide
- [Profiles](Configuration/Profiles/Simple-Approach) - Setting up connection profiles
- [Docker Setup](Deployment/Docker/Quick-Start) - Docker deployment guide

