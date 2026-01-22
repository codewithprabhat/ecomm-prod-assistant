# E-commerce Product Assistant - Setup Guide

## Project Overview
This is an **Agentic RAG (Retrieval-Augmented Generation)** system for e-commerce product assistance. It uses:
- **LangGraph** for agentic workflows
- **AstraDB** (DataStax) for vector storage
- **MCP (Model Context Protocol)** servers for hybrid search (local retriever + web search)
- **FastAPI** for the web interface
- **Streamlit** for data scraping UI

## Prerequisites
- Python 3.10 or higher
- `uv` package manager installed
- API keys for LLM providers and AstraDB

---

## Setup Steps (Using `uv`)

### 1. Install `uv` (if not already installed)
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
# Or using pip
pip install uv
```

### 2. Navigate to Project Directory
```bash
cd /Users/prabhatkumarjena/Desktop/prabhat-code-new/LLMOPS/ecomm-prod-assistant
```

### 3. Create Virtual Environment with `uv`
```bash
uv venv
```

### 4. Activate Virtual Environment
```bash
# On macOS/Linux
source .venv/bin/activate

# On Windows
.venv\Scripts\activate
```

### 5. Install Dependencies
```bash
# Install from requirements.txt
uv pip install -r requirements.txt

# OR install the project in editable mode (recommended)
uv pip install -e .
```

### 6. Create `.env` File
Create a `.env` file in the project root (`ecomm-prod-assistant/`) with the following variables:

```env
# Required: LLM Provider API Keys (at least one)
OPENAI_API_KEY=your_openai_api_key_here
GOOGLE_API_KEY=your_google_api_key_here
GROQ_API_KEY=your_groq_api_key_here

# Required: AstraDB Configuration
ASTRA_DB_API_ENDPOINT=https://your-database-id-us-east1.apps.astra.datastax.com
ASTRA_DB_APPLICATION_TOKEN=AstraCS:your_token_here
ASTRA_DB_KEYSPACE=your_keyspace_name

# Optional: LLM Provider Selection (default: openai)
LLM_PROVIDER=openai  # Options: openai, google, groq

# Optional: Custom Config Path (if not using default)
# CONFIG_PATH=/path/to/custom/config.yaml
```

### 7. Verify Configuration
The project uses `prod_assistant/config/config.yaml` for model and retriever settings. Default configuration:
- **Embedding Model**: Google `models/text-embedding-004`
- **LLM Options**: Groq, Google Gemini, or OpenAI
- **AstraDB Collection**: `ecommercedata`
- **Retriever Top-K**: 4

---

## Required API Keys & Services

### 1. **AstraDB (DataStax)** - **REQUIRED**
- Sign up at: https://astra.datastax.com/
- Create a new database
- Get your:
  - **API Endpoint** (e.g., `https://xxx-us-east1.apps.astra.datastax.com`)
  - **Application Token** (starts with `AstraCS:`)
  - **Keyspace** name

### 2. **LLM Provider** - **REQUIRED (at least one)**
Choose one or more:

#### Option A: OpenAI
- Sign up: https://platform.openai.com/
- Get API key from: https://platform.openai.com/api-keys
- Set `LLM_PROVIDER=openai` in `.env`

#### Option B: Google Gemini
- Sign up: https://makersuite.google.com/app/apikey
- Get API key
- Set `LLM_PROVIDER=google` in `.env`

#### Option C: Groq
- Sign up: https://console.groq.com/
- Get API key
- Set `LLM_PROVIDER=groq` in `.env`

### 3. **Google API Key** - **REQUIRED (for embeddings)**
- Same key as above if using Google Gemini
- Or get a separate key from: https://makersuite.google.com/app/apikey

---

## Running the Application

### Option 1: FastAPI Web Interface (Main Application)

#### Step 1: Start MCP Server (Required)
The MCP server provides hybrid search capabilities (local retriever + web search).

```bash
# From project root
cd prod_assistant/mcp_servers
python product_search_server.py
```

The server will run on `http://localhost:8000/mcp` (default).

**Note**: Keep this terminal running in the background.

#### Step 2: Start FastAPI Server
```bash
# From project root
cd prod_assistant/router
uvicorn main:app --reload --host 0.0.0.0 --port 8001
```

Access the web interface at: **http://localhost:8001**

---

### Option 2: Streamlit Scraper UI (Data Ingestion)

For scraping product data and ingesting into AstraDB:

