# Data Persistence

Understanding how SQL Parrot stores and persists data in Docker.

## SQLite Database Volume

**CRITICAL:** SQL Parrot stores all metadata (groups, snapshots, history, settings) in a SQLite database. You **must** mount a volume to persist this data, or it will be lost when the container is recreated!

### Bind Mount (Recommended)

```yaml
volumes:
  - ./sqlparrot-data:/app/backend/data
```

**Benefits:**
- Easy to find and backup
- Can inspect files directly on host
- Simple to restore from backup
- Perfect for development and small deployments

### Named Volume

```yaml
volumes:
  - sqlparrot-data:/app/backend/data

# At the bottom of docker-compose.yml:
volumes:
  sqlparrot-data:
    driver: local
```

**Benefits:**
- Docker manages storage location
- More portable across systems
- Better for production deployments
- Easier volume management

---

## Snapshot Storage Path

**Important:** The `SNAPSHOT_PATH` environment variable tells SQL Parrot where SQL Server stores snapshot files. This path must be accessible to SQL Server, not to the SQL Parrot container.

### For Docker SQL Server

```env
SNAPSHOT_PATH=/var/opt/mssql/snapshots
```

- This is a Linux path inside the SQL Server container
- SQL Server must have a Docker volume mounted at this path
- **Must use a Docker Volume, NOT a bind mount** (SQL Server requirement)

**Example SQL Server volume configuration:**
```yaml
services:
  sql-server:
    image: mcr.microsoft.com/mssql/server:2022-latest
    volumes:
      - sql-data:/var/opt/mssql
      - snapshot-volume:/var/opt/mssql/snapshots  # Dedicated volume for snapshots

volumes:
  sql-data:
  snapshot-volume:  # Must be a Docker volume, not bind mount
```

### For Windows Host SQL Server

```env
SNAPSHOT_PATH=C:\Snapshots
```

- Use any Windows path that SQL Server can write to
- Ensure SQL Server service account has write permissions

### For Linux Host SQL Server

```env
SNAPSHOT_PATH=/var/snapshots
```

- Use any Linux path that SQL Server can write to
- Ensure proper permissions are set

---

## Backup Strategy

### SQLite Database Backup

The SQLite database contains all your metadata:
- Database groups
- Snapshot metadata
- Operation history
- Application settings

**Backup the volume:**
```bash
# For bind mount
cp -r ./sqlparrot-data ./sqlparrot-data-backup

# For named volume
docker run --rm -v sqlparrot-data:/data -v $(pwd):/backup alpine tar czf /backup/sqlparrot-backup.tar.gz /data
```

### Snapshot Files Backup

Snapshot files are stored by SQL Server, not SQL Parrot. Backup the SQL Server snapshot volume separately.

---

## Data Recovery

### If SQLite Database is Lost

If the volume is not mounted or data is lost:
1. All metadata (groups, snapshots, history) will be lost
2. SQL Server snapshots themselves are unaffected
3. You'll need to recreate groups and snapshots in the UI
4. Use "Refresh Snapshots" to detect existing snapshots on SQL Server

### Restoring from Backup

```bash
# Stop container
docker-compose down

# Restore bind mount
cp -r ./sqlparrot-data-backup ./sqlparrot-data

# Or restore named volume
docker run --rm -v sqlparrot-data:/data -v $(pwd):/backup alpine tar xzf /backup/sqlparrot-backup.tar.gz -C /

# Start container
docker-compose up -d
```

---

## Related Topics

- [Quick Start](Deployment/Docker/Quick-Start) - Initial setup
- [Compose Configuration](Deployment/Docker/Compose-Configuration) - Full compose setup
- [Troubleshooting](Deployment/Docker/Troubleshooting) - Data persistence issues

