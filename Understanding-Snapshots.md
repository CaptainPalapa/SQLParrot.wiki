# Understanding Snapshots

How SQL Server snapshots work in SQL Parrot and what **Keep Changes** vs **Discard Changes** mean.

---

## SQL Server snapshot support

| SQL Server version | Enterprise | Standard | Developer | Express |
|--------------------|:----------:|:--------:|:---------:|:-------:|
| 2016 SP1+          | ✅ | ✅ | ✅ | ✅ |
| 2017+              | ✅ | ✅ | ✅ | ✅ |
| 2016 pre-SP1       | ✅ | ❌ | ✅ | ❌ |

Snapshots are supported in **all editions** from SQL Server 2016 SP1 onward.

To check your version:

```sql
SELECT SERVERPROPERTY('ProductVersion') AS Version,
       SERVERPROPERTY('Edition') AS Edition,
       @@VERSION AS FullVersion;
```

---

## What snapshots capture

Snapshots capture the **full database state** at the page level.

| Captured | Not captured |
|----------|-------------|
| All table data, procedures, views, triggers, functions, indexes, schema, permissions | **Full-text catalogs** |

Each snapshot is a **complete** point-in-time copy; snapshots are not incremental or chained.

### Full-text search warning

**Full-text catalogs are not in snapshots.** After you **Discard Changes**, relational data is restored to the snapshot time, but full-text indexes still reflect the state before the restore. Full-text queries can be inconsistent.

**Workaround:** After restoring, rebuild full-text catalogs:

```sql
ALTER FULLTEXT CATALOG YourCatalogName REBUILD;
-- or
ALTER FULLTEXT INDEX ON YourTable START FULL POPULATION;
```

If full-text consistency is critical, consider temporal tables, log shipping, or traditional backups instead of snapshots.

---

## Keep Changes vs Discard Changes

| Operation | What it does | Effect on database | When to use |
|-----------|--------------|---------------------|-------------|
| **Keep Changes** | Removes only the snapshot | **None** – database unchanged | “I’m happy with current state; I don’t need this recovery point.” |
| **Discard Changes** | Restores DB to snapshot’s point in time | **Destructive** – all changes after that snapshot are lost | “I want to go back to this checkpoint.” |

- **Keep Changes** is safe: it only removes the recovery point; data is untouched.
- **Discard Changes** is destructive: every change after the snapshot (data and schema) is reverted or lost.

**Which snapshot to use when discarding:** You restore to **one** snapshot. To go back to an earlier point in time, choose **Discard Changes** on that **earlier** snapshot (the one with the date you want). All other snapshots in the group are removed as part of the restore.

---

## Why Discard Changes removes all snapshots

This is a **SQL Server requirement**. To run `RESTORE DATABASE [X] FROM DATABASE_SNAPSHOT = 'Y'`:

1. All other snapshots of that database must be dropped first.
2. The snapshot you restore from (Y) is consumed by the restore.

So when you **Discard Changes** in SQL Parrot, it drops all snapshots in that group, restores from the one you chose, then creates a single new “Automatic” checkpoint snapshot. You cannot keep other snapshots after a restore.

---

## Scenarios (short)

- **Keep Changes on one snapshot** – That snapshot is removed; database and other snapshots unchanged. You can still restore to any remaining snapshot.
- **Discard Changes to snapshot B** – Database is reverted to B’s state; all snapshots in the group are removed; a new automatic checkpoint is created. Data and schema changes after B are lost.
- **Discard Changes to the oldest snapshot (A)** – Same idea: you go back to A’s state; all snapshots are removed; one new checkpoint. Everything after A is lost.

---

## Schema and DDL

Snapshots include **full schema**: tables, columns, constraints, stored procedures, views, triggers, functions, indexes, permissions. **Discard Changes** restores all of that to the snapshot’s state. For example, if you change a stored procedure after creating a snapshot and then **Discard Changes**, you get the **old** version of the procedure.

---

## Snapshots and backup restore

SQL Server **will not restore a backup** if that database has any snapshots. You’ll see an error like:

```text
RESTORE cannot be performed on database 'MyDatabase' because it has one or more database snapshots.
```

**Fix:** Remove all snapshots for that database (e.g. **Keep Changes** on each in SQL Parrot, or use cleanup), then run your restore.

---

## Best practices

1. **Before risky work** – Create a snapshot before bulk updates, schema changes, migrations, or anything you might want to undo.
2. **Name snapshots clearly** – e.g. “Before bulk customer update”, “Pre-schema-migration-v2”.
3. **Remember:** Discard Changes is permanent for changes after the snapshot; Keep Changes only removes the recovery point.
4. **Test in dev first** – Try Keep/Discard on a non-production database if you’re unsure.

---

## Quick reference

| Goal | Action |
|------|--------|
| Remove a snapshot I don’t need | **Keep Changes** – database unchanged. |
| Undo changes and go back in time | **Discard Changes** – pick the snapshot for the point you want. All changes after that snapshot are lost; all group snapshots are removed. |
| Restore but keep other snapshots? | No. After Discard Changes, only one new automatic checkpoint remains. |
| I used Keep Changes by mistake | That recovery point is gone. You’d need another snapshot from the same time or a backup. |

For more detail and step-by-step scenarios, see the main repo: [docs/SNAPSHOT_BEHAVIOR.md](https://github.com/CaptainPalapa/SQLParrot/blob/main/docs/SNAPSHOT_BEHAVIOR.md).
