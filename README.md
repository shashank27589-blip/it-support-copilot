# Enterprise IT Support Agentic RAG Copilot

### FDE portfolio project: an IT support assistant that grounds answers in a private knowledge base and uses web search when internal evidence is not enough.

This repository customizes the [Enterprise IT Support Agentic RAG Copilot](https://github.com/entbappy/Enterprise-IT-Support-Agentic-RAG-Copilot). The application and deployment setup here have been adapted for this portfolio project. The upstream Apache 2.0 license is retained.

## 2. Business Problem

NovaRetail's support team handles recurring questions from employees across stores and offices. Answers are spread across internal guides, and a general web search may return irrelevant or unsafe instructions.

- **VPN issue:** an employee cannot connect remotely. The assistant should first find the company's VPN setup and troubleshooting guidance.
- **Teams outage:** an employee reports that Teams is unavailable. If the private knowledge base has no current incident notice, the assistant can look for public status information and clearly cite its sources.

**Business goals:** reduce time spent searching documentation, give consistent answers grounded in evidence, surface the source used, and hand off or qualify answers when evidence is weak.

## 3. Why This Is an FDE Project

The project follows a practical forward deployed engineering flow:

`Customer Problem → Discovery → Architecture → Agentic RAG → Deployment`

Start with an operational support problem, identify where knowledge lives and what a useful answer needs to show, build a workflow around the available sources, then package and deploy it for a customer environment. The current implementation is a portfolio demo and should be configured with customer-specific knowledge and credentials before real use.

## 4. Simple Architecture

```text
Employee
   │
   ▼
Web UI (HTML/CSS/JS)
   │
   ▼
FastAPI ──► LangGraph workflow
                 ├──► Pinecone private KB
                 ├──► Tavily web search (fallback)
                 └──► OpenAI chat + embeddings
```

The checked-in implementation uses OpenAI for chat and embeddings. It does not currently use Groq or HuggingFace embeddings.

## 5. Agentic RAG Workflow

1. **Route:** greetings receive a direct response; support questions enter the retrieval workflow.
2. **Retrieve:** search the configured Pinecone index and namespace for relevant private knowledge base chunks.
3. **Grade:** assess whether retrieved material supports an answer.
4. **Search fallback:** when private evidence is insufficient, use Tavily to search the web.
5. **Rewrite and retry:** if evidence remains weak, rewrite the query and retry within the configured retry limit.
6. **Respond:** return an answer with sources and a visible decision trace.

**Why agentic?** A basic RAG flow retrieves once and answers. This workflow can assess evidence, choose a fallback source, and retry with a revised query before responding.

## 6. Main Technology Stack

| Component | Technology | Role |
|---|---|---|
| Workflow | LangGraph | Routes and coordinates retrieval steps |
| Chat and embeddings | OpenAI | Generates responses and document/query embeddings |
| Vector database | Pinecone | Stores and retrieves private knowledge chunks |
| Web search | Tavily | Fallback search when private evidence is insufficient |
| API | FastAPI | Serves chat, health, and ingestion endpoints |
| UI | HTML, CSS, JavaScript | Browser chat interface |
| Audit | SQLite | Stores basic chat audit records |
| Packaging | Docker | Builds the deployment container |

The current repository does not use HuggingFace `all-MiniLM-L6-v2`; verify the application and dependencies before changing the documented model stack.

## 7. Project Structure

```text
app/                  FastAPI routes, configuration, RAG workflow, and services
data/sample_kb/       Sample IT knowledge documents
docs/                 Project documentation
static/               Browser UI styles and behavior
templates/            Chat page template
uploads/              Runtime document uploads
.env.example          Environment variable template (no credentials)
Dockerfile            Container build and start command
render.yaml           Render Blueprint configuration
ingest_sample_kb.py   Index sample knowledge base documents
run.py                Local development server entry point
```

## 8. Setup

### Step 1: Create and activate a virtual environment

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### Step 2: Install requirements

```powershell
python -m pip install -r requirements.txt
```

### Step 3: Configure environment variables

Copy `.env.example` to `.env` and enter your own credentials. Never commit `.env`; it is ignored by Git.

| Variable | Purpose |
|---|---|
| `OPENAI_API_KEY` | OpenAI chat and embedding access |
| `OPENAI_MODEL` | Chat model name |
| `EMBEDDING_MODEL` | Embedding model name |
| `PINECONE_API_KEY` | Pinecone access |
| `PINECONE_INDEX_NAME` | Vector index name |
| `PINECONE_NAMESPACE` | Namespace for private knowledge |
| `TAVILY_API_KEY` | Tavily web search access |
| `ADMIN_API_KEY` | Protects document ingestion |
| `APP_ENV` | Application environment |
| `TOP_K` | Number of private KB results to retrieve |
| `MAX_RETRIES` | Query rewrite retry limit |

### Step 4: Index the sample knowledge base

```powershell
python ingest_sample_kb.py
```

This requires valid OpenAI and Pinecone credentials and a compatible index configuration. The configured index must support the selected embedding model's vector dimension.

### Step 5: Run the application

```powershell
python run.py
```

Open `http://127.0.0.1:8080` in your browser.

## 9. Classroom / Live Demo Scenarios

- **Demo A — Greeting:** show direct handling without knowledge retrieval.
- **Demo B — VPN setup:** ask a question covered by the private sample knowledge base and inspect its cited source.
- **Demo C — Missing internal evidence:** ask about a topic absent from the private KB and observe the web fallback.
- **Demo D — Query rewrite:** use an ambiguous question and inspect the retry and decision trace.
- **Demo E — Health check:** call the health endpoint and show service status.

### Document Upload Demo

Upload a supported PDF, TXT, Markdown, or DOCX file through `POST /api/ingest` with the `X-Admin-Key` header set to the configured `ADMIN_API_KEY`. Only upload documents you are authorized to use.

## 10. API Endpoints and Deployment (Render)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Service health check |
| `POST` | `/api/chat` | Ask a support question, for example `{"question":"How do I connect to VPN?"}` |
| `POST` | `/api/ingest` | Ingest an uploaded document; requires `X-Admin-Key` |

### Deploy to Render

1. Push the repository to GitHub and create a Render Blueprint using `render.yaml` (or create a Docker Web Service).
2. Set the required service environment variables in Render: `OPENAI_API_KEY`, `PINECONE_API_KEY`, `TAVILY_API_KEY`, and a strong unique `ADMIN_API_KEY`. Set the Pinecone index and namespace to match the index you populated.
3. Deploy and confirm the service health at `/api/health`.
4. Send a sample request to `/api/chat` and verify that the answer and citations make sense for your configured knowledge base.

The Blueprint uses `/api/health` as its health check. Render's default filesystem is temporary, so uploaded files and the SQLite audit database may be lost after restarts or deploys. Pinecone data is stored separately. See [Render filesystem guidance](https://render.com/docs/deploys#ephemeral-filesystem).
