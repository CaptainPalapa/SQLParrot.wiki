# Getting Started

Get SQL Parrot running in a few minutes. Choose the option that fits how you want to run it.

## Choose Your Method

| Method | Best for | Time |
|--------|----------|------|
| **Desktop app** | End users, no Docker/Node | ~2 min |
| **Docker** | Server, self-hosted | ~5 min |
| **npm dev** | Development, contributing | ~5 min |

---

## Option 1: Desktop App (Easiest)

Best if you want a single executable and no server setup.

### 1. Download

Go to [Releases](https://github.com/CaptainPalapa/SQLParrot/releases) and download the installer for your platform:

- **Windows:** `.exe` or `.msi`
- **macOS:** `.dmg` (when available)
- **Linux:** `.AppImage` or `.deb` (when available)

### 2. Install and launch

Run the installer, then start SQL Parrot.

### 3. Configure

1. Open the **Settings** tab.
2. Enter your **SQL Server** connection (host, port, username, password).
3. Set **Snapshot path** (e.g. `C:\Snapshots` on Windows, `/var/opt/mssql/snapshots` for Docker SQL Server).
4. Click **Test connection**, then save.

You can create and switch between multiple connection **profiles** (e.g. Dev, Staging) from Settings.

**Details:** [Desktop App (Tauri)](Desktop-App)

---

## Option 2: Docker

Best for running SQL Parrot on a server or with Docker Compose.

### Prerequisites

- Docker and Docker Compose
- SQL Server instance (can be on host or in another container)
- Git (to clone the repo)

### 1. Clone and copy config

```bash
git clone https://github.com/CaptainPalapa/SQLParrot.git
cd SQLParrot
cp env.example .env
```

### 2. Configure

Edit `.env`. At minimum you need application settings; you can put SQL Server details in `.env` or configure them later in the UI (Profiles).

**Minimal `.env` for Docker:**

```env
NODE_ENV=production
PORT=3000

# Optional: set SQL Server connection (or configure in UI)
# SQL_SERVER=host.docker.internal
# SQL_PORT=1433
# SQL_USERNAME=your_username
# SQL_PASSWORD=your_password
# SQL_TRUST_CERTIFICATE=true
# SNAPSHOT_PATH=/var/opt/mssql/snapshots
```

Use `host.docker.internal` as the SQL Server host if SQL Server runs on the same machine as Docker.

### 3. Start

```bash
docker-compose up
```

For background: `docker-compose up -d`.

### 4. Open the app

In your browser: **http://localhost:3000**

**Important:** Mount a volume for SQLite data so groups and history persist. See [Docker Data Persistence](Deployment/Docker/Data-Persistence).

**More:** [Docker Quick Start](Deployment/Docker/Quick-Start), [Connection scenarios](Deployment/Docker/Connection-Scenarios), [Troubleshooting](Deployment/Docker/Troubleshooting).

---

## Option 3: npm (Development)

Best for local development or contributing.

### Prerequisites

- Node.js 18+
- SQL Server instance
- Git

### 1. Clone and install

```bash
git clone https://github.com/CaptainPalapa/SQLParrot.git
cd SQLParrot
cp env.example .env
```

Edit `.env` with your SQL Server details (see `env.example` and [Configuration](Configuration/Overview)).

**Port note:** If `.env` sets `PORT=3000`, the backend may conflict with the frontend. Either remove or comment out `PORT` in `.env` (so the backend uses 3001 in dev) or set `NODE_ENV=development`.

### 2. Install dependencies and run

```bash
npm run install:all
npm run dev
```

This starts:

- **Frontend:** http://localhost:3000  
- **Backend:** http://localhost:3001  

The backend can run in a “degraded” state without a SQL Server connection so you can still work on the UI and API.

**More:** [Environment setup](https://github.com/CaptainPalapa/SQLParrot/blob/main/docs/ENVIRONMENT_SETUP.md) in the main repo.

---

## Next Steps

1. **Configure a connection** – Settings → Profiles; add a profile and test the connection.
2. **Create a group** – Dashboard → New Group; name it and add database names (comma-separated).
3. **Create a snapshot** – Select the group → Create Snapshot; name it and confirm.
4. **Use Keep/Discard** – **Keep Changes** = accept current state and drop that snapshot. **Discard Changes** = restore DB to that snapshot (destructive).

Read the [Usage Guide](Usage-Guide) for a full walkthrough and [Understanding Snapshots](Understanding-Snapshots) before using **Discard Changes**.
