# Simple Configuration Approach

The simplest way to configure SQL Parrot - configure everything directly in the UI.

## When to Use

**Best for:**
- Quick setup
- Single SQL Server
- Desktop app users
- Users who prefer UI over file editing

## How It Works

- No `.env` file needed for SQL Server credentials
- Configure everything directly in the SQL Parrot UI (Settings > Profiles)
- Credentials are stored encrypted in the local SQLite database
- Perfect for desktop app users who want a simple setup

## Step-by-Step

1. **Launch SQL Parrot**
   - Desktop app: Double-click the application
   - Web UI: Open `http://localhost:3000`

2. **Go to Settings**
   - Click the **Settings** tab in the navigation

3. **Create a Profile**
   - Click **New Profile** button
   - Or edit an existing profile

4. **Enter SQL Server Details**
   - **Name**: Give your profile a descriptive name (e.g., "Development", "Production")
   - **Host**: `localhost` or your server address
   - **Port**: `1433` (default SQL Server port)
   - **Username**: Your SQL Server username
   - **Password**: Your SQL Server password
   - **Snapshot Path**: Path accessible to SQL Server
     - Windows: `C:\Snapshots`
     - Docker/Linux: `/var/opt/mssql/snapshots`
   - **Trust Certificate**: Check if using self-signed certificates

5. **Test Connection**
   - Click **Test Connection** to verify
   - Fix any errors before saving

6. **Save Profile**
   - Click **Save** to store the profile

## Benefits

- ✅ No file editing required
- ✅ Works immediately
- ✅ Simple for single-user setups
- ✅ Credentials encrypted in database

## Limitations

- Credentials stored in SQLite database (not in `.env`)
- Less convenient for multiple environments
- Harder to version control (database file)

## Note for Docker Users

For Docker deployments, you still need a `.env` file for application settings:
```env
NODE_ENV=production
PORT=3000
```

But SQL Server credentials can be configured via the UI using this approach.

## Related Topics

- [Environment Variables Approach](Configuration/Profiles/Environment-Variables) - Keep credentials in `.env`
- [Multiple Profiles](Configuration/Profiles/Multiple-Profiles) - Advanced multi-environment setup
- [SQL Server Permissions](Configuration/SQL-Server-Permissions) - Required permissions

