# Multiple Profiles Configuration

Advanced configuration for managing multiple SQL Server environments with shared and unique values.

## When to Use

**Best for:**
- Multiple SQL Server environments (dev, staging, production)
- Teams managing different environments
- Complex setups with shared and unique settings
- Organizations with multiple SQL Servers

## How It Works

- Use numbered variables for profile-specific values
- Use shared variables for common settings
- Mix `.env` variables with direct profile values
- Supports unlimited profiles

## Example Setup

### 1. Define Variables in `.env`

```env
# Shared values (used by all profiles)
SQL_PORT=1433
SQL_TRUST_CERTIFICATE=true

# Profile 1 - Development
SQL_SERVER_1=dev-server.example.com
SQL_USERNAME_1=dev_user
SQL_PASSWORD_1=dev_password_123
SNAPSHOT_PATH_1=/var/opt/mssql/snapshots

# Profile 2 - Production
SQL_SERVER_2=prod-server.example.com
SQL_USERNAME_2=prod_user
SQL_PASSWORD_2=prod_password_456
SNAPSHOT_PATH_2=/var/opt/mssql/snapshots

# Profile 3 - Staging
SQL_SERVER_3=staging-server.example.com
SQL_USERNAME_3=staging_user
SQL_PASSWORD_3=staging_password_789
SNAPSHOT_PATH_3=C:\Snapshots
```

### 2. Create Profiles in UI

**Development Profile:**
- Name: `Development`
- Host: `${SQL_SERVER_1}`
- Port: `${SQL_PORT}`
- Username: `${SQL_USERNAME_1}`
- Password: `${SQL_PASSWORD_1}`
- Snapshot Path: `${SNAPSHOT_PATH_1}`

**Production Profile:**
- Name: `Production`
- Host: `${SQL_SERVER_2}`
- Port: `${SQL_PORT}`
- Username: `${SQL_USERNAME_2}`
- Password: `${SQL_PASSWORD_2}`
- Snapshot Path: `${SNAPSHOT_PATH_2}`

**Staging Profile:**
- Name: `Staging`
- Host: `${SQL_SERVER_3}`
- Port: `${SQL_PORT}`
- Username: `${SQL_USERNAME_3}`
- Password: `${SQL_PASSWORD_3}`
- Snapshot Path: `${SNAPSHOT_PATH_3}`

## Benefits

- ✅ Multiple environments in one setup
- ✅ Shared values (port, trust cert) defined once
- ✅ Profile-specific credentials per environment
- ✅ Easy to add more profiles
- ✅ Clear separation between environments

## Custom Variable Names

**You're not limited to `SQL_SERVER_X` naming!** Use any variable names you prefer.

### Example with Custom Names

**`.env` file:**
```env
# Production environment
PROD_HOST=production-server.example.com
PROD_USER=production_user
PROD_PASS=super_secret_password
PROD_SNAPSHOT=/var/snapshots/prod

# Development environment
DEV_HOST=dev-server.local
DEV_USER=dev_user
DEV_PASS=dev_password
DEV_SNAPSHOT=C:\DevSnapshots
```

**Profiles:**

**Production Profile:**
- Host: `${PROD_HOST}`
- Username: `${PROD_USER}`
- Password: `${PROD_PASS}`
- Snapshot Path: `${PROD_SNAPSHOT}`

**Development Profile:**
- Host: `${DEV_HOST}`
- Username: `${DEV_USER}`
- Password: `${DEV_PASS}`
- Snapshot Path: `${DEV_SNAPSHOT}`

## Mixing Approaches

You can mix environment variables with direct values:

**Profile Example:**
- Host: `${SQL_SERVER_1}` (from .env)
- Port: `1433` (direct value)
- Username: `${SQL_USERNAME_1}` (from .env)
- Password: `${SQL_PASSWORD_1}` (from .env)
- Snapshot Path: `/custom/path` (direct value)

This flexibility allows you to:
- Override specific values per profile
- Use env vars for secrets, direct values for non-secrets
- Customize per environment as needed

## Best Practices

1. **Use Descriptive Profile Names**
   - `Development`, `Staging`, `Production`
   - `SQL Server 1`, `SQL Server 2`
   - `East Coast`, `West Coast`

2. **Group Related Variables**
   - Keep all variables for one profile together
   - Use consistent naming patterns
   - Document variable purposes in comments

3. **Share Common Values**
   - Port, trust certificate, snapshot path (if same)
   - Reduces duplication
   - Easier to update globally

4. **Use Numbered Variables for Multiple Profiles**
   - `SQL_SERVER_1`, `SQL_SERVER_2`, etc.
   - Clear and consistent
   - Easy to add more profiles

5. **Use Custom Names for Clarity**
   - `PROD_HOST` instead of `SQL_SERVER_2`
   - More readable
   - Matches your organization's conventions

## Related Topics

- [Simple Approach](Configuration/Profiles/Simple-Approach) - Basic UI configuration
- [Environment Variables Approach](Configuration/Profiles/Environment-Variables) - Single profile with env vars
- [Environment Variables Reference](Configuration/Environment-Variables) - Complete variable reference
- [Docker Compose Configuration](Deployment/Docker/Compose-Configuration) - Docker setup

