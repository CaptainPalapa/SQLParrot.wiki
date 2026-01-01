# SQL Server Connection Scenarios

SQL Parrot needs to connect to your SQL Server instance. The connection method depends on where your SQL Server is running.

## Scenario 1: SQL Server on Host Machine (Native Installation)

If SQL Server is installed directly on your computer (not in Docker):

**Configuration:**
```env
SQL_SERVER=host.docker.internal
```

**What is `host.docker.internal`?**
- This special hostname lets Docker containers reach services running on your host machine
- Works on Windows, macOS, and Linux (Docker Desktop)
- Equivalent to accessing `localhost` from inside the container

**Example:**
- SQL Server running on Windows at `localhost:1433`
- SQL Parrot container uses `host.docker.internal:1433` to connect

---

## Scenario 2: SQL Server in a Different Docker Stack

If SQL Server is running in a separate Docker container or compose file:

### Option A: SQL Server port is exposed to host
```env
SQL_SERVER=host.docker.internal
```
- Works the same as Scenario 1
- SQL Server container has `ports: "1433:1433"` in its compose file

### Option B: SQL Server port is NOT exposed
```env
SQL_SERVER=<container-name>
```
- Use the SQL Server container's service name
- Requires both containers to be on the same Docker network
- See Docker documentation for creating shared networks between stacks

**Example:**
- SQL Server container named `my-sql-server`
- Both containers connected to shared network `my-network`
- Set `SQL_SERVER=my-sql-server`

---

## Scenario 3: SQL Server in the Same Docker Compose Stack

If you want to run SQL Server and SQL Parrot together in one `docker-compose.yml`:

**Configuration:**
```env
SQL_SERVER=sql-server
```

**Why use the service name?**
- Containers in the same compose file share a network automatically
- Use the service name (not `host.docker.internal`)
- No port exposure needed - containers communicate directly
- You may need to expose SQL's port 1433 for direct SQL access from outside the container

**Example docker-compose.yml:**
```yaml
services:
  sql-parrot:
    image: ghcr.io/captainpalapa/sqlparrot:latest
    ports:
      - "3000:3000"
    environment:
      - SQL_SERVER=sql-server  # Use service name
      - SQL_USERNAME=sa
      - SQL_PASSWORD=YourStrong@Passw0rd
      - SNAPSHOT_PATH=/var/opt/mssql/snapshots
    volumes:
      - ./sqlparrot-data:/app/backend/data
    depends_on:
      - sql-server

  sql-server:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=YourStrong@Passw0rd
    # ports:                        # Port exposure is OPTIONAL in same-stack
    #   - "1433:1433"               # Only needed if you want host access too
    volumes:
      - sql-data:/var/opt/mssql
      - snapshot-volume:/var/opt/mssql/snapshots

volumes:
  sql-data:
  snapshot-volume:
```

---

## Related Topics

- [Quick Start](Deployment/Docker/Quick-Start) - Get started with Docker
- [Compose Configuration](Deployment/Docker/Compose-Configuration) - Detailed setup guide
- [Troubleshooting](Deployment/Docker/Troubleshooting) - Connection issues

