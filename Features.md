# Features

Overview of what SQL Parrot can do.

---

## Database management

- **Group organization** – Create and manage database groups (e.g. by feature or environment).
- **Snapshot operations** – Create snapshots; **Keep Changes** (accept current state, remove snapshot) or **Discard Changes** (restore to snapshot).
- **Live status** – See snapshot creation dates and status.
- **One group per database** – Each database can belong to only one group.

---

## Advanced features

- **Multiple profiles** – Create and switch between SQL Server connection profiles (e.g. Dev, Staging, Prod).
- **Profile-specific groups** – Groups are tied to the active profile.
- **Optional UI password** – Password-protect the SQL Parrot interface.
- **Local SQLite metadata** – All metadata stored locally; no SQL Server metadata database.
- **Connection test** – Test SQL Server connection before saving.
- **Orphaned snapshot cleanup** – Detect and clean orphaned snapshot databases and files.
- **Health monitoring** – Health endpoint with orphaned snapshot detection.
- **Automatic checkpoints** – After a rollback, an automatic checkpoint snapshot is created; sequence is managed.
- **Database categorization** – Databases categorized (e.g. Global, User, Data Warehouse).
- **Multi-file snapshots** – Supports databases with multiple data files.
- **User attribution** – Operation history records who performed each action.
- **Startup validation** – App checks SQL Server connection and permissions on startup.
- **Responsive UI** – Works on desktop and smaller screens.

---

## Theme system

- **Light/dark mode** – Toggle background.
- **Seven accent themes** – Ocean Blue, Forest Emerald, Royal Purple, Sunset Rose, Autumn Orange, Ocean Teal, Midnight.
- **Live preview** – Hover to preview a theme before applying.
- **Persistent** – Theme choice is saved (e.g. in browser storage for web).

---

## Technical summary

| Area | Details |
|------|---------|
| **Frontend** | React 18, Vite, Tailwind CSS, Lucide icons |
| **Backend (Docker/npm)** | Node.js, Express, mssql driver |
| **Backend (Desktop)** | Rust, Tauri 2, tiberius (SQL Server), rusqlite (SQLite) |
| **Metadata** | Local SQLite (groups, snapshots, history, settings) |

See the main [README](https://github.com/CaptainPalapa/SQLParrot#-architecture) for full architecture and project structure.
