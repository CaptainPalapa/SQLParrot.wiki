# Docker Compose Configuration

Detailed guide for configuring Docker Compose to run SQL Parrot.

## Using Published Image (Recommended)

The easiest way to run SQL Parrot is using the pre-built image from GitHub Container Registry.

## Approach 1: Use .env File (Recommended)

**Best for:** Keeping secrets out of compose file, using env var substitution

```yaml
services:
  sql-parrot:
    image: ghcr.io/captainpalapa/sqlparrot:latest
    ports:
      - "${SQL_PARROT_BACKEND_PORT:-3000}:3000"

    # Automatically passes ALL variables from .env to container
    # This allows you to use ANY variable names in profiles
    env_file:
      - .env

    environment:
      # Application Settings (these override .env if set)
      - NODE_ENV=production
      - PORT=3000

    volumes:
      - ./sqlparrot-data:/app/backend/data
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://localhost:3000/api/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

**Benefits:**
- ✅ All variables from `.env` automatically available
- ✅ Can use any variable names without editing compose file
- ✅ Secrets stay in `.env` (not in compose file)
- ✅ Supports env var substitution in profiles

**For a specific version:**
```yaml
image: ghcr.io/captainpalapa/sqlparrot:v1.3.0
```

---

## Approach 2: Define Variables Directly in Compose File

**Best for:** Simple setups, no .env file needed

```yaml
services:
  sql-parrot:
    image: ghcr.io/captainpalapa/sqlparrot:latest
    ports:
      - "${SQL_PARROT_BACKEND_PORT:-3000}:3000"
    environment:
      # Application Settings
      - NODE_ENV=production
      - PORT=3000

      # SQL Server Connection (for use in profiles via ${VAR_NAME} syntax)
      - SQL_SERVER=host.docker.internal
      - SQL_USERNAME=your_username_here
      - SQL_PASSWORD=your_password_here
      - SQL_TRUST_CERTIFICATE=true
      - SNAPSHOT_PATH=/var/opt/mssql/snapshots

      # For multiple profiles, add numbered variables:
      # - SQL_SERVER_1=dev-server.example.com
      # - SQL_USERNAME_1=dev_user
      # - SQL_PASSWORD_1=dev_password
      # - SNAPSHOT_PATH_1=/var/opt/mssql/snapshots

      # Optional settings
      # - SQLPARROT_USER_NAME=your_name_here
      # - UI_PASSWORD=your_ui_password_here
    volumes:
      - ./sqlparrot-data:/app/backend/data
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://localhost:3000/api/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

**Benefits:**
- ✅ Everything in one file
- ✅ No separate `.env` file needed

**Drawbacks:**
- ❌ Secrets in compose file (less secure)
- ❌ Harder to manage multiple profiles

---

## Building from Source

If you want to build from the local Dockerfile (for development or custom builds):

```yaml
services:
  sql-parrot:
    build: .
    # Comment out the 'image:' line above
    ports:
      - "${SQL_PARROT_BACKEND_PORT:-3000}:3000"
    # ... rest of configuration
```

---

## Health Check

SQL Parrot includes a health check endpoint that Docker uses to monitor container status:

```yaml
healthcheck:
  test: ["CMD", "wget", "-q", "--spider", "http://localhost:3000/api/health"]
  interval: 30s
  timeout: 10s
  retries: 3
  start_period: 40s
```

**What it checks:**
- Application is responding
- SQL Server connection is working
- Orphaned snapshots detection

**Manual health check:**
```bash
curl http://localhost:3000/api/health
```

---

## Related Topics

- [Quick Start](Deployment/Docker/Quick-Start) - Get started quickly
- [Connection Scenarios](Deployment/Docker/Connection-Scenarios) - SQL Server connection options
- [Data Persistence](Deployment/Docker/Data-Persistence) - Volume configuration
- [Configuration/Environment Variables](Configuration/Environment-Variables) - Using env vars in profiles

