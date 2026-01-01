# Docker Troubleshooting

Common issues and solutions when running SQL Parrot with Docker.

## Container Won't Start

**Check logs:**
```bash
docker-compose logs sql-parrot
```

**Common issues:**
- Invalid SQL Server credentials
- SQL Server not accessible from container
- Missing required environment variables (NODE_ENV, PORT)
- Port already in use

**Solutions:**
- Verify `.env` file exists and has correct values
- Check SQL Server is running and accessible
- Ensure required ports are available
- Review container logs for specific error messages

---

## Can't Connect to SQL Server

**Verify connection settings:**
- Check `SQL_SERVER` matches your scenario (see [Connection Scenarios](Deployment/Docker/Connection-Scenarios))
- Ensure SQL Server is running and accessible
- Test connection from host: `sqlcmd -S localhost -U sa -P YourPassword`

**Network issues:**
- If using `host.docker.internal`, ensure Docker Desktop is running
- If using service name, verify containers are on same network
- Check firewall rules for SQL Server port 1433
- Verify SQL Server allows remote connections

**Docker network debugging:**
```bash
# Check if container can reach SQL Server
docker exec -it sql-parrot ping host.docker.internal

# Test SQL Server connection from container
docker exec -it sql-parrot wget -q --spider http://host.docker.internal:1433
```

---

## Data Lost After Container Restart

**Problem:** SQLite database not persisted

**Solution:** Ensure volume is mounted:
```yaml
volumes:
  - ./sqlparrot-data:/app/backend/data
```

**Recovery:** If data was lost, you'll need to recreate groups and snapshots. The SQL Server snapshots themselves are unaffected.

**Prevention:**
- Always use volumes for data persistence
- Verify volume mount in `docker-compose.yml`
- Check volume exists: `docker volume ls` or `ls -la ./sqlparrot-data`

---

## Snapshot Creation Fails

**Check snapshot path:**
- Verify `SNAPSHOT_PATH` is correct for your SQL Server setup
- For Docker SQL Server, ensure it's a Docker volume (not bind mount)
- Ensure SQL Server service account has write permissions

**Check disk space:**
- Snapshots require free space equal to database size
- Monitor available space in snapshot directory
- Check SQL Server container disk usage: `docker exec sql-server df -h`

**Check SQL Server permissions:**
- Verify user has `dbcreator` role
- See [SQL Server Permissions](Configuration/SQL-Server-Permissions) for details

---

## Port Already in Use

**Change the port:**
```yaml
ports:
  - "3001:3000"  # Use port 3001 on host instead of 3000
```

Or set in `.env`:
```env
SQL_PARROT_BACKEND_PORT=3001
```

**Find what's using the port:**
```bash
# Windows
netstat -ano | findstr :3000

# Linux/Mac
lsof -i :3000
```

---

## Environment Variables Not Working

**Problem:** Variables defined in `.env` but not available in container

**Solution:**
- Ensure `env_file: - .env` is in docker-compose.yml
- Check `.env` file is in same directory as docker-compose.yml
- Verify no syntax errors in `.env` file (no spaces around `=`)
- Restart container after changes: `docker-compose restart`

**Debug environment variables:**
```bash
# Check what variables container sees
docker exec sql-parrot env | grep SQL
```

---

## Health Check Failing

**Problem:** Container shows as unhealthy

**Check health endpoint manually:**
```bash
curl http://localhost:3000/api/health
```

**Common causes:**
- SQL Server connection failing
- Application not starting properly
- Port not accessible

**View health check logs:**
```bash
docker inspect sql-parrot | grep -A 10 Health
```

---

## Container Keeps Restarting

**Check restart policy:**
```yaml
restart: unless-stopped  # Good for production
# restart: always         # Always restart, even after manual stop
# restart: on-failure     # Only restart on failure
```

**Find why it's restarting:**
```bash
docker-compose logs --tail=50 sql-parrot
```

**Common causes:**
- Application crash on startup
- Health check failing repeatedly
- Out of memory
- SQL Server connection timeout

---

## Volume Permission Issues

**Problem:** Container can't write to volume

**For bind mounts:**
- Check directory permissions on host
- Ensure directory exists: `mkdir -p ./sqlparrot-data`
- Fix permissions: `chmod 755 ./sqlparrot-data`

**For named volumes:**
- Docker manages permissions automatically
- If issues persist, recreate volume:
  ```bash
  docker-compose down -v
  docker-compose up -d
  ```

---

## Related Topics

- [Quick Start](Deployment/Docker/Quick-Start) - Initial setup guide
- [Connection Scenarios](Deployment/Docker/Connection-Scenarios) - SQL Server connection options
- [Compose Configuration](Deployment/Docker/Compose-Configuration) - Configuration details
- [Data Persistence](Deployment/Docker/Data-Persistence) - Volume management

