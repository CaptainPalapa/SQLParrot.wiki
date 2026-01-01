# Configuration Overview

SQL Parrot offers flexible configuration options to suit different use cases and deployment scenarios.

## Key Principle

**Profiles are the primary method** for managing SQL Server connections. Environment variables are optional and can be referenced in profiles using `${VAR_NAME}` syntax to keep sensitive credentials out of the SQLite database.

## Configuration Approaches

SQL Parrot supports three main configuration approaches:

### 1. Simple Approach
- Configure everything directly in the SQL Parrot UI
- No `.env` file needed for credentials
- Perfect for desktop app users and quick setup
- [Learn more →](Configuration/Profiles/Simple-Approach)

### 2. Medium Approach
- Define credentials in `.env` file
- Reference them in profiles using `${VAR_NAME}` syntax
- Keeps credentials out of database
- [Learn more →](Configuration/Profiles/Environment-Variables)

### 3. Advanced Approach
- Multiple profiles with shared and unique values
- Numbered variables for profile-specific settings
- Custom variable names
- [Learn more →](Configuration/Profiles/Multiple-Profiles)

## What Gets Configured?

### SQL Server Connection
- Host/Server address
- Port
- Username and password
- Trust certificate setting
- Snapshot storage path

### Application Settings
- Environment (production/development)
- Port configuration
- User identification for audit trail
- UI password protection

## Where Configuration is Stored

### Profiles (SQLite Database)
- Profile definitions and settings
- Encrypted credentials (if using Simple approach)
- Profile-specific configurations

### Environment Variables (.env file)
- SQL Server credentials (if using Medium/Advanced approach)
- Application settings
- Custom variables for substitution

## Quick Decision Guide

**Choose Simple if:**
- You're using the desktop app
- You have a single SQL Server
- You want the easiest setup

**Choose Medium if:**
- You're using Docker
- You want credentials in `.env` (not database)
- You have one or two SQL Servers

**Choose Advanced if:**
- You have multiple SQL Server environments
- You need different credentials per environment
- You want to share common settings across profiles

## Next Steps

- [Profiles](Configuration/Profiles/Simple-Approach) - Learn about profile configuration
- [Environment Variables](Configuration/Environment-Variables) - Using env vars in profiles
- [SQL Server Permissions](Configuration/SQL-Server-Permissions) - Required permissions setup

