# Environment Variables Approach

Keep credentials in `.env` file and reference them in profiles using `${VAR_NAME}` syntax.

## When to Use

**Best for:**
- Docker deployments
- Keeping credentials out of database
- Version control friendly (`.env` in `.gitignore`)
- Teams sharing configuration

## How It Works

- Define credentials in `.env` file
- Reference them in profiles using `${VAR_NAME}` syntax
- Credentials stay in `.env` (never committed to git)
- Profiles reference the variables, keeping database clean

## Step-by-Step

### 1. Create `.env` File

Copy `env.example` to `.env` and add your credentials:

```env
# SQL Server Connection
SQL_SERVER=host.docker.internal
SQL_PORT=1433
SQL_USERNAME=your_username_here
SQL_PASSWORD=your_password_here
SQL_TRUST_CERTIFICATE=true
SNAPSHOT_PATH=/var/opt/mssql/snapshots

# Application Settings (Required for Docker)
NODE_ENV=production
PORT=3000
```

### 2. Configure Docker Compose

Ensure `env_file` directive is in your `docker-compose.yml`:

```yaml
services:
  sql-parrot:
    image: ghcr.io/captainpalapa/sqlparrot:latest
    env_file:
      - .env  # Automatically passes ALL variables to container
    # ... rest of configuration
```

### 3. Create Profile in UI

- Go to Settings > Profiles
- Click **New Profile**
- Enter profile values using `${VAR_NAME}` syntax:
  - **Host**: `${SQL_SERVER}`
  - **Port**: `${SQL_PORT}`
  - **Username**: `${SQL_USERNAME}`
  - **Password**: `${SQL_PASSWORD}`
  - **Snapshot Path**: `${SNAPSHOT_PATH}`

### 4. Test and Save

- Click **Test Connection** to verify
- Save the profile

## Benefits

- ✅ Credentials in `.env` (not in database)
- ✅ Easy to update credentials without touching database
- ✅ Works well with Docker `env_file` directive
- ✅ Can use different credentials per environment
- ✅ Version control friendly (`.env` in `.gitignore`)

## Environment Variable Substitution

SQL Parrot supports `${VAR_NAME}` syntax in all profile fields:
- Host
- Port
- Username
- Password
- Snapshot Path
- Trust Certificate

### Examples

```
${SQL_SERVER}        → Uses SQL_SERVER from .env
${SQL_SERVER_1}      → Uses SQL_SERVER_1 from .env
${MY_CUSTOM_HOST}    → Uses any variable name you define!
```

### Fallback Logic

If a numbered variable doesn't exist, SQL Parrot falls back to the base variable:
- `${SQL_SERVER_1}` → Falls back to `${SQL_SERVER}` if `SQL_SERVER_1` not set

### Runtime Resolution

- Variables are resolved **at runtime** when profiles are used
- Changes to `.env` require container restart (Docker) or app restart
- No need to update profiles when changing `.env` values

## Important Notes

- **Never commit `.env` to git!** It contains sensitive credentials
- All variables in `.env` are automatically passed to Docker container via `env_file` directive
- You can use ANY variable name - not limited to SQL_SERVER_X pattern
- Variable names are case-sensitive

## Related Topics

- [Simple Approach](Configuration/Profiles/Simple-Approach) - UI-only configuration
- [Multiple Profiles](Configuration/Profiles/Multiple-Profiles) - Advanced multi-environment setup
- [Environment Variables Reference](Configuration/Environment-Variables) - Complete variable reference
- [Docker Compose Configuration](Deployment/Docker/Compose-Configuration) - Docker setup details

