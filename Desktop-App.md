# Desktop App (Tauri)

The SQL Parrot desktop app gives a native “double-click and run” experience without Docker or Node.js.

---

## Overview

| Aspect | Docker/npm | Desktop app |
|--------|------------|-------------|
| Backend | Node.js/Express | Rust (tiberius) |
| Frontend | React (shared) | React (shared) |
| SQL Server driver | mssql (Node) | tiberius (Rust) |
| Metadata | SQLite | SQLite |
| Configuration | `.env` / UI | Settings dialog only |
| Distribution | Docker / npm | Installer (.exe, .msi, etc.) |

---

## Installation

### Windows

Download the `.exe` or `.msi` from [Releases](https://github.com/CaptainPalapa/SQLParrot/releases) and run the installer.

### macOS / Linux

macOS (`.dmg`) and Linux (`.AppImage`, `.deb`) builds are planned. Until then, use the [Docker](Deployment/Docker/Quick-Start) or [npm](Getting-Started) option.

---

## First-time setup

1. Launch SQL Parrot.
2. Open the **Settings** tab.
3. Configure the SQL Server connection:
   - **Host** – SQL Server hostname or IP  
   - **Port** – Usually 1433  
   - **Username** / **Password** – SQL Server login  
   - **Trust certificate** – Enable for self-signed certs (common in dev)  
   - **Snapshot path** – Where SQL Server stores snapshot files  
4. Click **Test connection**.
5. Save settings.

You can create multiple **profiles** and switch between them.

---

## Where data is stored

| Platform | Config | SQLite DB |
|----------|--------|-----------|
| Windows | `%APPDATA%\SQL Parrot\config.json` | `%LOCALAPPDATA%\SQL Parrot\sqlparrot.db` |
| macOS | `~/Library/Application Support/SQL Parrot/config.json` | `~/Library/Application Support/SQL Parrot\sqlparrot.db` |
| Linux | `~/.config/sql-parrot/config.json` | `~/.local/share/sql-parrot/sqlparrot.db` |

Profiles (and encrypted credentials) are stored in the SQLite database. The DB is created on first run.

---

## SQL Server requirements

Same as Docker/npm: the login needs permissions for snapshot create/restore and system metadata. Quick option:

```sql
CREATE LOGIN [sql_parrot_service] WITH PASSWORD = 'YourSecurePassword!';
GRANT CREATE ANY DATABASE TO [sql_parrot_service];
GRANT ALTER ANY DATABASE TO [sql_parrot_service];
ALTER SERVER ROLE dbcreator ADD MEMBER [sql_parrot_service];
GRANT VIEW ANY DEFINITION TO [sql_parrot_service];
GRANT VIEW SERVER STATE TO [sql_parrot_service];
```

The **dbcreator** role is required for RESTORE; `CONTROL SERVER` alone is not enough. See [SQL Server Permissions](Configuration/SQL-Server-Permissions).

---

## Snapshot path

The snapshot path must be:

1. A path **SQL Server** uses (SQL Server creates the files, not the app).
2. Writable by the SQL Server service account.

| Environment | Example path |
|-------------|----------------|
| Windows local | `C:\Snapshots` |
| Windows remote | `\\server\share\snapshots` |
| SQL Server in Docker | `/var/opt/mssql/snapshots` (inside the container) |

For SQL Server in Docker, use the path **inside the container** and ensure that path is backed by a **Docker volume** in the SQL Server container (not a bind mount).

---

## Feature parity with Docker/npm

The desktop app supports:

- Create and manage database groups  
- Create snapshots  
- **Keep Changes** / **Discard Changes**  
- Automatic checkpoint after Discard Changes  
- Snapshot verification  
- History  
- Theme selection (all 7 themes)  
- Multiple connection profiles  

---

## Differences from Docker/npm

| Feature | Docker/npm | Desktop |
|---------|------------|---------|
| Configuration | `.env` + UI | Settings UI only |
| Installation | Docker / npm | Installer |
| Updates | Pull image / repo | New installer |
| Multi-user | Shared server | Single machine |
| Access | Browser | Local app only |

---

## Troubleshooting

- **Connection failed** – Check SQL Server is running, firewall (port 1433), and host/port/credentials. For Docker SQL Server, ensure the container is up.
- **RESTORE permission denied** – Add the user to **dbcreator**; `CONTROL SERVER` is not sufficient.
- **Snapshot path access denied** – SQL Server’s service account must have write access. In Docker, use a **volume**, not a bind mount.
- **App won’t start** – Check logs in the app data directory; on Windows, `%APPDATA%\SQL Parrot\logs\`. Try running from a terminal to see errors.

---

## Uninstall

When uninstalling, you’ll be asked whether to delete application data. If you choose **Yes**, the SQLite database, settings, and config are removed. If you choose **No**, data is kept for a future reinstall.

---

## Building from source

```bash
# Install Rust if needed: https://rustup.rs/
git clone https://github.com/CaptainPalapa/SQLParrot.git
cd SQLParrot
cd frontend && npm install
npm run tauri:dev    # development
npm run tauri:build  # production build
```

See the main repo [docs/TAURI.md](https://github.com/CaptainPalapa/SQLParrot/blob/main/docs/TAURI.md) for more detail.
