# Environment Variables Reference

Complete reference for all environment variables used by SQL Parrot.

## Application Settings (Required for Docker)

These are required for Docker deployments:

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `NODE_ENV` | Application environment | `production` | Yes (Docker) |
| `PORT` | Application port inside container | `3000` | Yes (Docker) |
| `SQL_PARROT_BACKEND_PORT` | Backend port mapping (host:container) | `3000` | No |
| `SQL_PARROT_FRONTEND_PORT` | Frontend port (for reference) | `3000` | No |

---

## SQL Server Connection Variables (Optional)

**Important:** These are **optional** - only needed if you reference them in profiles using `${VAR_NAME}` syntax. You can also configure SQL Server connections directly in the Profiles UI without any environment variables.

| Variable | Description | Example |
|----------|-------------|---------|
| `SQL_SERVER` | SQL Server hostname or IP | `host.docker.internal` or `sql-server` |
| `SQL_PORT` | SQL Server port | `1433` |
| `SQL_USERNAME` | SQL Server username | `sa` or `your_username` |
| `SQL_PASSWORD` | SQL Server password | `YourPassword123!` |
| `SQL_TRUST_CERTIFICATE` | Trust server certificate | `true` (for development) |
| `SNAPSHOT_PATH` | Path where SQL Server stores snapshots | `/var/opt/mssql/snapshots` (Docker) or `C:\Snapshots` (Windows) |

### Numbered Variables for Multiple Profiles

You can use numbered variables for multiple profiles:
- `SQL_SERVER_1`, `SQL_SERVER_2`, `SQL_SERVER_3`, etc.
- `SQL_USERNAME_1`, `SQL_USERNAME_2`, etc.
- `SQL_PASSWORD_1`, `SQL_PASSWORD_2`, etc.
- `SNAPSHOT_PATH_1`, `SNAPSHOT_PATH_2`, etc.

### Custom Variable Names

You're not limited to `SQL_SERVER_X` naming! Use any variable names:
- `PROD_HOST`, `DEV_HOST`
- `MY_CUSTOM_SERVER`
- `DATABASE_1_HOST`

---

## Optional Settings

| Variable | Description | Default |
|----------|-------------|---------|
| `SQLPARROT_USER_NAME` | User identification for local SQLite history/audit trail | `local_user` (if not set) |
| `UI_PASSWORD` | Password to protect SQL Parrot UI access | Not set (optional) |

### SQLPARROT_USER_NAME

- **OPTIONAL** - Defaults to 'local_user' if not set
- Used for local SQLite history tracking, not SQL Server
- Helps identify who performed operations in multi-user environments
- Stored in operation history

### UI_PASSWORD

- **OPTIONAL** - Password protection for the web UI
- If not set, first user to access UI can set password or skip
- If password already set via UI, this env var will be ignored
- Useful for securing the web interface

---

## Environment Variable Substitution

### Syntax

Use `${VAR_NAME}` syntax in profile fields to reference environment variables:

```
${SQL_SERVER}        → Uses SQL_SERVER from .env
${SQL_SERVER_1}      → Uses SQL_SERVER_1 from .env
${MY_CUSTOM_HOST}    → Uses any variable name you define!
```

### Supported Fields

Environment variable substitution works in all profile fields:
- Host
- Port
- Username
- Password
- Snapshot Path
- Trust Certificate

### Fallback Logic

If a numbered variable doesn't exist, SQL Parrot falls back to the base variable:
- `${SQL_SERVER_1}` → Falls back to `${SQL_SERVER}` if `SQL_SERVER_1` not set
- This allows default values with overrides

### Runtime Resolution

- Variables are resolved **at runtime** when profiles are used
- Changes to `.env` require container restart (Docker) or app restart
- No need to update profiles when changing `.env` values

---

## Docker Configuration

### Automatic Variable Passing

When using `env_file: - .env` in docker-compose.yml, **all variables** from `.env` are automatically passed to the container:

```yaml
services:
  sql-parrot:
    env_file:
      - .env  # All variables automatically available
```

This means:
- You can use ANY variable name in `.env`
- No need to list each variable in docker-compose.yml
- Variables are available for substitution in profiles

### Variable Priority

1. Environment variables set directly in docker-compose.yml (highest)
2. Variables from `.env` file (via `env_file`)
3. Default values (lowest)

---

## Important Notes

- **Never commit `.env` to git!** It contains sensitive credentials
- **All variables in `.env`** are automatically passed to Docker container via `env_file` directive
- **You can use ANY variable name** - not limited to SQL_SERVER_X pattern
- **Variable names are case-sensitive** - `SQL_SERVER` ≠ `sql_server`
- **SQL Server connection variables are optional** - only needed if using in profiles
- **Application settings are required for Docker** - NODE_ENV and PORT must be set

---

## Example .env File

```env
# Application Settings (Required for Docker)
NODE_ENV=production
PORT=3000
SQL_PARROT_BACKEND_PORT=3000

# SQL Server Connection (Optional - only if using in profiles)
SQL_SERVER=host.docker.internal
SQL_PORT=1433
SQL_USERNAME=your_username
SQL_PASSWORD=your_password
SQL_TRUST_CERTIFICATE=true
SNAPSHOT_PATH=/var/opt/mssql/snapshots

# Optional Settings
SQLPARROT_USER_NAME=John Doe
# UI_PASSWORD=your_ui_password_here
```

---

## Related Topics

- [Profiles Overview](Configuration/Profiles/Simple-Approach) - How to use variables in profiles
- [Environment Variables Approach](Configuration/Profiles/Environment-Variables) - Using env vars in profiles
- [Multiple Profiles](Configuration/Profiles/Multiple-Profiles) - Advanced multi-environment setup
- [Docker Compose Configuration](Deployment/Docker/Compose-Configuration) - Docker setup details

