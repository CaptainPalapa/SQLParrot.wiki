# Examples

Example workflows and naming ideas for SQL Parrot.

---

## When to create a snapshot

Create a snapshot **before**:

- Bulk `UPDATE` or `DELETE`
- Schema changes (`ALTER TABLE`, new columns, constraints)
- Stored procedure or view changes
- Data migrations or scripts
- Any change you might want to undo

---

## Naming snapshots

Use names that tell you what state they represent.

| Good names | Avoid |
|------------|--------|
| `Before bulk customer update` | `snapshot1` |
| `Pre-schema-migration-v2` | `backup` |
| `Working state - feature complete` | `test` |
| `Before risky script 2024-03-08` | `snap` |

---

## Example workflow: feature branch

1. Create a group **“Feature-X”** with databases `MyApp`, `MyApp_Log`.
2. Create snapshot **“Clean baseline”**.
3. Do development (schema, data, procedures).
4. Create snapshot **“Before risky migration”**.
5. Run migration.
6. If something goes wrong → **Discard Changes** to “Before risky migration”.
7. If all is good → **Keep Changes** on “Before risky migration” when you no longer need that recovery point.

---

## Example workflow: testing a script

1. Create a group **“Test DBs”** with the database you’ll test on.
2. Create snapshot **“Before script run”**.
3. Run your script.
4. If results are wrong → **Discard Changes** to “Before script run”, then fix the script and try again.
5. If results are correct → **Keep Changes** on “Before script run” (or keep it if you want to rerun tests from the same baseline).

---

## Example: multiple environments

1. Create profiles **“Dev”**, **“Staging”**, **“Prod”** (or use `.env` variables and reference them in profiles).
2. Create a group per environment, e.g. **“Dev – MyApp”**, **“Staging – MyApp”**.
3. Switch profile when you switch environment; create and manage snapshots per group as needed.

---

## Group ideas

- **By feature** – e.g. “Feature-X”, “Feature-Y”
- **By task** – e.g. “Migration March 2024”, “Bulk update”
- **By risk** – e.g. “High-risk DBs”, “Safe to rollback”
- **By environment** – e.g. “Dev”, “Staging” (with matching profiles)

---

## Important reminders

- **Discard Changes** is permanent for changes after the snapshot; there is no undo.
- **Keep Changes** only removes the snapshot; it does not change the database.
- One **Discard Changes** restores to a single snapshot and removes all others in that group.
- Test **Discard Changes** on a non-production database first if you’re unsure.

For more on behavior and scenarios, see [Understanding Snapshots](Understanding-Snapshots) and the [Usage Guide](Usage-Guide).
