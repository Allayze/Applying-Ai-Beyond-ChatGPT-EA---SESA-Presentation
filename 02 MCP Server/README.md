# Claude Desktop MCP Configuration Guide

This guide explains how to configure Claude Desktop with Model Context Protocol (MCP) to connect to a PostgreSQL database running in Docker.

---

## What is MCP?

Model Context Protocol (MCP) allows Claude Desktop to interact with external tools and data sources directly. With the PostgreSQL MCP server, Claude can:

- Query your database
- Analyze data in real-time
- Execute SQL statements
- Understand your schema automatically

---

## Prerequisites

1. **Claude Desktop** installed ([Download](https://claude.ai/download))
2. **Docker** running with PostgreSQL container (see [n8n workflows README](../04%20n8n%20workflows/README.md))
3. **Node.js 18+** installed ([Download](https://nodejs.org/))
4. **npx** available (comes with Node.js)

---

## Step-by-Step Configuration

### Step 1: Verify Your PostgreSQL Container is Running

```bash
docker ps
```

You should see your PostgreSQL container running. Note the port (default: 5432).

Test the connection:
```bash
docker exec -it your_container_name psql -U postgres -d your_database_name -c "SELECT 1;"
```

### Step 2: Locate Claude Desktop Configuration File

The configuration file location depends on your operating system:

| OS | Configuration File Path |
|----|------------------------|
| **Windows** | `%APPDATA%\Claude\claude_desktop_config.json` |
| **macOS** | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| **Linux** | `~/.config/Claude/claude_desktop_config.json` |

#### On Windows:
```powershell
# Open the config folder
explorer %APPDATA%\Claude

# Or create/edit the file directly
notepad %APPDATA%\Claude\claude_desktop_config.json
```

#### On macOS/Linux:
```bash
# Create directory if it doesn't exist
mkdir -p ~/Library/Application\ Support/Claude

# Edit the config file
code ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

### Step 3: Configure the PostgreSQL MCP Server

Edit `claude_desktop_config.json` with the following content:

```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://postgres:your_password_here@localhost:5432/your_database_name"
      ]
    }
  }
}
```

#### Configuration Breakdown:

| Field | Description |
|-------|-------------|
| `postgres` | Name of the MCP server (can be any identifier) |
| `command` | Uses `npx` to run the package without installing |
| `args` | Connection string for PostgreSQL |

#### Connection String Format:
```
postgresql://USERNAME:PASSWORD@HOST:PORT/DATABASE
```

**Example** (replace with your values):
```
postgresql://postgres:mysecretpassword@localhost:5432/requirements_db
```

### Step 4: Restart Claude Desktop

1. Fully quit Claude Desktop (check system tray/menu bar)
2. Relaunch Claude Desktop
3. The MCP server will start automatically

### Step 5: Verify the Connection

In Claude Desktop, you should see a tools icon (hammer) indicating MCP is active. Try asking:

> "What tables exist in my database?"

Or:

> "Show me the schema for the requirements table"

---

## Advanced Configuration

### Multiple Databases

You can configure multiple PostgreSQL connections:

```json
{
  "mcpServers": {
    "requirements_db": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://postgres:password1@localhost:5432/requirements_db"
      ]
    },
    "analytics_db": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://postgres:password2@localhost:5433/analytics_db"
      ]
    }
  }
}
```

### Adding Other MCP Servers

You can combine PostgreSQL with other MCP servers:

```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://postgres:your_password@localhost:5432/your_database"
      ]
    },
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/path/to/your/project"
      ]
    },
    "github": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-github"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "your_github_token"
      }
    }
  }
}
```

### Using Environment Variables (Recommended for Security)

Instead of hardcoding passwords, use environment variables:

#### On Windows (PowerShell):
```powershell
# Set environment variable permanently
[System.Environment]::SetEnvironmentVariable("PG_CONNECTION_STRING", "postgresql://postgres:yourpassword@localhost:5432/yourdb", "User")
```

#### On macOS/Linux:
```bash
# Add to ~/.bashrc or ~/.zshrc
export PG_CONNECTION_STRING="postgresql://postgres:yourpassword@localhost:5432/yourdb"
```

Then reference in config:
```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres"
      ],
      "env": {
        "DATABASE_URL": "${PG_CONNECTION_STRING}"
      }
    }
  }
}
```

---

## Docker Network Considerations

### If Claude Desktop Can't Connect

When PostgreSQL runs in Docker, `localhost` should work if ports are exposed. If not:

1. **Check port mapping**:
   ```bash
   docker port your_container_name
   ```

2. **Try host.docker.internal** (Docker Desktop on Windows/Mac):
   ```
   postgresql://postgres:password@host.docker.internal:5432/database
   ```

3. **Use container IP** (find with):
   ```bash
   docker inspect your_container_name | grep IPAddress
   ```

### Firewall Issues (Windows)

If connection fails, ensure PostgreSQL port is allowed:
```powershell
# Run as Administrator
netsh advfirewall firewall add rule name="PostgreSQL" dir=in action=allow protocol=TCP localport=5432
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| MCP tools not appearing | Restart Claude Desktop completely (quit from system tray) |
| Connection refused | Check Docker is running: `docker ps` |
| Authentication failed | Verify password in connection string matches docker-compose |
| npx not found | Install Node.js 18+ and restart terminal |
| Timeout errors | Check if database has data; empty databases may timeout |
| Permission denied | Ensure PostgreSQL user has read permissions on tables |

### View MCP Logs

#### On Windows:
```powershell
type %APPDATA%\Claude\logs\mcp*.log
```

#### On macOS:
```bash
cat ~/Library/Logs/Claude/mcp*.log
```

---

## Security Notes

- **Never commit** `claude_desktop_config.json` with real passwords to version control
- Use environment variables for sensitive credentials
- For shared projects, provide a template config file instead:
  ```
  claude_desktop_config.template.json
  ```
- Add the real config to `.gitignore`:
  ```
  claude_desktop_config.json
  ```

---

## Example Prompts After Setup

Once configured, try these prompts in Claude Desktop:

1. **Schema exploration**:
   > "List all tables in the database and their columns"

2. **Data analysis**:
   > "How many requirements are flagged as ambiguous?"

3. **Complex queries**:
   > "Show me all requirements with interface type 'DATA' grouped by system_a"

4. **Data entry**:
   > "Insert a new requirement with ID 'REQ-001' and text 'System must respond within 2 seconds'"

---

## Available MCP Servers

For reference, here are other useful MCP servers:

| Server | Package | Use Case |
|--------|---------|----------|
| PostgreSQL | `@modelcontextprotocol/server-postgres` | Database access |
| Filesystem | `@modelcontextprotocol/server-filesystem` | File operations |
| GitHub | `@modelcontextprotocol/server-github` | Repository access |
| Slack | `@modelcontextprotocol/server-slack` | Slack integration |
| Google Drive | `@modelcontextprotocol/server-gdrive` | Document access |

Full list: https://github.com/modelcontextprotocol/servers

---

## Related Documentation

- [MCP Official Documentation](https://modelcontextprotocol.io/)
- [Claude Desktop Download](https://claude.ai/download)
- [PostgreSQL MCP Server](https://github.com/modelcontextprotocol/servers/tree/main/src/postgres)

---

*Created for EA CPD Session: "Applying AI Beyond ChatGPT in Engineering"*
