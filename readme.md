# CockroachDB Local Development Setup with Docker

A complete guide to running CockroachDB locally with resource constraints, perfect for development and testing.

## What is This?

CockroachDB is a PostgreSQL-compatible distributed database. This setup runs a single-node instance in Docker with limited CPU and memory, ideal for local development without consuming too many system resources.

## Why CockroachDB?

- **PostgreSQL Compatible**: Works with most PostgreSQL tools and drivers
- **Lightweight**: Can run with minimal resources
- **Easy Setup**: One Docker command to get started
- **Production-like**: Test with the same database you use in production

## Prerequisites

Before you begin, make sure you have:
- Docker installed and running
- Docker Compose installed (usually comes with Docker Desktop)
- Basic terminal/command line knowledge

## Project Structure

```
cockroachdb-setup/
├── docker-compose.yml
└── backups/ (optional, for storing backup files)
```

## Installation Steps

### 1. Create Your Project Folder

```bash
mkdir cockroachdb-setup
cd cockroachdb-setup
```

### 2. Create docker-compose.yml

Create a file named `docker-compose.yml` with the following content:

```yaml
version: '3.8'

services:
  cockroachdb:
    image: cockroachdb/cockroach:latest
    container_name: cockroachdb
    command: start-single-node --insecure
    ports:
      - "26257:26257"  # PostgreSQL wire protocol
      - "8080:8080"    # Admin UI
    volumes:
      - cockroach-data:/cockroach/cockroach-data
    environment:
      - COCKROACH_DATABASE=mydb
      - COCKROACH_USER=root
    deploy:
      resources:
        limits:
          cpus: '1.0'      # Limit to 1 CPU core
          memory: 512M      # Limit to 512MB RAM
        reservations:
          cpus: '0.5'
          memory: 256M
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health?ready=1"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  cockroach-data:
```

**Understanding the Configuration:**

- **ports**: Exposes CockroachDB on port 26257 (PostgreSQL protocol) and Admin UI on 8080
- **cpus: '1.0'**: Limits the container to use maximum 1 CPU core
- **memory: 512M**: Limits RAM usage to 512MB (adjust based on your needs)
- **--insecure**: Runs without TLS for local development (never use in production!)
- **volumes**: Persists data even when container is stopped

### 3. Start CockroachDB

```bash
docker-compose up -d
```

The `-d` flag runs it in the background (detached mode).

**Verify it's running:**
```bash
docker ps
```

You should see a container named `cockroachdb` with status "Up".

### 4. Create Your Database

```bash
docker exec -it cockroachdb ./cockroach sql --insecure -e "CREATE DATABASE mydb;"
```

**What this does:**
- `docker exec`: Executes a command inside the container
- `-it`: Interactive terminal mode
- `./cockroach sql`: Opens CockroachDB SQL client
- `--insecure`: Connects without TLS
- `-e`: Executes the SQL command directly

## Connecting to Your Database

### Option 1: CockroachDB Web UI (Recommended for Beginners)

1. Open your browser
2. Navigate to: `http://localhost:8080`
3. Click on "SQL" in the left sidebar
4. Start running queries!

**Features:**
- Visual query editor
- Database metrics and monitoring
- Easy table browsing
- No additional software needed

### Option 2: DBeaver (Best for Database Management)

1. Download DBeaver Community: https://dbeaver.io/
2. Install and open DBeaver
3. Click "New Database Connection"
4. Select "PostgreSQL"
5. Enter connection details:
   - **Host**: localhost
   - **Port**: 26257
   - **Database**: mydb
   - **Username**: root
   - **Password**: (leave empty)
6. Click "Test Connection" then "Finish"

**Why DBeaver?**
- pgAdmin has compatibility issues with CockroachDB
- DBeaver fully supports CockroachDB
- Better user interface and features

### Option 3: Command Line SQL Shell

```bash
docker exec -it cockroachdb ./cockroach sql --insecure --database=mydb
```

Type SQL queries directly. Exit with `\q` or Ctrl+D.

## Connection Strings for Your Application

Use these in your project code:

### Node.js / JavaScript
```javascript
const connectionString = 'postgresql://root@localhost:26257/mydb?sslmode=disable';

// With pg library
const { Pool } = require('pg');
const pool = new Pool({
  connectionString: connectionString
});
```

### Python
```python
import psycopg2

conn = psycopg2.connect(
    host="localhost",
    port=26257,
    database="mydb",
    user="root",
    sslmode="disable"
)
```

### .NET / C#
```csharp
var connectionString = "Host=localhost;Port=26257;Database=mydb;Username=root;SSL Mode=Disable;";
```

### Java (JDBC)
```java
String url = "jdbc:postgresql://localhost:26257/mydb?sslmode=disable";
Connection conn = DriverManager.getConnection(url, "root", "");
```

