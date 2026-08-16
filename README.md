# Agentic RAG Document Research Assistant

A document-research application that accepts uploaded files, retrieves relevant context, and generates grounded answers with source citations. The project demonstrates document processing, embeddings, vector search, LangGraph workflows, caching, and LLM observability.

> Project status: MVP in development. The repository currently contains this README only. Do not describe planned or target features as completed.

## Target MVP Features

These are the goals for the first working version, not shipped features yet:

- Upload PDF and text documents
- Extract, clean, split, and embed document content
- Store and retrieve embeddings with Pinecone
- Answer questions using retrieved context
- Display document name, page number, and source excerpts
- Basic LangGraph workflow for retrieval and response generation
- Redis caching for repeated questions
- LangSmith tracing for workflow debugging
- Token-usage logging and configurable limits

## Planned Features

Post-MVP enhancements:

- Multiple document collections or workspaces
- Hybrid semantic and keyword retrieval
- Reranking and contextual compression
- Query rewriting when retrieval quality is low
- Conversation history
- User authentication
- Evaluation dataset and answer-quality dashboard

## Technology Stack

| Layer               | Technology                                                   |
| ------------------- | ------------------------------------------------------------ |
| Frontend            | React.js (Vite)                                              |
| Backend             | Python, FastAPI                                              |
| AI Workflow         | LangGraph, LangChain                                         |
| Vector Database     | Pinecone                                                     |
| Caching             | Redis                                                        |
| Observability       | LangSmith                                                    |
| LLM                 | Configurable provider via `LLM_API_KEY` and model env vars   |
| Document Processing | PyPDF                                                        |

## Suggested Project Structure

```text
YOUR_PROJECT_DIRECTORY/
├── app/
│   ├── api/
│   ├── graph/
│   ├── ingestion/
│   ├── retrieval/
│   ├── generation/
│   ├── models/
│   └── utils/
├── frontend/
├── tests/
├── sample_documents/
├── .env.example
└── README.md
```

## Suggested Workflow

```text
Upload document
  -> extract text
  -> clean and chunk text
  -> create embeddings
  -> store vectors in Pinecone

Ask question
  -> check Redis cache
  -> retrieve top-k chunks
  -> generate grounded answer
  -> attach source citations
  -> trace workflow in LangSmith
  -> cache final result
```

## Suggested API Routes

```text
POST   /api/documents/upload
GET    /api/documents
DELETE /api/documents/{document_id}
POST   /api/query
GET    /api/query/{query_id}/sources
GET    /api/health
```

## Environment Variables

Create `.env` from `.env.example` before running the app. Commit only `.env.example`; never commit `.env` or real keys.

```env
# LLM (generic placeholder)
LLM_API_KEY=replace_with_your_key
LLM_MODEL=replace_with_model_name
LLM_BASE_URL=                        # optional, for non-default providers

# Pinecone
PINECONE_API_KEY=replace_with_your_key
PINECONE_INDEX=your_index_name

# Redis
REDIS_URL=redis://localhost:6379

# LangSmith
LANGCHAIN_API_KEY=replace_with_your_key
LANGCHAIN_TRACING_V2=true
LANGCHAIN_PROJECT=agentic-rag-assistant

# App
API_HOST=0.0.0.0
API_PORT=8000
FRONTEND_URL=http://localhost:5173
```

### First-time Pinecone setup

Create a Pinecone index before uploading documents. Set the index dimension to match your chosen embedding model (TBD until Phase 3).

### Frontend environment

In `frontend/.env`:

```env
VITE_API_BASE_URL=http://localhost:8000
```

## Phased MVP Build Plan

Build the MVP in order. Each phase has a concrete deliverable before moving on.

```mermaid
flowchart TD
    phase1[Phase1_BackendScaffold] --> phase2[Phase2_IngestionPipeline]
    phase2 --> phase3[Phase3_VectorStore]
    phase3 --> phase4[Phase4_RAGGraph]
    phase4 --> phase5[Phase5_SourceCitationsAPI]
    phase5 --> phase6[Phase6_Frontend]
    phase6 --> phase7[Phase7_CacheAndObservability]
    phase7 --> phase8[Phase8_TestsAndPolish]
    phase8 --> demo[MinimumDemoFlow]
```

