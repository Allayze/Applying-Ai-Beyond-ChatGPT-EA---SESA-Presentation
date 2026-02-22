# EA Presentation - n8n Workflow

## Requirements Review AI Agent Workflow

This n8n workflow demonstrates AI-powered systems engineering automation for requirements analysis. It was created for the Engineers Australia CPD session: "Applying AI Beyond ChatGPT in Engineering".

---

## Overview

The workflow contains multiple AI agents that work together to:

1. **Data Ingestion** - Import requirements from Google Sheets/Excel into PostgreSQL
2. **Requirements Reviewer** - Identify ambiguous requirements and suggest rewrites
3. **Interface Identifier** - Detect and classify system interfaces
4. **Verification Planner** - Assign verification methods (Test/Analysis/Inspection/Demonstration)
5. **Multi-Agent Orchestrator** - Coordinate multiple agents for complex tasks
6. **Local AI Example** - Demonstrate on-premise AI with Ollama

---

## Limitations

### Model Constraints

| Model | Context Window | Timeout Consideration |
|-------|---------------|----------------------|
| Google Gemini 2.5 Pro | 1M tokens | Long-running analysis may timeout |
| Claude Sonnet 4.5 | 200k tokens | Suitable for moderate requirement sets |
| Ollama (local) | Model-dependent | No external API limits |

### Known Limitations

- **n8n Chat Timeout**: Default chat trigger timeout is ~5 minutes. For large requirement sets (50+ requirements), consider:
  - Processing in batches of 10-15 requirements
  - Using "autonomous" mode for faster processing
  - Adjusting n8n timeout settings in environment variables

- **Memory**: The `memoryBufferWindow` retains last 10 messages. For long sessions, earlier context may be lost.

- **Database Performance**: Very large datasets (500+ rows) may cause slower responses from the PostgreSQL tool nodes.

---

## Prerequisites

Before importing this workflow, you need:

### 1. n8n Instance
- Self-hosted n8n (Docker recommended) or n8n Cloud account
- Version 1.0+ required for LangChain nodes

### 2. API Keys Required

