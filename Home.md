# SQL Parrot

A modern tool for managing SQL Server database snapshots with a clean UI and flexible deployment options.

![SQL Parrot dashboard](images/dashboard.png)

| [![Dashboard](images/dashboard.png)](images/dashboard.png) | [![Dashboard with groups](images/dashboard-groups.png)](images/dashboard-groups.png) | [![Profiles](images/profiles.png)](images/profiles.png) | [![Settings](images/settings.png)](images/settings.png) |
|:---:|:---:|:---:|:---:|
| *Initial view* | *Groups and snapshots* | *Connection profiles* | *Settings* |

| [![History](images/history.png)](images/history.png) | [![Theme browser](images/theme-browser.png)](images/theme-browser.png) | [![About](images/about.png)](images/about.png) |
|:---:|:---:|:---:|
| *Operation history* | *Themes* | *About* |

## What is SQL Parrot?

SQL Parrot helps you **create, manage, and restore** SQL Server database snapshots. Use it to:

- **Snapshot** databases before risky changes (bulk updates, schema changes, migrations)
- **Keep Changes** when you're happy with the current state and want to remove a recovery point
- **Discard Changes** when you need to roll back to a previous point in time

All metadata (groups, snapshot info, history) is stored **locally** in SQLite—no SQL Server metadata database required.

> **Note:** SQL Parrot works best for individual developers or small teams where you're the primary person modifying data. **Discard Changes** reverts *all* changes since the snapshot; if multiple people edit the same database, a rollback can undo someone else's work.

---

## Quick Links

| I want to… | Go to |
|------------|--------|
| Get running quickly | [Getting Started](Getting-Started) |
| Run the desktop app | [Desktop App (Tauri)](Desktop-App) |
| Run with Docker | [Docker Quick Start](Deployment/Docker/Quick-Start) |
| Configure connections | [Configuration Overview](Configuration/Overview) |
| Understand Keep vs Discard | [Understanding Snapshots](Understanding-Snapshots) |
| Use the UI step-by-step | [Usage Guide](Usage-Guide) |
| Set up SQL Server permissions | [SQL Server Permissions](Configuration/SQL-Server-Permissions) |
| Fix problems | [Troubleshooting](Troubleshooting) |

---

## Three Ways to Run

| Method | Best for | Setup |
|--------|----------|--------|
| **Desktop app** | End users, quick setup | Download from [Releases](https://github.com/CaptainPalapa/SQLParrot/releases); configure in Settings |
| **Docker** | Server / self-hosted | `docker-compose up`; see [Docker Quick Start](Deployment/Docker/Quick-Start) |
| **npm dev** | Development, contributing | `npm run install:all` then `npm run dev` |

---

## Features at a Glance

- **Groups** – Organize databases into groups (e.g. by feature or environment)
- **Snapshots** – Create point-in-time snapshots; **Keep Changes** or **Discard Changes**
- **Profiles** – Multiple SQL Server connection profiles; switch between dev/staging/prod
- **History** – Operation history with user attribution
- **Themes** – Light/dark mode and several accent themes
- **Local metadata** – SQLite for groups, snapshots, history (no SQL Server metadata DB)

See [Features](Features) for the full list.

---

## Documentation Map

- **[Getting Started](Getting-Started)** – Install and run (Desktop, Docker, or npm)
- **[Usage Guide](Usage-Guide)** – Configure connection, create groups, manage snapshots
- **[Understanding Snapshots](Understanding-Snapshots)** – How Keep/Discard work, full-text caveats, scenarios
- **[Configuration](Configuration/Overview)** – Profiles, environment variables, permissions
- **[Deployment](Deployment/Docker/Quick-Start)** – Docker setup, persistence, troubleshooting
- **[Desktop App](Desktop-App)** – Tauri app install, config, and behavior
- **[Theme Browser](Theme-browser)** – Light/dark and accent themes
- **[Troubleshooting](Troubleshooting)** – Common issues and recovery
- **[FAQ](FAQ)** – Frequently asked questions

---

## Support

- **Issues:** [GitHub Issues](https://github.com/CaptainPalapa/SQLParrot/issues)
- **Releases:** [Releases](https://github.com/CaptainPalapa/SQLParrot/releases)
- **Source:** [GitHub Repository](https://github.com/CaptainPalapa/SQLParrot)

SQL Parrot is open source. See the main repository for license and contributing details.
