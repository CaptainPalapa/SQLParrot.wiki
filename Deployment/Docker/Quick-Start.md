# Docker Quick Start

Get SQL Parrot running with Docker in minutes.

## Prerequisites

- Docker and Docker Compose installed
- SQL Server instance accessible
- Basic familiarity with Docker

## Quick Setup

1. **Copy the example files:**
   ```bash
   cp docker-compose.example.yml docker-compose.yml
   cp env.example .env
   ```

2. **Configure SQL Server connection (choose one approach):**

   **Option A: Use Profiles UI (Simple - No .env needed for credentials)**
   - Start SQL Parrot: `docker-compose up -d`
   - Open `http://localhost:3000`
   - Go to Settings > Profiles
   - Create a profile with your SQL Server details directly

   **Option B: Use .env file (Recommended for Docker)**
   - Edit `.env` with your SQL Server connection details:
   ```env
   # Application Settings (Required for Docker)
   NODE_ENV=production
   PORT=3000

   # SQL Server Connection (Optional - only if using in profiles)
   SQL_SERVER=host.docker.internal
   SQL_PORT=1433
   SQL_USERNAME=your_username_here
   SQL_PASSWORD=your_password_here
   SQL_TRUST_CERTIFICATE=true
   SNAPSHOT_PATH=/var/opt/mssql/snapshots
   ```
   - Then create profiles in the UI using `${VAR_NAME}` syntax (e.g., Host: `${SQL_SERVER}`)

3. **Start SQL Parrot:**
   ```bash
   docker-compose up -d
   ```

4. **Access the application:**
   - Open your browser to `http://localhost:3000`

## What's Next?

- [Connection Scenarios](Deployment/Docker/Connection-Scenarios) - How to connect to different SQL Server setups
- [Compose Configuration](Deployment/Docker/Compose-Configuration) - Detailed Docker Compose setup
- [Data Persistence](Deployment/Docker/Data-Persistence) - Managing volumes and data storage
- [Troubleshooting](Deployment/Docker/Troubleshooting) - Common issues and solutions