### Phase 1 — Backend scaffold

- Create `app/main.py`, `app/api/`, `requirements.txt`, `.env.example`
- Implement `GET /api/health`
- **Deliverable:** server starts; health check returns OK

### Phase 2 — Document ingestion

- Create `app/ingestion/` (PDF/text loaders, clean, chunk)
- Add `POST /api/documents/upload`, `GET /api/documents`, `DELETE /api/documents/{document_id}`
- **Deliverable:** upload a sample PDF from `sample_documents/`; metadata stored locally

### Phase 3 — Embeddings + Pinecone

- Create `app/retrieval/` with embedding and upsert/query helpers
- Wire upload flow: chunk → embed → Pinecone upsert
- **Deliverable:** vectors appear in the Pinecone index

### Phase 4 — LangGraph RAG workflow

- Create `app/graph/` and `app/generation/`
- Nodes: retrieve → generate answer with citations → handle "not found in document"
- **Deliverable:** `POST /api/query` returns a grounded answer with sources

### Phase 5 — Source citations API

- Implement `GET /api/query/{query_id}/sources`
- **Deliverable:** frontend can show excerpts with document name and page number

### Phase 6 — React frontend

- Scaffold `frontend/` (Vite + React recommended)
- Pages: upload, document list, query with cited answer and sources panel
- **Deliverable:** full UI demo without curl

### Phase 7 — Redis cache + LangSmith + token limits

- Create `app/utils/` for cache wrapper and token logging
- Cache keyed by `(document_set_hash, normalized_question)`
- Enable LangSmith tracing on graph invocation
- **Deliverable:** repeat query hits cache (log or cache header); trace visible in LangSmith

### Phase 8 — Tests + polish

- Add `tests/` for ingestion, retrieval, and query happy path
- Run through **Minimum Demo Flow** and **Evaluation Checklist**
- **Deliverable:** MVP demo-ready; resume description can be used

## Prerequisites

- Python 3.11+
- Node.js 18+
- Redis (local install or Docker)
- Pinecone account and API key
- LangSmith account and API key
- LLM provider API key

## Local Setup

Use these steps after the project scaffold exists (Phases 1 and 6).

### Clone and configure

```bash
git clone YOUR_REPOSITORY_URL
cd YOUR_PROJECT_DIRECTORY

cp .env.example .env
# Edit .env with your API keys and index name
```

PowerShell:

```powershell
git clone YOUR_REPOSITORY_URL
cd YOUR_PROJECT_DIRECTORY

Copy-Item .env.example .env
# Edit .env with your API keys and index name
```

### Backend

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Redis

Ensure Redis is running before testing cache behavior:

```bash
redis-cli ping
# Expected: PONG
```

## Minimum Demo Flow

Complete after Phase 8:

1. Upload one PDF.
2. Confirm the document is indexed.
3. Ask a question whose answer appears in the PDF.
4. Display the answer with a source and page reference.
5. Ask the same question again and show the cache hit in logs.
6. Open the LangSmith trace and explain each workflow step.

## Evaluation Checklist

- Answers use only retrieved document context.
- Every factual answer displays a citation.
- The app states when the document does not contain the answer.
- Files with no readable text return a clear error.
- Invalid or missing API keys do not expose secrets.

## Screenshots

Add screenshots of document upload, indexed files, a cited answer, retrieved sources, and the LangSmith trace.

## Resume-Safe Description

Use this only after Phase 8 is complete and the **Minimum Demo Flow** passes:

> Built a RAG application that searches uploaded documents and generates grounded responses with source citations. Added a LangGraph retrieval workflow, Pinecone vector search, Redis caching, token controls, and LangSmith tracing.

## Thank You

> Pranshu Shukla
> pranshushukla25@gmail.com
> 7398983900
