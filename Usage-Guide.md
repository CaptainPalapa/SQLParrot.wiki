# Usage Guide

Step-by-step workflow for using SQL Parrot after installation.

---

## 1. Configure connection

1. Open the **Settings** tab.
2. Create or edit a **profile**:
   - **Name** – e.g. “Development”, “Staging”
   - **Host** – SQL Server hostname or IP
   - **Port** – Usually 1433
   - **Username** / **Password**
   - **Snapshot path** – Path SQL Server can write to (e.g. `C:\Snapshots`, `/var/opt/mssql/snapshots`)
   - **Trust certificate** – On if using self-signed certs
3. Click **Test connection**.
4. Save.

If you use multiple environments, create a profile per environment and switch with the profile selector.

See [Configuration Overview](Configuration/Overview) and [SQL Server Permissions](Configuration/SQL-Server-Permissions).

---

## 2. Create database groups

Groups let you manage snapshots for a set of databases together.

1. On the **Dashboard**, click **New Group**.
2. Enter a **group name** (e.g. “Feature X”, “Test DBs”).
3. Add **database names**, comma-separated (e.g. `MyApp, MyApp_Log`).
4. Save.

Each database can belong to only one group. Groups are tied to the active profile.

---

## 3. Create snapshots

Create a point-in-time snapshot before risky changes.

1. Select a **group** on the Dashboard.
2. Click **Create Snapshot**.
3. Enter a **snapshot name** (e.g. “Before bulk update”, “Pre-migration”).
4. Confirm; watch progress in the UI.

Snapshots appear in the group with creation date and status.

---

## 4. Keep Changes vs Discard Changes

For each snapshot you get two actions:

- **Keep Changes** – You keep the database as it is now and **remove** this snapshot. Safe; no data change.
- **Discard Changes** – You **restore** the database to this snapshot’s state. Destructive: all changes after that snapshot are lost, and all other snapshots in the group are removed.

Use **Keep Changes** when you’re happy with the current state and no longer need that recovery point.  
Use **Discard Changes** when you want to roll back to that point in time (and understand the data loss).

Read [Understanding Snapshots](Understanding-Snapshots) before using Discard Changes.

---

## 5. History

The **History** tab shows:

- Operation type (create snapshot, Keep Changes, Discard Changes, etc.)
- Timestamp
- User (if configured)
- Success/failure

Use it to audit what was done and when.

---

## 6. Automatic checkpoints

After you **Discard Changes**, SQL Parrot:

1. Restores the database to the chosen snapshot.
2. Removes all snapshots in that group.
3. Creates a single new **“Automatic Checkpoint”** snapshot at the restored state.

So after a rollback you start from a clean state with one new recovery point. Sequence numbering resets (1, 2, 3…).

---

## 7. Theme browser

Click the palette icon in the header to open the theme browser:

- Browse all themes.
- Hover to preview.
- Click to apply and save.

Theme choice is persisted (e.g. in browser storage for web).

---

## 8. Refresh and cleanup

- **Refresh snapshots** – Syncs the UI with the actual snapshots on SQL Server (e.g. after manual changes or to see orphaned snapshots).
- **Cleanup / Verify** – Detects orphaned snapshots and lets you clean them. Use this if you see “orphaned snapshots” or after manual snapshot drops.

---

## Quick checklist

1. Settings → add profile → test connection → save  
2. Dashboard → New Group → add databases → save  
3. Select group → Create Snapshot → name it  
4. When satisfied with current state → **Keep Changes** on a snapshot to drop it  
5. When you need to roll back → **Discard Changes** on the snapshot for the desired point in time  
6. Use History to review operations  

For more on what snapshots capture and best practices, see [Understanding Snapshots](Understanding-Snapshots) and [Examples](Examples).
