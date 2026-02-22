# PostgreSQL Docker Setup Guide

Complete setup instructions for running PostgreSQL in Docker for the n8n AI workflow.

---

## Before You Start

Replace these placeholders with your own values throughout this guide:

| Placeholder | Example | Description |
|-------------|---------|-------------|
| `YOUR_CONTAINER_NAME` | `requirements_db` | Docker container name |
| `YOUR_DATABASE_NAME` | `requirements_analysis` | PostgreSQL database name |
| `YOUR_PASSWORD` | `mysecurepassword` | Database password |

---

## Windows (Command Prompt / CMD)

### Step 1: Create and Start PostgreSQL Container

```cmd
docker run -d ^
  --name YOUR_CONTAINER_NAME ^
  -e POSTGRES_USER=postgres ^
  -e POSTGRES_PASSWORD=YOUR_PASSWORD ^
  -e POSTGRES_DB=YOUR_DATABASE_NAME ^
  -p 5432:5432 ^
  -v postgres_data:/var/lib/postgresql/data ^
  --restart unless-stopped ^
  postgres:15
```

### Step 2: Verify Container is Running

```cmd
docker ps
```

### Step 3: Connect to Database

```cmd
docker exec -it YOUR_CONTAINER_NAME psql -U postgres -d YOUR_DATABASE_NAME
```

### Step 4: Create Schema (Run Inside psql)

```sql
CREATE TABLE requirements (
    id SERIAL PRIMARY KEY,
    req_id VARCHAR(50),
    requirement_text TEXT,
    priority VARCHAR(100),
    category VARCHAR(100),
    ambiguity TEXT,
    ambiguity_flag BOOLEAN,
    ambiguity_type VARCHAR(100),
    ambiguity_reason TEXT,
    suggested_rewrite TEXT,
    engineer_decision VARCHAR(20),
    has_interface BOOLEAN,
    interface_id VARCHAR(20),
    interface_type VARCHAR(50),
    system_a VARCHAR(150),
    system_b VARCHAR(150),
    verification_method VARCHAR(50),
    verification_details TEXT,
    last_analyzed TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Step 5: Exit psql

```
\q
```

### Useful Commands (CMD)

```cmd
REM Check running containers
docker ps

REM Stop container
docker stop YOUR_CONTAINER_NAME

REM Start container
docker start YOUR_CONTAINER_NAME

REM View logs
docker logs YOUR_CONTAINER_NAME

REM Remove container (data preserved in volume)
docker rm YOUR_CONTAINER_NAME

REM Remove container AND data
docker rm YOUR_CONTAINER_NAME
docker volume rm postgres_data
```

---

## Windows (PowerShell)

### Step 1: Create and Start PostgreSQL Container

```powershell
docker run -d `
  --name YOUR_CONTAINER_NAME `
  -e POSTGRES_USER=postgres `
  -e POSTGRES_PASSWORD=YOUR_PASSWORD `
  -e POSTGRES_DB=YOUR_DATABASE_NAME `
  -p 5432:5432 `
  -v postgres_data:/var/lib/postgresql/data `
  --restart unless-stopped `
  postgres:15
```

### Step 2: Verify Container is Running

```powershell
docker ps
```

### Step 3: Connect to Database

```powershell
docker exec -it YOUR_CONTAINER_NAME psql -U postgres -d YOUR_DATABASE_NAME
```

### Step 4: Create Schema

Same SQL as above - copy and paste into psql.

### Useful Commands (PowerShell)

```powershell
# Check running containers
docker ps

# Stop container
docker stop YOUR_CONTAINER_NAME

# Start container
docker start YOUR_CONTAINER_NAME

# View logs
docker logs YOUR_CONTAINER_NAME

# Remove container (data preserved in volume)
docker rm YOUR_CONTAINER_NAME

# Remove container AND data
docker rm YOUR_CONTAINER_NAME
docker volume rm postgres_data
```

---

## Linux / macOS (Bash)

### Step 1: Create and Start PostgreSQL Container

```bash
docker run -d \
  --name YOUR_CONTAINER_NAME \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=YOUR_PASSWORD \
  -e POSTGRES_DB=YOUR_DATABASE_NAME \
  -p 5432:5432 \
  -v postgres_data:/var/lib/postgresql/data \
  --restart unless-stopped \
  postgres:15
```

### Step 2: Verify Container is Running

```bash
docker ps
```

### Step 3: Connect to Database

```bash
docker exec -it YOUR_CONTAINER_NAME psql -U postgres -d YOUR_DATABASE_NAME
```

### Step 4: Create Schema

Same SQL as above - copy and paste into psql.

### Useful Commands (Bash)

```bash
# Check running containers
docker ps

# Stop container
docker stop YOUR_CONTAINER_NAME

# Start container
docker start YOUR_CONTAINER_NAME

