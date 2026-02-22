# Applying AI Beyond ChatGPT in Engineering

**Engineers Australia CPD Session Materials**

**Fabrice Theodore** | Systems Engineering and AI Consultant

**[www.allayze.com.au](https://www.allayze.com.au)** | [LinkedIn](https://www.linkedin.com/in/fabricetheodore/) | [Allayze](https://www.linkedin.com/company/allayze/) | [GitHub](https://github.com/Allayze/Applying-Ai-Beyond-ChatGPT-EA---SESA-Presentation)

---

This repository contains presentation materials, workflows, and resources demonstrating practical AI applications for systems engineering beyond basic chat interfaces.

---

## Overview

This session explores how engineers can leverage AI tools for real engineering workflows:

- **AI Agents** - Specialized assistants that perform multi-step engineering tasks
- **Visual Workflow Automation** - No-code AI pipelines with n8n
- **Model Context Protocol (MCP)** - Connect Claude Desktop directly to databases
- **Private AI** - Run models locally with Ollama for sensitive data

The included n8n workflow demonstrates AI-powered requirements analysis with three specialized agents working together.

---

## Repository Structure

```
├── 01 Presentation/
│   └── Applying AI Beyond Chat GPT [clean].pdf
│
├── 02 MCP Server/
│   └── README.md          # Claude Desktop + PostgreSQL MCP setup
│
├── 03 Postgres Setup/
│   └── README.md          # Docker PostgreSQL setup guide
│
├── 04 n8n Workflows/
│   ├── EA Presentation Complete View.json    # Importable workflow
│   └── README.md          # Full setup and usage guide
│
├── 05 Agent Prompts/
│   ├── Requirements_Reviewer.md    # Ambiguity detection agent
│   ├── Interface_Reviewer.md       # Interface identification agent
│   └── Verification_Planner.md     # TAID verification assignment
│
└── 06 Screenshots/
    └── *.png              # Workflow demonstration images
```

---

## AI Agents Included

### 1. Requirements Reviewer
Scans requirements for ambiguous language and proposes clearer alternatives.

**Detects:**
- Vague qualifiers ("adequate", "appropriate", "reasonable")
- Missing metrics ("fast", "reliable" without numbers)
- Undefined terms ("the system", "the user")
- Compound requirements (multiple obligations in one)

### 2. Interface Identifier
Analyzes requirements to identify and classify system interfaces.

**Interface Types:**
- DATA - Digital communication, protocols
- ELECTRICAL - Power, grounding, signals
- MECHANICAL - Physical connections
- HUMAN - Operator interfaces, HMI
- FUNCTIONAL - Logical dependencies

### 3. Verification Planner
Assigns verification methods (Test/Analysis/Inspection/Demonstration) with rationale.

**TAID Methods:**
- **T** - Test: Quantitative requirements with measurable criteria
- **A** - Analysis: Calculation, modelling, simulation
- **I** - Inspection: Physical/visual examination, document review
- **D** - Demonstration: Functional operation shown

---

## Quick Start

### Prerequisites

- [Docker](https://www.docker.com/products/docker-desktop/) - For PostgreSQL
- [n8n](https://n8n.io/) - Self-hosted or cloud (v1.0+ for LangChain nodes)
- [Node.js 18+](https://nodejs.org/) - For MCP server
- API Keys: [Google Gemini](https://aistudio.google.com/apikey) and/or [Anthropic](https://console.anthropic.com/)

### Setup Steps

1. **Start PostgreSQL**
   ```bash
   docker run -d --name requirements_db \
     -e POSTGRES_USER=postgres \
     -e POSTGRES_PASSWORD=your_password \
     -e POSTGRES_DB=requirements_analysis \
     -p 5432:5432 \
     postgres:15
   ```

2. **Create Schema** - See [03 Postgres Setup/README.md](03%20Postgres%20Setup/README.md)

3. **Import n8n Workflow** - Import `04 n8n Workflows/EA Presentation Complete View.json`

4. **Configure Credentials** - Add your API keys in n8n Settings > Credentials

5. **(Optional) Setup MCP** - Connect Claude Desktop directly to PostgreSQL via [02 MCP Server/README.md](02%20MCP%20Server/README.md)

---

## Usage

### Data Ingestion
Import requirements from Google Sheets, Excel, or CSV into PostgreSQL.

### Requirements Review
```
Type: "Review requirements"     → Human-in-the-loop mode
Type: "Review autonomously"     → Automatic processing
```

### Interface Identification
```
Type: "Identify interfaces"     → Present register for confirmation
Type: "Identify autonomously"   → Process and save immediately
```

### Verification Planning
```
Type: "Plan verification"       → Batch review with approval
Type: "Plan autonomously"       → Automatic TAID assignment
```

### Mode Switching
Switch modes mid-session:
- `GO AUTO` / `FINISH AUTONOMOUSLY` - Switch to automatic
- `GO HITL` / `SLOW DOWN` - Switch to manual review

---

## Technology Stack

| Component | Purpose |
|-----------|---------|
| **n8n** | Visual workflow automation |
| **PostgreSQL** | Requirements database |
| **Google Gemini 2.5 Pro** | AI model for analysis |
| **Claude Sonnet** | Orchestrator agent |
| **Ollama** | Private/local AI option |
| **MCP** | Claude Desktop database integration |

---

## Cost Estimates

| Service | Per 100 Requirements |
|---------|---------------------|
| Google Gemini 2.5 Pro | ~$0.50 - $2.00 |
| Claude Sonnet | ~$1.00 - $3.00 |
| Ollama (local) | $0 (hardware only) |

---

## Limitations

- **n8n Chat Timeout**: Default ~5 minutes. For large requirement sets (50+), process in batches
- **Memory Window**: Last 10 messages retained in conversation context
- **Model Context**: Gemini supports 1M tokens, Claude supports 200k tokens

---

## Screenshots

| Screenshot | Description |
|------------|-------------|
| [Spreadsheet](06%20Screenshots/01%20-%20Spreadsheet.png) | Source requirements spreadsheet |
| [Database](06%20Screenshots/02%20Database.png) | PostgreSQL requirements table |
| [Claude + Database](06%20Screenshots/03%20Claude%20Screenshot%20Database.png) | MCP connection in action |
| [Claude Query](06%20Screenshots/04%20Claude%20Query.png) | Natural language database queries |
| [Interface Register](06%20Screenshots/05%20Interface%20Register.png) | Generated interface register |
| [Verification Planner](06%20Screenshots/06%20Verification%20Planner.png) | TAID assignment workflow |

---

## Related Resources

- [n8n Documentation](https://docs.n8n.io/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Claude Desktop](https://claude.ai/download)
- [Ollama](https://ollama.com/)
- [Google AI Studio](https://aistudio.google.com/)

---

## License

This material is provided for educational purposes as part of the Engineers Australia CPD session. Modify and use as needed for your projects.
