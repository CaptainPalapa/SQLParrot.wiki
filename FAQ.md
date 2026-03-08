# FAQ

Frequently asked questions about SQL Parrot.

---

## General

### What is SQL Parrot?

SQL Parrot is a tool for managing **SQL Server database snapshots**: create snapshots, **Keep Changes** (accept current state and remove a snapshot), or **Discard Changes** (restore to a snapshot). Metadata is stored locally in SQLite.

### Do I need a separate database for SQL Parrot metadata?

No. Groups, snapshots metadata, and history are stored in a **local SQLite database**. You don’t need a dedicated database on SQL Server for SQL Parrot.

### Which SQL Server versions are supported?

Database snapshots are supported in **all editions** from **SQL Server 2016 SP1** onward (Standard, Express, etc.). Pre–SP1 and older versions need Enterprise or Developer for snapshots. See [Understanding Snapshots](Understanding-Snapshots).

---

## Snapshots

### What’s the difference between Keep Changes and Discard Changes?

- **Keep Changes** – Removes only the snapshot. The database is **unchanged**. Use when you’re happy with the current state and don’t need that recovery point.
- **Discard Changes** – **Restores** the database to the snapshot’s state. **Destructive**: all changes after that snapshot are lost, and all other snapshots in the group are removed.

### Can I restore to one snapshot and keep the others?

No. SQL Server requires all snapshots of that database to be dropped before restoring from any one. When you **Discard Changes**, SQL Parrot drops all snapshots in the group, restores from the one you chose, then creates a single new automatic checkpoint.

### Do snapshots include full-text indexes?

No. Full-text catalogs are **not** in snapshots. After **Discard Changes**, relational data is restored but full-text indexes can be out of date. Rebuild full-text catalogs if needed. See [Understanding Snapshots](Understanding-Snapshots#full-text-search-warning).

### Will snapshots block restoring a backup?

Yes. SQL Server will not restore a backup if the database has any snapshots. Remove all snapshots for that database first (e.g. **Keep Changes** or cleanup in SQL Parrot), then run your restore.

---

## Configuration and deployment

### Do I have to use a .env file?

No. You can configure everything in the UI (Settings → Profiles). Credentials can be stored in the local SQLite DB (desktop and web). For Docker, you can still use a `.env` for app settings (e.g. `NODE_ENV`, `PORT`) and put SQL Server details in profiles.

### Where are credentials stored?

- **UI-only (simple) approach:** Encrypted in the local SQLite database.
- **Environment variables:** In the `.env` file (not in the DB); profiles reference them with `${VAR_NAME}`.

### Can I have multiple SQL Server connections?

Yes. Use **Profiles**: create one profile per server/environment (e.g. Dev, Staging, Prod) and switch in the UI. See [Configuration Overview](Configuration/Overview).

### Docker: why is my data gone after restart?

SQL Parrot stores metadata in SQLite inside the container. If you don’t mount a volume for that data directory, it’s lost when the container is recreated. See [Data Persistence](Deployment/Docker/Data-Persistence).

---

## Permissions and security

### What permissions does the SQL Server login need?

The login must be able to create/drop snapshots, restore from snapshots, and read system metadata. The **dbcreator** role is required for RESTORE; `CONTROL SERVER` alone is not enough. See [SQL Server Permissions](Configuration/SQL-Server-Permissions).

### Is it safe to use the sa account?

For **development and testing** it’s often acceptable. For **production**, use a dedicated service account with the minimum required permissions.

---

## Usage

### Can multiple people use SQL Parrot at once?

- **Docker/npm:** Yes; multiple users can use the same instance via the browser. Be aware that **Discard Changes** affects the shared database for everyone.
- **Desktop app:** Single-user on one machine.

### How do I “go back” to an earlier snapshot?

Use **Discard Changes** on the snapshot that represents the point in time you want. That snapshot’s date is when the database will be restored to. All changes after that date are lost.

### What’s the “Automatic Checkpoint” snapshot?

After you **Discard Changes**, SQL Parrot creates one new snapshot at the restored state so you have a clean recovery point. Only one such checkpoint is kept; the sequence resets (1, 2, 3…).

---

## Getting more help

- [Getting Started](Getting-Started) – Install and first run  
- [Understanding Snapshots](Understanding-Snapshots) – How snapshots work  
- [Troubleshooting](Troubleshooting) – Errors and recovery  
- [GitHub Issues](https://github.com/CaptainPalapa/SQLParrot/issues) – Report bugs and ask questions  