# View logs
docker logs YOUR_CONTAINER_NAME

# Follow logs in real-time
docker logs -f YOUR_CONTAINER_NAME

# Remove container (data preserved in volume)
docker rm YOUR_CONTAINER_NAME

# Remove container AND data
docker rm YOUR_CONTAINER_NAME
docker volume rm postgres_data

# Execute SQL directly without entering psql
docker exec -it YOUR_CONTAINER_NAME psql -U postgres -d YOUR_DATABASE_NAME -c "SELECT COUNT(*) FROM requirements;"
```

---

## One-Liner Commands

### Create Table (Single Command)

```bash
docker exec -it YOUR_CONTAINER_NAME psql -U postgres -d YOUR_DATABASE_NAME -c "
CREATE TABLE IF NOT EXISTS requirements (
    id SERIAL PRIMARY KEY,
    req_id VARCHAR(50),
    requirement_text TEXT,
    priority VARCHAR(100),
    category VARCHAR(100),
    ambiguity TEXT,
    ambiguity_flag BOOLEAN,
    ambiguity_type VARCHAR(100),
    ambiguity_reason TEXT,
    suggested_rewrite TEXT,
    engineer_decision VARCHAR(20),
    has_interface BOOLEAN,
    interface_id VARCHAR(20),
    interface_type VARCHAR(50),
    system_a VARCHAR(150),
    system_b VARCHAR(150),
    verification_method VARCHAR(50),
    verification_details TEXT,
    last_analyzed TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);"
```

### Reset Table (DROP and CREATE)

```bash
docker exec -it YOUR_CONTAINER_NAME psql -U postgres -d YOUR_DATABASE_NAME -c "
DROP TABLE IF EXISTS requirements CASCADE;
CREATE TABLE requirements (
    id SERIAL PRIMARY KEY,
    req_id VARCHAR(50),
    requirement_text TEXT,
    priority VARCHAR(100),
    category VARCHAR(100),
    ambiguity TEXT,
    ambiguity_flag BOOLEAN,
    ambiguity_type VARCHAR(100),
    ambiguity_reason TEXT,
    suggested_rewrite TEXT,
    engineer_decision VARCHAR(20),
    has_interface BOOLEAN,
    interface_id VARCHAR(20),
    interface_type VARCHAR(50),
    system_a VARCHAR(150),
    system_b VARCHAR(150),
    verification_method VARCHAR(50),
    verification_details TEXT,
    last_analyzed TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);"
```

---

## Docker Compose Alternative

Create a `docker-compose.yml` file:

```yaml
version: '3.8'
services:
  postgres:
    image: postgres:15
    container_name: YOUR_CONTAINER_NAME
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: YOUR_PASSWORD
      POSTGRES_DB: YOUR_DATABASE_NAME
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped

volumes:
  postgres_data:
```

Then run:

```bash
# Start
docker-compose up -d

# Stop
docker-compose down

# Stop and remove volumes (deletes data!)
docker-compose down -v
```

---

## Troubleshooting

### Port Already in Use

```bash
# Find what's using port 5432
# Windows:
netstat -ano | findstr :5432

# Linux/macOS:
lsof -i :5432

# Use different port (change 5433 to any available port):
docker run -d --name YOUR_CONTAINER_NAME -p 5433:5432 ...
```

### Permission Denied (Linux)

```bash
# Add user to docker group
sudo usermod -aG docker $USER
# Then log out and back in
```

### Container Won't Start

```bash
# Check logs
docker logs YOUR_CONTAINER_NAME

# Remove and recreate
docker rm YOUR_CONTAINER_NAME
docker run -d ...
```

### Reset Everything

```bash
# Stop all containers
docker stop $(docker ps -aq)

# Remove all containers
docker rm $(docker ps -aq)

# Remove postgres volume
docker volume rm postgres_data
```

---

## Connection Strings

### For n8n

| Field | Value |
|-------|-------|
| Host | `localhost` |
| Port | `5432` |
| Database | `YOUR_DATABASE_NAME` |
| User | `postgres` |
| Password | `YOUR_PASSWORD` |

### For Claude Desktop MCP

```
postgresql://postgres:YOUR_PASSWORD@localhost:5432/YOUR_DATABASE_NAME
```

### For psql Client

```bash
psql -h localhost -p 5432 -U postgres -d YOUR_DATABASE_NAME
```

### For Python (psycopg2)

```python
import psycopg2

conn = psycopg2.connect(
    host="localhost",
    port=5432,
    database="YOUR_DATABASE_NAME",
    user="postgres",
    password="YOUR_PASSWORD"
)
```

---

## Related Documentation

- [n8n Workflow README](../04%20n8n%20workflows/README.md)
- [Claude Desktop MCP Setup](../05%20Agent%20Prompts/README.md)

---

*Created for EA CPD Session: "Applying AI Beyond ChatGPT in Engineering"*
