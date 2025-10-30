# Local Database Setup Instructions

## Option 1: Use SQLite (Easiest for Local Development)

1. Install SQLite:
   - Windows: Download from https://www.sqlite.org/download.html
   - Or use: `npm install sqlite3`

2. Update your database connection in server/db.ts:
   ```typescript
   import { drizzle } from 'drizzle-orm/better-sqlite3';
   import Database from 'better-sqlite3';
   
   const sqlite = new Database('local.db');
   export const db = drizzle(sqlite, schema);
   ```

## Option 2: Use PostgreSQL Locally

1. Install PostgreSQL:
   - Windows: Download from https://www.postgresql.org/download/windows/
   - Or use Docker: `docker run --name postgres -e POSTGRES_PASSWORD=password -p 5432:5432 -d postgres`

2. Create database:
   ```sql
   CREATE DATABASE bookwormhub_local;
   ```

3. Update DATABASE_URL in .env:
   ```
   DATABASE_URL=postgresql://username:password@localhost:5432/bookwormhub_local
   ```

## Option 3: Use In-Memory Database (For Testing)

1. Install: `npm install better-sqlite3`
2. Use in-memory database for quick testing

## Run Database Migrations

After setting up database:
```bash
npm run db:push
```