### Go
```go
import "database/sql"
import _ "github.com/lib/pq"

connStr := "postgresql://root@localhost:26257/mydb?sslmode=disable"
db, err := sql.Open("postgres", connStr)
```

## Restoring Production Backup

### From SQL Dump File

```bash
docker exec -i cockroachdb ./cockroach sql --insecure --database=mydb < /path/to/backup.sql
```

**Step by step:**
1. Place your `backup.sql` file in your project folder
2. Run the command above (replace `/path/to/backup.sql` with actual path)
3. Wait for import to complete

### From PostgreSQL pg_dump

```bash
cat backup.sql | docker exec -i cockroachdb ./cockroach sql --insecure --database=mydb
```

### Large Backup Files

For large backups, copy the file into the container first:

```bash
# Copy backup into container
docker cp backup.sql cockroachdb:/tmp/backup.sql

# Restore from inside container
docker exec -it cockroachdb ./cockroach sql --insecure --database=mydb < /tmp/backup.sql
```

### Handling Compatibility Issues

CockroachDB doesn't support all PostgreSQL features. If you encounter errors:

1. **Remove PostgreSQL-specific extensions:**
   - Edit your backup file
   - Remove lines with `CREATE EXTENSION`
   - Remove references to `pg_catalog`, `pg_stat_*`, etc.

2. **Use compatible data types:**
   - Replace `SERIAL` with `INT DEFAULT unique_rowid()`
   - Check CockroachDB docs for supported types

3. **Test with small dataset first:**
   ```bash
   head -n 100 backup.sql > test_backup.sql
   docker exec -i cockroachdb ./cockroach sql --insecure --database=mydb < test_backup.sql
   ```

## Useful Commands

### Check Container Status
```bash
docker ps
docker logs cockroachdb
```

### Stop Database
```bash
docker-compose down
```

### Stop and Remove All Data
```bash
docker-compose down -v
```
⚠️ Warning: This deletes all your data!

### Restart Database
```bash
docker-compose restart
```

### View Real-time Logs
```bash
docker logs -f cockroachdb
```

### Access SQL Shell
```bash
docker exec -it cockroachdb ./cockroach sql --insecure --database=mydb
```

### Create Backup
```bash
docker exec -it cockroachdb ./cockroach dump mydb --insecure > backup_$(date +%Y%m%d).sql
```

### Check Database Size
```bash
docker exec -it cockroachdb ./cockroach sql --insecure -e "SELECT pg_size_pretty(pg_database_size('mydb'));"
```

## Resource Management

### Adjusting Memory Limits

Edit `docker-compose.yml` memory values:

```yaml
memory: 1G    # For larger datasets
memory: 256M  # For minimal usage
```

Then restart:
```bash
docker-compose down
docker-compose up -d
```

### Adjusting CPU Limits

```yaml
cpus: '2.0'   # Use 2 CPU cores
cpus: '0.5'   # Use half a CPU core
```

### Checking Resource Usage

```bash
docker stats cockroachdb
```

Shows real-time CPU, memory, and network usage.

## Troubleshooting

### Port Already in Use

If you see "port is already allocated":

```bash
# Find what's using the port
lsof -i :26257  # macOS/Linux
netstat -ano | findstr :26257  # Windows

# Change the port in docker-compose.yml
ports:
  - "26258:26257"  # Use different external port
```

### Container Won't Start

```bash
# Check logs
docker logs cockroachdb

# Remove old container
docker rm -f cockroachdb

# Start fresh
docker-compose up -d
```

### Cannot Connect from Application

1. Verify container is running: `docker ps`
2. Check port is exposed: `docker port cockroachdb`
3. Test connection: `telnet localhost 26257`
4. Ensure `sslmode=disable` in connection string
5. Check firewall settings

### Database Connection Timeout

Increase healthcheck timeout in `docker-compose.yml`:

```yaml
healthcheck:
  interval: 30s
  timeout: 10s
  retries: 10
```

### Out of Memory Errors

Increase memory limit:

```yaml
memory: 1G  # or higher
```

## Best Practices

1. **Development Only**: This insecure setup is for local development only
2. **Regular Backups**: Create backups before major changes
3. **Version Control**: Commit your `docker-compose.yml` to git
4. **Data Persistence**: Don't use `-v` flag when stopping (use `down` without `-v`)
5. **Resource Monitoring**: Regularly check `docker stats` to ensure adequate resources

## Next Steps

- Explore CockroachDB features: https://www.cockroachlabs.com/docs/
- Learn SQL optimization for CockroachDB
- Set up automated backups
- Configure production-ready deployment with TLS

## Need Help?

- CockroachDB Docs: https://www.cockroachlabs.com/docs/
- Community Forum: https://forum.cockroachlabs.com/
- Docker Docs: https://docs.docker.com/

---

**You're all set!** Your local CockroachDB instance is ready for development. Happy coding! 🚀