| Service | Purpose | Where to Get |
|---------|---------|--------------|
| Google Cloud (Gemini API) | AI model for requirements analysis | [Google AI Studio](https://aistudio.google.com/apikey) |
| Anthropic (Claude API) | Orchestrator agent | [Anthropic Console](https://console.anthropic.com/) |
| Google Sheets API | Data import (optional) | [Google Cloud Console](https://console.cloud.google.com/) |
| Ollama (local) | Private AI option | [Ollama Download](https://ollama.com/download) |

### 3. PostgreSQL Database
- PostgreSQL 13+
- Database with appropriate permissions

---

## Step-by-Step Setup Guide

> **Important**: Throughout this guide, use your own naming conventions for containers, databases, and credentials. The examples shown are placeholders - replace them with names meaningful to your project.

### Step 1: Set Up PostgreSQL with Docker

Create a `docker-compose.yml` file:

> **Note**: Replace `your_container_name` and `your_database_name` with your own naming conventions. These are examples only.

```yaml
version: '3.8'
services:
  postgres:
    image: postgres:15
    container_name: your_container_name    # e.g., requirements_db, my_n8n_postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: your_secure_password_here
      POSTGRES_DB: your_database_name      # e.g., requirements_analysis, my_project_db
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped

volumes:
  postgres_data:
```

Run:
```bash
docker-compose up -d
```

### Step 2: Create the Database Schema

Connect to your PostgreSQL container and run:

```bash
# Replace with YOUR container name and database name from Step 1
docker exec -it your_container_name psql -U postgres -d your_database_name
```

Then execute:

```sql
-- Create the requirements table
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

-- Exit psql
\q
```

### Step 3: Get Google API Credentials

#### For Google Gemini API:
1. Go to [Google AI Studio](https://aistudio.google.com/)
2. Click "Get API Key"
3. Create a new API key or use existing
4. Copy the API key

#### For Google Sheets (Optional):
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing
3. Enable "Google Sheets API" and "Google Drive API"
4. Create OAuth 2.0 credentials (Desktop app type)
5. Download the JSON credentials file

### Step 4: Get Anthropic API Key

1. Go to [Anthropic Console](https://console.anthropic.com/)
2. Sign up or log in
3. Navigate to API Keys section
4. Create a new API key
5. Copy and store securely

### Step 5: Set Up Ollama (Optional - for Local AI)

> **Hardware Consideration**: Model size must match your available RAM/VRAM. Choose a model appropriate for your system:

| Model | Size | Min RAM | Best For |
|-------|------|---------|----------|
| `gemma2:2b` | ~1.5GB | 4GB | Low-end laptops |
| `mistral:7b` | ~4GB | 8GB | Mid-range systems |
| `llama3.2:8b` | ~5GB | 12GB | Standard desktops |
| `llama3.1:70b` | ~40GB | 48GB+ | High-end workstations/servers |

#### On Windows:
```powershell
# Download from https://ollama.com/download
# After installation, pull a model appropriate for your hardware:
ollama pull mistral        # 7B model, ~4GB
ollama pull gemma2:2b      # Lighter alternative for limited hardware
```

#### On Linux/Mac:
```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull mistral        # 7B model, ~4GB
ollama pull gemma2:2b      # Lighter alternative for limited hardware
```

> **Tip**: Run `ollama list` to see downloaded models. Use `ollama rm <model>` to free up space.

### Step 6: Import Workflow into n8n

1. Open your n8n instance
2. Go to Workflows > Import from File
3. Select `EA Presentation Complete View.json`
4. The workflow will appear with red credential indicators

### Step 7: Configure Credentials in n8n

Navigate to **Settings > Credentials** and create:

#### PostgreSQL Credential:
- **Name**: `Postgres account` (or any name you prefer)
- **Host**: `localhost` (or your Docker host IP)
- **Port**: `5432`
- **Database**: Your database name from Step 1
- **User**: `postgres`
- **Password**: Your password from docker-compose

#### Google Gemini API Credential:
- **Name**: `Google Gemini(PaLM) Api account`
- **API Key**: Your Gemini API key

#### Anthropic Credential:
- **Name**: `Anthropic account`
- **API Key**: Your Anthropic API key

#### Google Sheets OAuth (Optional):
- **Name**: `Google Sheets account 2`
- Follow OAuth2 flow with your Google Cloud credentials

#### Ollama Credential:
- **Name**: `Ollama account`
- **Base URL**: `http://localhost:11434`

### Step 8: Update Node Credentials

1. Open each node with a red warning indicator
2. Click on "Credentials"
3. Select your newly created credential
4. Save the workflow

---

## Usage

### Data Ingestion
1. Replace the Google Sheets node with your data source (Excel, CSV, etc.)
2. Click "Execute Workflow" on the manual trigger

### Requirements Review
1. Activate the workflow
2. Open the chat interface (embedded or webhook URL)
3. Type "Review requirements" for human-in-the-loop mode
4. Type "Review autonomously" for automatic processing

### Interface Identification
1. Use the separate Interface Reviewer chat trigger
2. Type "Identify interfaces" to start

### Verification Planning
1. Use the Verification Planning chat trigger
2. Type "Plan verification" for batch review mode

---

## Workflow Architecture

```
                    +-----------------------+
                    |   Manual Trigger or   |
                    |   Chat Trigger        |
                    +-----------+-----------+
                                |
           +--------------------+--------------------+
           |                    |                    |
    +------v------+      +------v------+      +------v------+
    | Requirements |      | Interface   |      |Verification |
    | Reviewer     |      | Identifier  |      | Planner     |
    +------+-------+      +------+------+      +------+------+
           |                    |                    |
           +--------------------+--------------------+
                                |
                    +-----------v-----------+
                    |    PostgreSQL DB      |
                    |   (requirements)      |
                    +-----------------------+
```

---

## Customization

### Using Different Models

Replace model nodes with alternatives:
- OpenAI GPT-4
- Azure OpenAI
- AWS Bedrock
- Local models via Ollama

### Adjusting Prompts

Each agent node contains a detailed system prompt. Modify these to:
- Add company-specific ambiguity rules
- Include domain terminology
- Adjust verification method logic

### Extending the Schema

Add columns to `requirements` table:
```sql
ALTER TABLE requirements
ADD COLUMN your_new_column VARCHAR(100);
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "No credentials" error | Recreate credentials and reassign to nodes |
| PostgreSQL connection refused | Check Docker is running (`docker ps`), verify port 5432 is exposed |
| Gemini API rate limit | Add delay between requests or upgrade API tier |
| Chat timeout | Process smaller batches, use autonomous mode |
| Ollama connection failed | Ensure Ollama service is running: `ollama serve` |

---

## Cost Considerations

| Service | Pricing Model | Estimate per 100 Requirements |
|---------|---------------|------------------------------|
| Google Gemini 2.5 Pro | Pay per token | ~$0.50 - $2.00 |
| Claude Sonnet 4.5 | Pay per token | ~$1.00 - $3.00 |
| Ollama (local) | Free (hardware cost) | $0 |

---

## Security Notes

- This workflow export contains **no API keys or secrets**
- Credential IDs are n8n internal references
- You must create your own credentials after import
- Store API keys securely using n8n's credential vault

---

## Support

- **n8n Documentation**: https://docs.n8n.io/
- **Google AI Studio**: https://aistudio.google.com/
- **Anthropic Docs**: https://docs.anthropic.com/
- **Ollama**: https://ollama.com/

---

## License

This workflow is provided for educational purposes as part of the Engineers Australia CPD session. Modify and use as needed for your projects.

---

*Created for EA CPD Session: "Applying AI Beyond ChatGPT in Engineering"*
*Presenter: Fabrice Theodore, Systems Engineering and AI Consultant*
