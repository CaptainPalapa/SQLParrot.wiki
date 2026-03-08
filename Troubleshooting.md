# Troubleshooting

Common issues and how to fix them.

---

## Connection problems

| Symptom | What to try |
|--------|-------------|
| **“No SQL Server configuration found”** | Ensure a profile exists in Settings with valid host/port/username/password. For Docker/npm, if using `.env`, check it exists and has the right variables. |
| **Connection timeout** | Check network and firewall (port 1433). For Docker, ensure `host.docker.internal` (or your SQL host) is reachable from the container. |
| **Login failed** | Verify username/password and that SQL Server allows SQL authentication (not only Windows auth). |
| **App fails to start** | Check SQL Server is running and that the login has [required permissions](Configuration/SQL-Server-Permissions). |

---

## Snapshot creation failures

| Symptom | What to try |
|--------|-------------|
| **“No data files found”** | The database must have at least one data file (not only log). |
| **Access denied (snapshot path)** | SQL Server’s service account must have **write** permission to the snapshot path. For Docker SQL Server, use a **Docker volume** for that path, not a bind mount. |
| **Insufficient disk space** | Free space in the snapshot directory (and drive). |

---

## Snapshot rollback / restore issues

| Symptom | What to try |
|--------|-------------|
| **“Multiple snapshots exist”** | Use the cleanup/verify flow to remove orphaned snapshots, then try again. |
| **“Snapshot not found”** | Refresh snapshots in the UI; if the snapshot was dropped outside SQL Parrot, you may need to run cleanup. |
| **“Database in use”** | Close other connections to the database (SSMS, app, etc.) and retry. |

---

## File and metadata issues

| Symptom | What to try |
|--------|-------------|
| **Orphaned snapshots detected** | Use the in-app cleanup/verify action, or `POST /api/snapshots/cleanup` (Docker/npm). |
| **Manual file cleanup** | On the SQL Server host (or inside the SQL Server container), remove snapshot files only if you’ve already dropped the snapshot databases. Prefer the app’s cleanup when possible. |
| **Metadata out of sync** | Use **Refresh Snapshots** in the UI to resync with SQL Server. |

---

## Health and API checks

- **GET /api/health** – Connection and orphaned snapshot status (Docker/npm: e.g. `http://localhost:3001/api/health`).
- **GET /api/snapshots/unmanaged** – Count of unmanaged/orphaned snapshots.

Use these to confirm connectivity and snapshot state.

---

## Recovery procedures

### Clean up orphaned snapshots (Docker/npm)

```bash
curl -X POST http://localhost:3001/api/snapshots/cleanup
```

Or use the cleanup/verify option in the UI.

### Reset application metadata (Docker/npm)

If the SQLite metadata is corrupted or you want a clean slate:

1. Stop the app.
2. Delete the SQLite file: `backend/data/sqlparrot.db` (or the path used in Docker).
3. Start the app; it will recreate the DB.
4. Recreate groups and re-add profiles; use **Refresh Snapshots** to pick up existing snapshots on SQL Server.

**Note:** This only resets SQL Parrot’s metadata. It does not drop or alter SQL Server snapshots.

### Manual snapshot cleanup on SQL Server

If you need to drop snapshot databases by hand:

```sql
-- List snapshot databases
SELECT name, source_database_id, create_date, state_desc
FROM sys.databases
WHERE source_database_id IS NOT NULL;

-- Drop a specific snapshot
DROP DATABASE [snapshot_name];
```

Only databases with `source_database_id IS NOT NULL` are snapshots.

---

## Docker-specific

- **Data lost after restart** – You must [mount a volume](Deployment/Docker/Data-Persistence) for `backend/data` (SQLite). Without it, metadata is lost when the container is recreated.
- **Snapshot path in Docker** – Use a path **inside the SQL Server container** (e.g. `/var/opt/mssql/snapshots`) and configure that path as a **volume** in the SQL Server service, not a bind mount.

See [Docker Troubleshooting](Deployment/Docker/Troubleshooting) for more.

---

## Getting help

1. Check this page and [FAQ](FAQ).
2. Search [GitHub Issues](https://github.com/CaptainPalapa/SQLParrot/issues).
3. Open a new issue with: SQL Server version, exact error message, and (if possible) output from `/api/health`.