```bash
# From project root
streamlit run scrapper_ui.py
```

Access at: **http://localhost:8501**

**Workflow**:
1. Enter product names to scrape from Flipkart
2. Scrape reviews and product data
3. Store data in `data/product_reviews.csv`
4. Ingest into AstraDB vector database

---

## Project Structure

```
ecomm-prod-assistant/
├── prod_assistant/
│   ├── config/
│   │   └── config.yaml          # Model & retriever configuration
│   ├── workflow/
│   │   └── agentic_workflow_with_mcp_websearch.py  # Main RAG workflow
│   ├── mcp_servers/
│   │   └── product_search_server.py  # MCP server (must run separately)
│   ├── router/
│   │   └── main.py              # FastAPI application
│   ├── retriever/
│   │   └── retrieval.py        # Vector retriever (AstraDB)
│   ├── etl/
│   │   ├── data_scrapper.py    # Flipkart scraper
│   │   └── data_ingestion.py   # Data ingestion to AstraDB
│   └── utils/
│       ├── model_loader.py      # LLM & embedding loader
│       └── config_loader.py     # Config file loader
├── data/
│   └── product_reviews.csv      # Scraped product data
├── templates/
│   └── chat.html               # Web UI template
├── static/                     # Static assets
├── requirements.txt            # Python dependencies
├── pyproject.toml              # Project metadata
└── .env                        # Environment variables (create this)
```

---

## Important Notes

### 1. **MCP Server Dependency**
The FastAPI application requires the MCP server to be running. The workflow connects to:
- `http://localhost:8000/mcp` (default)

If you change the port, update `agentic_workflow_with_mcp_websearch.py` line 34.

### 2. **AstraDB Collection**
- Default collection name: `ecommercedata`
- Ensure the collection exists in your AstraDB keyspace
- If using a different collection, update `config/config.yaml`

### 3. **Data Ingestion**
Before using the RAG system, you need to:
1. Scrape product data using `scrapper_ui.py`
2. Ingest data into AstraDB using the "Store in Vector DB" button
3. Ensure embeddings are generated and stored

### 4. **LLM Provider Selection**
- Set `LLM_PROVIDER` environment variable to choose provider
- Options: `openai`, `google`, `groq`
- Default: `openai`

### 5. **Workflow Logic**
The agentic workflow:
- Routes queries to retriever if keywords like "price", "review", "product" are detected
- Uses web search (DuckDuckGo) if retriever results are insufficient
- Grades document relevance before generation
- Generates final response using retrieved context

---

## Troubleshooting

### Issue: "Missing environment variables"
**Solution**: Ensure all required variables are in `.env` file and loaded correctly.

### Issue: "MCP tools not found"
**Solution**: 
1. Ensure MCP server is running on `http://localhost:8000/mcp`
2. Check network connectivity
3. Verify MCP server logs for errors

### Issue: "AstraDB connection failed"
**Solution**:
1. Verify API endpoint, token, and keyspace are correct
2. Check if collection exists
3. Ensure network allows outbound connections to AstraDB

### Issue: "No local results found"
**Solution**: 
1. Run data ingestion pipeline first
2. Verify data exists in AstraDB collection
3. Check retriever configuration in `config.yaml`

---

## Testing

### Test Model Loader
```bash
cd prod_assistant/utils
python model_loader.py
```

### Test Retriever
```bash
cd prod_assistant/retriever
python retrieval.py
```

### Test Workflow
```bash
cd prod_assistant/workflow
python agentic_workflow_with_mcp_websearch.py
```

---

## Quick Start Commands (Summary)

```bash
# 1. Setup
cd /Users/prabhatkumarjena/Desktop/prabhat-code-new/LLMOPS/ecomm-prod-assistant
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt

# 2. Create .env file with API keys (see above)

# 3. Start MCP Server (Terminal 1)
cd prod_assistant/mcp_servers
python product_search_server.py

# 4. Start FastAPI Server (Terminal 2)
cd prod_assistant/router
uvicorn main:app --reload --port 8001

# 5. Access web interface
# Open browser: http://localhost:8001
```

---

## Additional Resources

- **LangGraph Docs**: https://langchain-ai.github.io/langgraph/
- **AstraDB Docs**: https://docs.datastax.com/en/astra/
- **MCP Protocol**: https://modelcontextprotocol.io/
- **LangChain Docs**: https://python.langchain.com/
